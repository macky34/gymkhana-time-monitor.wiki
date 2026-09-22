コードベースの構成・DBスキーマ・マルチイベント設計・データの流れをまとめたページです。ルート一覧は [[API]]、運用面は [[Server-Setup]] / [[Event-Guide]] を参照してください。

## 設計上の制約

- Go 1.22+、Webフレームワーク不使用(`net/http` の `ServeMux`、メソッド+パスパターン)。
- 外部依存は `modernc.org/sqlite`(CGO不要ドライバ)と `github.com/skip2/go-qrcode` の2つのみ。`CGO_ENABLED=0` でシングルバイナリ。
- フロントエンドはVanilla JS/CSS。ビルドツール不使用、CDN不使用(Cropper.js・SortableJSは `web/static/` にセルフホスト)。全画面共通のCSS/JSヘルパーは `web/static/app.css` / `app.js` に一本化し(変更時はテンプレート側の `?v=` を上げる)、ページ固有分のみ各HTMLの `<style>`/`<script>` に置く。共通の `<head>`・下部navは `web/templates/_shared.html` のテンプレートパーシャル(`head-common` / `nav`)。
- ユーザー入力のDOM反映は `textContent` 系のみ(`innerHTML` 禁止、XSS対策)。
- リアルタイム配信はSSE(WebSocket不使用)。上り帯域制約(モバイル回線想定)が最上位の設計制約で、ペイロード最小化・gzip必須。
- テンプレート・静的ファイル・`defaults.json` は `go:embed` でバイナリに焼き込み(リポジトリ直下 `embed.go`)。

## ディレクトリ構成と各パッケージの責務

```
cmd/timemon/          エントリポイント。CLIフラグ解釈、各層の結線、
                      UDPリスナー起動、1時間毎のVACUUMバックアップloop
embed.go              go:embed (web/templates, web/static, defaults.json)
internal/domain/      純関数のみ・I/Oなし・依存ゼロ。換算cc計算(convert)、
                      final_ms/無効判定(final)、ヒート番号導出(heat)、
                      順位付け・タイブレーク(rank)
internal/store/       SQLiteアクセス(唯一のwriter、書き込みは直列化)。
                      schema.go=DDL(最新形)、migrate.go=既存DBを最新形へ
                      前進させるマイグレーション機構、events/drivers/
                      vehicles/queue/logs/sensor/helpers の各ファイルが
                      テーブル別のCRUD
internal/timing/      UDPトリガー受信・重複排除・start/goalペアリング・
                      ハートビート集計(webを知らない)。sensor-config HTTP
                      ハンドラ(config.go、起動時の初回取得用)、センサー状態
                      追跡・ハートビート応答へのlockout値UDP相乗り返信
                      (status.go、運用中の変更をデバイス再起動なしで反映)
internal/sse/         トピック非依存のSSEハブ。スナップショット保持、
                      gzip 2段フラッシュ、遅いクライアントの即切断、
                      25秒毎のtimeハートビート
internal/snapshot/    store+domainから各SSEトピック/公開APIレスポンスの
                      JSONを生成(builder/ranking/queue/oncourse/recent/
                      combination/settings/publish)
internal/web/         HTTP層。ルート表(server.go)、認証・CSRF・RL・
                      キャッシュ制御ミドルウェア(middleware.go)、ページ配信
                      (pages.go, テーブル駆動)、全RESTハンドラ(admin_*.go,
                      my.go, archive.go 等)、コース状態機械(course_manager.go)
                      とコース/出走待ち列運営操作(admin_course.go/admin_queue.go)、
                      SSE再配信ラッパー(publish.go)、監査(audit.go)
web/templates/        画面HTML(1画面1ファイル、embed)
web/static/           app.css/app.js(共有スタイル・共有JSヘルパー),
                      cropper.min.js/css, sortable.min.js(セルフホスト)
firmware/             ESP32ファームウェア(PlatformIO)→ [[Sensor-Device]]
tools/                sensor-sim.py(開発用センサーシミュレータ)ほか
defaults.json         イベント作成フォームの初期値(embed。実行Dirの同名
                      ファイルが優先)
```

依存方向: `web → timing/snapshot/sse/domain/store`、`timing → domain/store`、`snapshot → domain/store/sse`。`domain` は何にも依存しない。

## DBスキーマ

正は `internal/store/schema.go`。ここは常に**最新形**を記述し、`CREATE TABLE IF NOT EXISTS` で無条件適用するため、新規DBはこの形を直接得る。接続PRAGMA: `journal_mode=WAL; busy_timeout=5000; foreign_keys=ON`。

既存DBを最新形へ前進させるのは `internal/store/migrate.go` の役目。SQLite標準の `PRAGMA user_version` をスキーマバージョンとして使い、`Store.Open` はDBが新規か既存か(schemaSQL適用前に `events` テーブルの有無で判定)を見て、新規なら現在のバージョンを刻んで終了、既存ならその時点のバージョンより新しいマイグレーションステップを順に適用する。各ステップは列追加(`addColumnIfMissing`)のような冪等な操作として書き、1つの `sql.Tx` 内で `PRAGMA user_version` の更新と一緒にコミットする(失敗時はそのステップ全体がロールバックし、以降のステップは実行されない)。適用対象が1件以上あるときに限り、適用前に `VACUUM INTO` で `snapshots/premigrate-<unix秒>-v<旧バージョン>.sqlite3` へバックアップを取り、失敗時はDBを一切変更せず起動自体を失敗させる。downマイグレーションは無く、ロールバックは旧バイナリへ戻して該当バックアップを復元する運用(手順は [[Server-Setup]])。本リビジョン時点でマイグレーションステップは1件(`version: 1 "add-icon-rev"` — drivers/vehiclesに `icon_rev` 列を追加し、列追加前からアイコンを持っていた行を現在unix秒でbackfillする)。

### アイコンキャッシュ(icon_rev)

driver/vehicleのアイコンURL(`GET /api/{drivers,vehicles}/{id}/icon`)は `?v=<icon_rev>` を付けることで内容アドレス化され、ブラウザは最大7日キャッシュできる(`?v=` 無し、または数値として不正な場合は従来通り毎回ETag再検証)。`icon_rev` はアイコン変更(`internal/store/helpers.go` の `setIcon`)のたび `MAX(icon_rev+1, 現在unix秒)` で単調増加し、DBスナップショット復元(`snapshots/premigrate-*`・hourly VACUUM)でrev値が巻き戻っても同じrevが別バイト列を指すことがないよう設計されている。クライアント側(`web/static/app.js` の `avatarIntoKind`)は `has_icon`/`icon_rev` の隣にペアで載る値をそのままURLに埋め込むだけで、以前のようなグローバルなキャッシュバスター(`iconRev = Date.now()`、SSE `directory` 受信毎に手動bump)は不要になった — 再描画のたびにpayloadから正しいrevが自然に手に入るため。

### events — イベント(1行=1イベント)

| カラム | 型 | 説明 |
|---|---|---|
| `id` | INTEGER PK | |
| `name` | TEXT | イベント名 |
| `status` | TEXT | `'active'` \| `'closed'`(部分ユニークインデックスで active は常に高々1行) |
| `created_at_ms` / `closed_at_ms` | INTEGER | 作成/終了時刻(closed_at_msは終了までNULL) |
| `timing_mode` | TEXT | `'sensor'` \| `'manual'`(イベント途中の切替可) |
| `pt_mode` | TEXT | `'add'`(加算) \| `'invalidate'`(無効化) |
| `pt_penalty_ms` | INTEGER | PT1回あたりのペナルティ(default 5000) |
| `heat_ranking` | INTEGER(bool) | ヒート別ランキングの有効化 |
| `registration_mode` | TEXT | `'public'` \| `'staff'` |
| `registration_open` | INTEGER(bool) | 受付中フラグ |
| `queue_self_entry` | INTEGER(bool) | 参加者の出走待ち列自己投入可否 |
| `max_course_time_sec` | INTEGER | コースタイム上限(default 300)。超過は表示上の赤警告のほか、未割当走行中(孤児スタート)の失効判定にも使用 |
| `sensor_lockout_sec` | REAL | センサーデバウンスロックアウト(秒。デフォルト10秒。ESP32が起動時に取得、以降はハートビート応答へのUDP相乗り返信で最大5秒毎に反映) |
| `coefficients` | TEXT(JSON) | 換算係数 `{turbo_gasoline, turbo_diesel, rotary, supercharger}` |
| `displacement_classes` | TEXT(JSON) | 排気量クラス定義 `[{label, max_cc}]`(max_cc=null は無制限受け皿) |

### class_defs — クラスラベル(イベント横断のグローバル資産)

| カラム | 型 | 説明 |
|---|---|---|
| `id` | INTEGER PK | |
| `axis` | TEXT | `'driver'`(ドライバー区分) \| `'drivetrain'`(駆動方式) |
| `label` | TEXT | 表示ラベル |
| `sort_order` | INTEGER | 表示順 |

排気量クラスはここには無い(events行のJSONから車両諸元で都度導出)。

### drivers — ドライバー=ユーザー(認証主体、グローバル資産)

| カラム | 型 | 説明 |
|---|---|---|
| `id` | INTEGER PK | |
| `name` | TEXT | |
| `driver_class_id` | INTEGER FK→class_defs | |
| `icon` | BLOB | 128x128 JPEG、NULL可 |
| `icon_rev` | INTEGER | icon変更のたび `MAX(icon_rev+1, 現在unix秒)` で単調増加(v1マイグレーションで追加)。クライアントの `?v=` キャッシュバスターに使う(下記「アイコンキャッシュ」参照) |
| `token` | TEXT UNIQUE | ログイントークン平文(base64url。システム発行の使い捨てランダム値のため平文保存) |
| `role` | TEXT | `'user'` \| `'admin'` |
| `main_vehicle_id` | INTEGER FK→vehicles | メイン車両 |
| `is_deleted` | INTEGER(bool) | 論理削除 |

### vehicles — 車両(グローバル資産)

| カラム | 型 | 説明 |
|---|---|---|
| `id` | INTEGER PK | |
| `number` | INTEGER | ゼッケン番号(重複はDB制約で禁止せずUI警告のみ)。一覧取得(`ListVehicles`/`ListEntriesByDriver`)は`number`昇順(同番号は`id`順)でソートされる |
| `name` | TEXT | |
| `engine_type` | TEXT | `'gasoline'` \| `'diesel'` \| `'rotary'` \| `'ev'` |
| `displacement_cc` | INTEGER | EVはNULL |
| `forced_induction` | INTEGER(bool) | 過給機(EVは常に0) |
| `drivetrain_class_id` | INTEGER FK→class_defs | |
| `icon` | BLOB | 128x128 JPEG、NULL可 |
| `icon_rev` | INTEGER | driversと同じ(v1マイグレーションで追加) |
| `is_deleted` | INTEGER(bool) | 論理削除 |

換算排気量・排気量クラスは保存せず常に導出(諸元編集で順位・CSVが自動追従)。

### entries — ドライバー↔車両の紐づけ(N:M、相乗り。グローバル資産)

| カラム | 型 | 説明 |
|---|---|---|
| `driver_id` + `vehicle_id` | 複合PK、各FK | 紐づけ管理専用。ランキング集計には使わない(集計はlogsの組み合わせ基準) |

### queue — 出走待ち列+コース状態(イベントに属する。状態機械の実体)

| カラム | 型 | 説明 |
|---|---|---|
| `id` | INTEGER PK | |
| `event_id` | INTEGER FK→events | |
| `driver_id` / `vehicle_id` | INTEGER FK | |
| `position` | REAL | waiting内の並び順(挿入は隣接値の中点。隣接差が縮みすぎたら1.0刻みでリナンバー) |
| `status` | TEXT | `'waiting'` → `'on_course'` → `'done'`(または `'canceled'`) |
| `t_start_us` | INTEGER | スタート打刻(μs)。on_courseでNULL=READY(センサー待ち) |
| `pt_count` | INTEGER | 走行中付与分(ログ生成時に引き継ぐ) |
| `mc_flag` | INTEGER(bool) | ミスコース予約 |
| `created_by` | INTEGER FK→drivers | 自己投入の監査用 |

インデックス: `idx_queue_event_status (event_id, status)`。

### logs — 走行記録(イベントに属する)

| カラム | 型 | 説明 |
|---|---|---|
| `id` | INTEGER PK | |
| `event_id` | INTEGER FK→events | |
| `driver_id` / `vehicle_id` | INTEGER FK、NULL可 | NULL=未割当ログ(孤児トリガーの自動ペアリングで生成。ランキング・直近リザルト対象外、割当で算入) |
| `raw_ms` | INTEGER | 計測タイム(ms、切り捨て) |
| `pt_count` | INTEGER | |
| `is_mc` | INTEGER(bool) | ミスコース |
| `timestamp_ms` | INTEGER | 記録時刻。並び順・ヒート番号の正(idは同刻タイブレークのみ) |
| `source` | TEXT | `'sensor'` \| `'manual'` |
| `edited_at` | INTEGER | 運営編集時刻(NULL=未編集) |
| `is_deleted` | INTEGER(bool) | 論理削除 |

final_ms・ヒート番号・順位はすべて保存しない導出値(`internal/domain`)。

### sensor_events — センサー生トリガー全件(ペアリングと独立のセーフティネット)

| カラム | 型 | 説明 |
|---|---|---|
| `id` | INTEGER PK | |
| `event_id` | INTEGER FK、NULL可 | アクティブイベント不在時の受信はNULL(デデュープ台帳としてのみ機能、ログ生成はスキップ) |
| `sensor_id` | TEXT | `'start'` \| `'goal'` |
| `boot_id` / `seq` | INTEGER | `UNIQUE (sensor_id, boot_id, seq)` で3連送を重複排除 |
| `timestamp_us` | INTEGER | ESP32打刻(chrony時刻系) |
| `received_at` | INTEGER | サーバー受信時刻 |

### audit — 運営操作の監査ログ

| カラム | 型 | 説明 |
|---|---|---|
| `id` | INTEGER PK | |
| `event_id` | INTEGER FK、NULL可 | 操作時点のアクティブイベント |
| `at_ms` | INTEGER | |
| `driver_id` | INTEGER | 操作者 |
| `action` | TEXT | `'admin.event.close'` `'queue.launch'` 等 |
| `detail` | TEXT(JSON) | |

## ランキング・集計仕様 (internal/domain)

旧設計書(DESIGN.md/CONTRACTS.md、リポジトリから削除済み)から移植した確定仕様。実装は `internal/domain/`(純関数・I/Oなし)、テーブル駆動テストが実行可能な仕様書を兼ねる。

- **集計単位** = `(driver_id, vehicle_id)` の組み合わせ。紐づけ(entries)ではなくlogsの実走行から導出。
- **換算排気量** (`ConvertedCC`): EV→換算なし(クラスは常に "EV")。rotary→`cc × rotary係数 × (過給なら turbo_gasoline係数)`。gasoline→`cc × (過給なら turbo_gasoline係数)`。diesel→`cc × (過給なら turbo_diesel係数)`。小数点以下切り捨て。`supercharger` 係数は意図的に未使用(車両は過給有無のboolのみ持ち、過給は常にturbo_*係数を適用)。
- **排気量クラス** (`DispClassOf`): 換算ccを満たす最小の `max_cc` を持つクラスのラベル(`max_cc=null` は無制限の受け皿)。
- **FINALタイム** (`FinalMS`): `invalid = MC || (pt_mode='invalidate' かつ PT>0)`。`final = pt_mode='add' ? raw + PT×pt_penalty_ms : raw`(invalidでもfinal値自体は計算される。順位はinvalidを先に見る)。
- **順位の全順序** (`Rank`/`lessStanding`): ①ベストタイム昇順 → ②セカンドタイム(有りが無しに勝つ、次いで昇順)→ ③換算cc昇順(EVは+∞扱い)→ ④ベスト樹立時刻の早い方(先出し優先)→ ⑤DriverID, VehicleID(決定性のためのフォールバック)。有効タイムを1本も持たない組み合わせは末尾グループ(ComboKey順)。
- **ヒート番号** (`HeatNumbers`): 組み合わせ内で `timestamp_ms` → `log_id` 順に1から欠番なく付与。MC走行も番号を消費する。`heat_ranking` 有効時のランキングは該当ヒート番号の1本のみで比較し、セカンドは常になし。その走行が無い/無効な組み合わせは末尾グループ。

## マルチイベント設計

- 元設計は「1DB=1イベント(settingsテーブル1行)」だったが、現在は「1DB=複数イベント(eventsテーブル、activeは常に最大1つ)」に改訂済み。
- アクティブ1件の保証は部分ユニークインデックス `CREATE UNIQUE INDEX idx_events_single_active ON events(status) WHERE status='active'` によりDBレベルで強制。アプリ側の事前チェック(`ErrActiveEventExists`)をすり抜けた同時作成もこの制約で失敗する。
- `drivers` / `vehicles` / `entries` / `class_defs` はイベント横断のグローバル資産、`queue` / `logs` は特定イベント所有、`sensor_events` / `audit` は任意参照(NULL可)。運用上の意味は [[Event-Guide]] を参照。
- イベント終了(close)は on_course が空であることを確認 → waiting全キャンセル → `status='closed'` + `closed_at_ms` 打刻、の順で行われる(`internal/web/admin_events.go`)。
- 新規イベント作成時 `copy_from_last=true` なら直近イベントの設定行(名前・ID・日時以外)を丸ごとコピー。`false` なら `defaults.json` の初期値を使う。

## スナップショット / SSE の流れ

```mermaid
flowchart TD
    A["変更操作<br/>(REST handler / UDPペアリング)"] -- "store書き込み" --> B
    B["internal/snapshot.Builder<br/>ranking/queue/on_course/settings/recent…を<br/>store+domainから再生成(毎回フル)"] -- "Publish*" --> C
    C["internal/sse.Hub<br/>トピック毎に最新スナップショットをメモリ保持<br/>全購読者へ即配信(gzip+2段フラッシュ)"] --> D
    D["各クライアント(EventSource)<br/>受信スナップショットで丸ごと差し替え描画"]
```

- **差分を配らない**のが要点: クライアントは常に「最新の完全な状態」を受け取るため、切断→自動再接続で必ず最新状態に復元される(取りこぼしが構造的に発生しない)。
- クライアント側(`web/static/app.js` の `openStream`)は `EventSource` の `error`/`open` イベントを監視し、ヘッダーの「LIVE」表示を切断中は「再接続中…」(アンバー色)に切り替える。ブラウザの自動再接続自体はEventSourceの標準機能に任せており、アプリ側で独自の再接続ロジックは持たない。
- 新規接続時、Hubは購読トピックの現在値を接続直後に即時送出する(初期表示と再接続が同一コードパス)。
- 明細データ(ドリルダウン・ログ一覧・recent)はSSEに載せず、`ranking` 等の受信をトリガーにクライアントがRESTで再取得する。
- `directory` トピックのみ特殊で、マスタ変更の発生を伝える単調増加カウンタ `{"rev":N}` だけを配る(詳細は [[API]])。

## 計測データの流れ(センサーモード)

1. ESP32が発火瞬間を自機で打刻し UDP 3連送 → `internal/timing` が受信。ESP-NOW中継構成([[Sensor-Device]] §6)の場合、電波状況の良い方の1台(ホスト)だけがサーバーとUDPでやり取りし、もう1台(クライアント)が生成したtrigger/hb JSONを`sensor_id`/`boot_id`/`seq`を保持したままそのまま代理送信する透過プロキシとして動作するため、このサーバー側処理・プロトコル契約は一切変わらない
2. `(sensor_id, boot_id, seq)` で重複排除し、全件を `sensor_events` に保存
3. FIFOペアリング: start→READY最古の車に打刻 / goal→走行中最古の車を確定し `logs` へ(source=sensor)
4. READY車がいないstartトリガーは「未割当走行中」(orphan run、メモリ上のFIFO)として保持。走行中の車がいないgoalトリガーは最古の未割当走行中とペアリングされ**未割当ログ**(driver/vehicle NULL)を生成。運営は出走タブから出走待ち列先頭の割当(adopt)や破棄ができ、`max_course_time_sec` 超過で失効。ペアリング対象が何も無いgoalトリガーのみ `orphan` トピックへ警告(運営がログタブから割当・削除で解消)
5. ログ確定 → snapshot再生成 → SSEで全クライアントへ

手計測モードでは打刻がESP32ではなく運営(または本人)のボタン操作+クライアント補正時刻(`client_ms`)になるだけで、3以降は同じ。詳細な時刻同期の考え方は [[Timing-Accuracy]] を参照。

### センサー死活監視とdispatcher制御チャネル

`internal/timing` の `dispatcher`(トリガー/ハートビート処理・`sensor_status` 送出・ハートビート応答へのセンサーロックアウト値のUDP相乗り返信を担う単一goroutine)は、センサー毎の生存状態(`sensorState`: `last_seen_ms`/`loss_rate`算出用のseqウィンドウ/`ntp_offset_ms`)をロック無しのメモリmapとして保持する(このgoroutine内でのみ読み書きされる設計)。センサー実体を表すDBテーブルは無く、初回ハートビート受信時にその場でmapへ動的登録される。

外部(運営管理API)からこの状態に触れる唯一の窓口が `timing.Control`(`internal/timing/control.go`)で、リクエスト/リプライ用チャネル経由で dispatcher の `select` ループに処理を委譲する(直接のmapアクセス・ロック共有はしない)。`Control.ForgetSensor(sensorID)` は該当センサーの生存状態を破棄し、次回の `sensor_status` 送出(ticker待ちせず即時再送)から一時的に除外する。直近ハートビートから `timing.DefaultUnresponsiveAfter`(15秒。管理画面が「無応答」バッジを出す閾値と同じ)未満のセンサーは拒否される(`ErrSensorAlive`)。`cmd/timemon/main.go` が `timing.NewControl()` を生成し `Server.SetSensorControl` 経由でWeb層に配線、`timing.Listen` の `Deps.Control` にも渡す。破棄後もハートビートを再受信すれば通常のオンパス登録処理でmapに戻るため、永続的な「センサー削除」ではない。

## バックアップ(hourly VACUUM)

`cmd/timemon/main.go` の `vacuumLoop` が1時間毎に `VACUUM INTO 'snapshots/{unix秒}.sqlite3'` を実行し、DBファイルと同じディレクトリ配下の `snapshots/` に一貫性のあるスナップショットを書き出す。世代管理・外部転送はアプリ外(Nextcloudクライアント等での同期を想定)。運用手順は [[Server-Setup]] を参照。

同じ `snapshots/` ディレクトリには、マイグレーション適用時(前述「DBスキーマ」節)にも `premigrate-<unix秒>-v<旧バージョン>.sqlite3` という接頭辞違いのバックアップが書き出される。hourlyバックアップとは目的(前者は定期保全、後者はスキーマ変更前の退避)が異なるだけで、書き出し手段(`VACUUM INTO`)は共通。
