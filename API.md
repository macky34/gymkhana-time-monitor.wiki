全HTTPルート・SSEトピック・認証方式・センサーUDPプロトコルの要点をまとめたページです。ルート定義の正は `internal/web/server.go`。DBスキーマは [[Architecture]] を参照してください。

## 認証方式

- **パスワードレス**。登録・運営登録時に `crypto/rand` で24バイトのランダムトークンを生成し base64url エンコード(32文字)した値をログイン鍵として使う。DBには平文保存(システム発行の使い捨て値でありユーザーの使い回しパスワードとは別物、という設計判断。`internal/store/schema.go` のコメント参照)。
- `GET /a/{token}` にアクセスするとトークンをドライバーに解決し、セッションCookie **`tm_session`**(値=トークンそのもの)を発行して `/mypage` へ302。Cookieは `HttpOnly` + `SameSite=Lax`、`Secure` 属性は接続がTLS(`r.TLS != nil` または `X-Forwarded-Proto: https`)のときのみ付与 — 会場LANの素のHTTPでもログインできるようにするため。有効期限は**365日**(`Max-Age=31536000` の永続Cookie。ブラウザ再起動でもログイン状態を維持する。DB側のトークンは無期限有効なので、Cookie失効後もログインURL/QRから再ログイン可能)。トークン不一致は一律404(存在秘匿)。ボディは装飾のない404ではなく、日本語の案内ページ `token_invalid.html`(「このログインURLは無効です」+運営への再発行依頼の案内)。明示的なログアウトは `POST /api/logout`(Cookie削除、認証不要)。
- ロール: `user` / `admin`。運営APIは `withAuth`(認証)+ role=admin 判定の合成ミドルウェア `withAdmin` で保護。ロールはDB属性なので剥奪は即時有効。最後のadminの剥奪は409。
- **緊急管理者トークン**: セットアップ済みDBでは起動ごとに緊急管理者トークンを生成し起動ログに出力(`Emergency admin URL ...`)。`/a/{token}` とCookie解決の両方で、DBのトークンに一致しない場合のフォールバックとして照合される。**プロセス生存中は常時有効**(再起動でローテーション)で、通るとドライバー行を持たない合成Driver(`emergency-admin`, ID=0, role=admin)になる。全運営のログインURL紛失など「誰も運営としてログインできない」状態からの復旧用(起動ログを読める人=サーバー管理者はDB直編集と同等の権限を既に持つ、という設計判断)。**権限はユーザー管理のみに制限**: `withAdmin` は緊急管理者を一律403で拒否し(default-deny)、`withUserAdmin` でラップされたユーザー管理4ルート(一覧・作成・再発行・ロール変更、下表で A\* 表記)だけが通る。SSEの `orphan` トピックも除外。`/admin` 画面もユーザタブのみ表示される。詳細は [[Server-Setup]] の「緊急管理者ログイン」参照。
- **CSRF対策**: 専用トークンではなく `Sec-Fetch-Site` ヘッダー検査方式(`withCSRFGuard`)。POST/PUT/DELETEで、ヘッダー値が `cross-site` または `same-site` の場合のみ403。ヘッダーが無い場合(curl等の非ブラウザクライアント・古いブラウザ)や `same-origin`/`none` は許可 — CSRFはブラウザ経由の攻撃なのでこれで目的を満たし、運用スクリプトを妨げない。
- **レート制限**: クライアントIP単位のトークンバケット、**10リクエスト/10秒**(`internal/web/ratelimit.go`)。IPは `CF-Connecting-IP` ヘッダー優先、無ければ `RemoteAddr`。対象は `POST /api/register`、`GET /a/{token}`、`/api/mypage/*` 全般。超過時は429。
- **アイコン**: 受信Base64を `image/jpeg` としてデコード検証 → 128x128にリサイズ(標準ライブラリのみのnearest-neighbor)→ JPEG品質85で再エンコードしてBLOB保存(`internal/web/icon.go`)。保存のたびに `icon_rev`(単調増加の整数。`internal/store/schema.go`)を `MAX(icon_rev+1, 現在unix秒)` で更新し、driver/vehicleを含む全レスポンス形状(`has_icon` の隣)に載せる。クライアントはこれを `?v=<icon_rev>` としてアイコンURLに付け、内容アドレス化されたキャッシュ(下記)を得る(`web/static/app.js` の `avatarIntoKind`)。

## キャッシュ制御

全ルートはデフォルトで `Cache-Control: no-store`(`withCacheControl` が一括付与)。例外は次の3種のみで、それぞれが自前でヘッダーを管理する:

| パス | ヘッダー |
|---|---|
| `/static/*` | `public, max-age=604800`(7日) |
| `/api/drivers/{id}/icon`, `/api/vehicles/{id}/icon` | `?v=<icon_rev>` が正の整数として付いていれば `public, max-age=604800`(7日、内容アドレス化されたURLなので安全)。付いていない・不正な場合は従来通り `no-cache` + `ETag`(毎回再検証、304対応)。404(該当id・アイコン無し)は常に `no-store`(後からアイコンが付く可能性があるため) |
| `/api/stream` | `no-cache` + `X-Accel-Buffering: no`(SSE) |

## ルート一覧

認証列: 公開 = 誰でも / U = ログイン必須(`withAuth`) / A = 運営(`withAdmin`、緊急管理者は403) / A\* = 運営+緊急管理者可(`withUserAdmin`) / RL = レート制限 / CSRF = `Sec-Fetch-Site` 検査。

### ページ

| メソッド/パス | 認証 | 概要 |
|---|---|---|
| `GET /` | 公開 | モニター画面 |
| `GET /ranking` | 公開 | ランキング画面 |
| `GET /entry` | 公開 | 参加登録画面 |
| `GET /mypage` | 公開※ | マイページ(未ログイン時は案内のみ表示) |
| `GET /my` | 公開 | `/mypage` へ301リダイレクト(旧パス互換) |
| `GET /admin` | 公開※ | 運営画面(非運営には権限案内のみ表示) |
| `GET /setup` | 公開※ | 初回セットアップ(トークン一致 かつ 未セットアップDBのみ有効。セットアップ済みではトークン自体が発行されず常に404、ボディは `token_invalid.html`「このセットアップURLは無効です」) |
| `GET /archive` | 公開 | アーカイブ画面 |
| `GET /static/` | 公開 | 静的ファイル(7日キャッシュ) |
| `GET /a/{token}` | 公開・RL | トークンログイン → Set-Cookie(365日) → 302 `/mypage`(不一致404、ボディは `token_invalid.html`「このログインURLは無効です」。緊急管理者トークンは 302 `/admin`) |
| `POST /api/logout` | 公開・RL・CSRF | ログアウト(`tm_session` Cookieを削除して204。未ログインでも204) |

※ページ自体は常に200を返し、認証状態に応じた表示切替はテンプレート変数(`Authed`/`IsAdmin`)とページ内JSが行う。

### セットアップ

| メソッド/パス | 認証 | 概要 |
|---|---|---|
| `POST /api/setup` | 公開・CSRF | 初回イベント作成+最初の運営者登録(bodyのセットアップトークン必須) |

### リアルタイムストリーム

| メソッド/パス | 認証 | 概要 |
|---|---|---|
| `GET /api/stream?topics=…` | 公開(`orphan`のみ運営限定、緊急管理者も除外) | SSE。トピックはカンマ区切りで指定、未知のトピック名は黙って無視 |

### 公開スナップショット/読み取りAPI

| メソッド/パス | 認証 | 概要 |
|---|---|---|
| `GET /api/ranking` | 公開 | 現在のランキング(SSE `ranking` と同一形状、`?heat=N` でヒート別) |
| `GET /api/queue` | 公開 | `{"waiting":[...],"on_course":[...]}` |
| `GET /api/settings` | 公開 | イベント設定の公開サブセット(SSE `settings` と同形状) |
| `GET /api/recent?limit=` | 公開 | 直近の走行リザルト(モニターのRECENT用) |
| `GET /api/combinations/{d}/{v}/logs` | 公開 | ドライバー×車両の全走行明細+フィルタ内順位(ランキングと同じフィルタクエリ対応) |
| `GET /api/drivers` | 公開 | ドライバー一覧(アイコン本体は含まず `has_icon`/`icon_rev` のみ) |
| `GET /api/vehicles` | 公開 | 車両一覧(諸元・換算cc・クラス・紐づけドライバー、`has_icon`/`icon_rev`) |
| `GET /api/drivers/{id}/icon` | 公開 | JPEGアイコン(`?v=<icon_rev>` 付きなら7日キャッシュ、無しはETag再検証) |
| `GET /api/vehicles/{id}/icon` | 公開 | 同上(車両) |

### アーカイブ(終了イベントのみ、常に公開)

| メソッド/パス | 認証 | 概要 |
|---|---|---|
| `GET /api/archive/events` | 公開 | `status=closed` のイベント一覧(名前・作成/終了日時) |
| `GET /api/archive/{id}/ranking` | 公開 | 該当イベントのランキング(closedのみ、activeは404) |
| `GET /api/archive/{id}/recent` | 公開 | 該当イベントの走行記録 |

### 参加登録

| メソッド/パス | 認証 | 概要 |
|---|---|---|
| `POST /api/register` | 公開・RL・CSRF | 参加登録(車両は新規作成 or 既存への相乗り)→ Set-Cookie。レスポンスは`{driver_id, vehicle_id}`(+新規車両のゼッケン番号が重複していれば`number_warning:true`)。受付停止中(`staff`モード/`registration_open=false`/アクティブイベント無し)は403。車両アイコンはこのAPI自体では受け付けず、レスポンスの`vehicle_id`を使ってクライアントが`POST /api/mypage/vehicles/{id}/icon`へ追加でアップロードする(登録直後は新規車両とのエントリ紐づけ・セッションCookieが既に成立しているため認可を通る) |

### マイページ(参加者本人)

| メソッド/パス | 認証 | 概要 |
|---|---|---|
| `GET /api/mypage` | U・RL | プロフィール+車両+走行履歴+ログインURL |
| `PUT /api/mypage/profile` | U・RL・CSRF | 名前・区分変更 |
| `POST /api/mypage/icon` | U・RL・CSRF | 自分のアイコン変更 |
| `GET /api/mypage/qr` | U・RL | 自分のログインQR(PNG) |
| `POST /api/mypage/vehicles` | U・RL・CSRF | 車両追加(`{vehicle_id}`=相乗り / 諸元一式=新規作成+自動紐づけ) |
| `DELETE /api/mypage/vehicles/{id}` | U・RL・CSRF | 紐づけ解除(メイン車両は409。自分に紐づかない車両IDは404。過去の走行記録には影響しない) |
| `POST /api/mypage/vehicles/{id}/icon` | U・RL・CSRF | 自分が紐づく車両のアイコン変更 |
| `PUT /api/mypage/vehicles/{id}` | U・RL・CSRF | 自分が紐づく車両の編集(車両名・エンジン種別・排気量・過給・駆動クラス)。**ゼッケン番号はリクエストに含めても無視され現状維持**(運営専管項目。`/api/admin/vehicles/{id}`のみ変更可) |
| `PUT /api/mypage/main-vehicle` | U・RL・CSRF | メイン車両変更 |
| `POST /api/mypage/queue` | U・RL・CSRF | 出走待ち列自己投入(末尾、メイン車両)。`queue_self_entry` 無効時403、既にwaiting中は409 |
| `DELETE /api/mypage/queue` | U・RL・CSRF | 自分のwaiting取り下げ |
| `POST /api/mypage/queue/launch` | U・RL・CSRF | セルフ出走(自分が先頭 かつ センサーモードのみ、他は409) |
| `DELETE /api/mypage/queue/launch` | U・RL・CSRF | 出走取消(自分のon_courseがREADY=スタート未打刻のみ) |

### 運営 — コース制御・出走待ち列

| メソッド/パス | 認証 | 概要 |
|---|---|---|
| `POST /api/admin/course` | A・CSRF | 出走(出走待ち列先頭→on_course)。手計測モード時は `{client_ms}` がスタート打刻 |
| `POST /api/admin/course/start` | A・CSRF | 手動スタート打刻(センサー計測モードのフォールバック)。on_course中でREADY(未打刻)の最古車に `{client_ms}` を打刻。対象なし/センサーが先に打刻済みはどちらも409。センサー起点のスタート(`SensorStart`)も同じ `t_start_us IS NULL` のCASを経由するため、手動打刻とセンサー打刻のどちらが先に届いても後着側が409で負け、上書きは起きない |
| `POST /api/admin/course/finish` | A・CSRF | 大型ゴール(走行中の最古車をFIFOで確定)`{client_ms}`。センサー計測モードでも常に呼べる(手動ゴールのフォールバック用) |
| `POST /api/admin/course/{id}/finish` | A・CSRF | 個別完走(2台走行時の順序指定) |
| `DELETE /api/admin/course/{id}` | A・CSRF | 走行中止(canceled、ログ生成なし) |
| `POST /api/admin/course/{id}/undo-start` | A・CSRF | スタート取消 → waiting先頭へ復帰(打刻・PT・MC破棄) |
| `POST /api/admin/course/{id}/undo-goal` | A・CSRF | ゴール取消(確定演出の猶予中のみ。生成済みログを削除して走行継続に復帰、猶予経過後は409) |
| `PUT /api/admin/course/{id}/pt` | A・CSRF | PT加減 `{"delta":±1}`(0未満ガード)→ `{"pt_count":N}` |
| `PUT /api/admin/course/{id}/mc` | A・CSRF | ミスコース予約トグル → `{"mc_flag":bool}` |
| `POST /api/admin/course/adopt-orphan` | A・CSRF | 未割当走行中(孤児スタート)に出走待ち列先頭を割当 `{"orphan_id":N}`。センサー打刻をそのままスタート時刻として on_course 化。消費/失効済みIDや出走待ち列先頭の競合は409 |
| `DELETE /api/admin/course/orphan-runs/{id}` | A・CSRF | 未割当走行中エントリの破棄(センサー誤反応・スタート位置ミス用。ログ生成なし、生トリガーは `sensor_events` に残る)。消費/失効済みは409 |
| `POST /api/admin/queue` | A・CSRF | 出走待ち列追加 `{driver_id, vehicle_id}`(waiting重複409) |
| `PUT /api/admin/queue/{id}` | A・CSRF | 並び替え `{"position": 実数}`(隣接positionの中点を送る方式) |
| `DELETE /api/admin/queue/{id}` | A・CSRF | 出走中止(waitingから除外) |

### 運営 — ユーザー/車両/設定/イベント/ログ/エクスポート/センサー

| メソッド/パス | 認証 | 概要 |
|---|---|---|
| `GET /api/admin/users` | A\* | ユーザー一覧(role・main_vehicle含む) |
| `POST /api/admin/users` | A\*・CSRF | 運営代理登録(名前・区分のみ)→ `login_url` 返却 |
| `PUT /api/admin/users/{id}` | A・CSRF | リネーム・区分変更 |
| `DELETE /api/admin/users/{id}` | A・CSRF | ユーザー削除(論理削除、走行ログは残る。ログイントークンは即失効)。自分自身の削除・最後のadminの削除はいずれも409 |
| `POST /api/admin/users/{id}/reissue` | A\*・CSRF | トークン再発行(旧URL即失効)→ 新 `login_url` + QR |
| `PUT /api/admin/users/{id}/role` | A\*・CSRF | ロール変更(最後のadmin剥奪は409) |
| `POST /api/admin/users/{id}/icon` | A・CSRF | ユーザーアイコン変更 |
| `GET /api/admin/register-link` | A | 参加登録ページ(`/entry`)の固定URL+QR(ユーザ管理タブに表示)。トークンを含まない固定リンクのため失効・再発行の概念は無い |
| `POST /api/admin/vehicles` | A・CSRF | 車両追加 |
| `PUT /api/admin/vehicles/{id}` | A・CSRF | 諸元編集(順位・CSVへ即時反映) |
| `DELETE /api/admin/vehicles/{id}` | A・CSRF | 車両削除(論理削除、走行ログは残る) |
| `POST /api/admin/vehicles/{id}/icon` | A・CSRF | 車両アイコン変更 |
| `GET /api/admin/settings` | A | アクティブイベントの設定取得 |
| `PUT /api/admin/settings` | A・CSRF | 設定更新(`settings` SSE発火・ランキング再計算) |
| `PUT /api/admin/registration` | A・CSRF | 参加受付の開始/終了 `{"open":bool}` |
| `GET /api/admin/events` | A | イベント一覧(active/closed両方) |
| `POST /api/admin/events` | A・CSRF | 新規イベント作成 `{name, copy_from_last}`(アクティブが既に在れば409) |
| `POST /api/admin/events/{id}/close` | A・CSRF | イベント終了(on_course残存時409、waitingは自動キャンセル)。[[Event-Guide]] 参照 |
| `GET /api/admin/logs?page=` | A | 全ログ(削除済み・未割当含む)+ページング |
| `POST /api/admin/logs` | A・CSRF | 手動ログ追加(`timestamp_ms` 省略時は現在時刻、source=manual) |
| `PUT /api/admin/logs/{id}` | A・CSRF | ログ編集(走者/車両/raw/PT/MC → `edited_at` 更新) |
| `DELETE /api/admin/logs/{id}` | A・CSRF | 論理削除 |
| `PUT /api/admin/logs/{id}/assign` | A・CSRF | 未割当ログへの走者・車両割当(対応する `orphan` 警告は自動クリア) |
| `DELETE /api/admin/orphans/{id}` | A・CSRF | `orphan` トピックの警告1件を消す(メモリ上の警告のみ。ログ・生トリガーには触れない) |
| `DELETE /api/admin/orphans` | A・CSRF | `orphan` トピックの警告を全消去 |
| `GET /api/admin/export?type=ranking\|combination\|logs` | A | CSVエクスポート(UTF-8 BOM付き、ランキングと同じフィルタクエリ対応) |
| `GET /api/admin/sensors` | A | センサー状態の現在値(`sensor_status` スナップショットと同形) |
| `DELETE /api/admin/sensors/{id}` | A・CSRF | `id`(`start`\|`goal` のみ)の無応答センサーをメモリ上の稼働状態(`last_seen_ms`/`loss_rate`/`ntp_offset_ms`)から破棄し、次回の `sensor_status` から一時的に除外する。`sensor_events`(生トリガーの重複排除台帳)や過去ログには一切触れない。直近ハートビートから15秒(`timing.DefaultUnresponsiveAfter`)未満なら409、`id`が`start`/`goal`以外なら400、そのセンサーを一度も受信していない/既に破棄済みなら404、dispatcher未起動(センサー受信ゴルーチン未配線)なら503。破棄後もハートビートを再受信すれば自動的に再登録される |

### 内部(会場LANのみ想定)

| メソッド/パス | 認証 | 概要 |
|---|---|---|
| `UDP :9999` | 内部 | ESP32からのトリガー/ハートビート受信。ハートビートには現在のロックアウト値(秒)を`{"type":"config","lockout_sec":N}`としてUDPで相乗り返信し、運営設定の変更を再起動なしで反映する(最大5秒) |
| `GET /api/internal/sensor-config` | 内部 | ESP32起動時のロックアウト設定取得(秒単位。アクティブイベント無し時はデフォルト10秒)。以降の変更はUDPハートビート応答で反映されるため、このエンドポイントは起動時の初回取得にのみ使われる。経路制限(LAN外非公開)はインフラ側の責務 |

すべての運営変更操作は `audit` テーブルに操作者 `driver_id` 付きで記録される。

## SSEトピック一覧

`GET /api/stream?topics=ranking,on_course,queue,sensor_status,orphan,settings,time,directory`

サーバーはトピック毎の最新スナップショットをメモリ保持し、**新規接続時に購読トピックの現在値を即時送出**する(初期化と再接続が同一パス)。差分ではなく毎回フルスナップショットを配信するため、切断・再接続時の取りこぼしが構造的に発生しない。SSEレスポンスは `gzip` 圧縮+イベント毎の2段フラッシュ(`gzip.Writer.Flush()` → `http.Flusher.Flush()`)で送出される。送信バッファ(16イベント)が詰まった遅いクライアントは即切断される(1台の不調が全体を止めない)。

| トピック | 内容 | 発火 / 認証 |
|---|---|---|
| `ranking` | 順位付け済み行の配列 | ログ増減・編集・設定変更時 / 公開 |
| `on_course` | コース上車両の配列(`queue_id`, driver, vehicle, `t_start_us`(null=READY), `pt_count`, `mc_flag`, `finish`(確定演出中のみ)) | 出走/打刻/PT/MC/確定/取消 / 公開 |
| `queue` | waiting行の配列(position順) | 追加/削除/並替/消費 / 公開 |
| `sensor_status` | センサー毎の `last_seen_ms` / `loss_rate` / `ntp_offset_ms` | ハートビート受信毎 / 公開 |
| `orphan` | `{"items":[...],"runs":[...]}` — `items`=警告配列(`id`, `kind`, `at_ms`, `detail`, `log_id`(未割当ログ警告のみ))、`runs`=未割当走行中(ゴール待ちの孤児スタート)の配列(`orphan_id`, `t_start_us`, `at_ms`)。いずれもメモリ上の状態でサーバー再起動で消える | 発生・解消・破棄・割当時 / **運営限定** — 唯一 `isAdmin(r)` チェックが入るトピック(非adminが指定しても黙って除外) |
| `settings` | イベント設定の公開サブセット | 運営が設定変更時 / 公開 |
| `time` | `{"server_ms": ...}` | **25秒毎**(keep-alive兼務。クライアントは `offset = server_ms - Date.now()` で時刻同期) / 公開 |
| `directory` | `{"rev": N}` — ユーザー/車両マスタ(アイコン含む)が変わったことを知らせる変更カウンタ。中身は載せず「REST再取得のトリガー」専用。プロセス再起動で0にリセットされる(購読側は値の変化のみを見る) | ユーザー/車両/紐づけ/アイコン変更時 / 公開 |

購読分け(各テンプレートのJSが指定): monitor=`ranking,on_course,queue,time,directory,settings` / ranking=`ranking,time,directory,settings` / mypage=`queue,on_course,time,settings` / admin=全トピック。

> 補足: `directory` トピックは後発追加(ユーザー・車両・紐づけの変更通知)。旧設計書のトピック表には存在しない。

## センサーUDPプロトコル(要点)

ESP32(start/goal各1台)がサーバーの `UDP :9999`(`-udp` フラグで変更可)へ1パケット1JSONオブジェクトを送信します。ハードウェア構成・配線・ファームウェアの詳細は [[Sensor-Device]] を、計測精度の考え方は [[Timing-Accuracy]] を参照してください。

```jsonc
// トリガー(発火の瞬間。同一内容を50ms間隔で3連送)
{"type":"trigger","sensor_id":"start","boot_id":123456789,"seq":1,"timestamp_us":1720000000000000}
// ハートビート(5秒毎)
{"type":"hb","sensor_id":"goal","boot_id":123456789,"seq":42,"ntp_offset_ms":0.0}
```

- `sensor_id`: `"start"` | `"goal"`(ファームの `config.h` で焼き分け)。`boot_id`: 起動毎の乱数。`seq`: トリガー用とハートビート用で独立のカウンタ。
- 重複排除キーは `(sensor_id, boot_id, seq)`(`sensor_events` テーブルの UNIQUE 制約)。3連送の重複はこのキーで排除され、**全トリガーがまず `sensor_events` に保存されてから**ペアリングされる(ペアリング失敗時のセーフティネット)。
- ペアリングはFIFO: startトリガー → on_courseのうちスタート未打刻の最古の車へ打刻。goalトリガー → スタート済みの最古の車に紐づけてログ生成。
- **孤児トリガーの自動ペアリング**: スタート未打刻の車がいないstartトリガーは「未割当走行中」(orphan run)としてメモリ上のFIFOに保持され、(a) 走行中の車がいないgoalトリガーと自動ペアリングされて**未割当ログ**(driver/vehicle NULL、ランキング・直近リザルト対象外)を生成するか、(b) 運営が `POST /api/admin/course/adopt-orphan` で出走待ち列先頭を割り当てるか、(c) `DELETE /api/admin/course/orphan-runs/{id}` で破棄されるまで残る。`max_course_time_sec` を超えてゴールが来ないエントリは失効し警告化。goalトリガーはペアリング対象が何も無い場合のみ「ゴールセンサー反応 HH:MM:SS — 走行中の車両なし」警告になる(startトリガーの即時警告は存在しない)。
- タイムスタンプはESP32側の打刻(SNTPでサーバーのchronyに同期した時刻系)なので、無線遅延・再送・順序入替は計測誤差にならない。
- ハートビートの `ntp_offset_ms` は現行ファームウェアでは常に `0.0` 固定送信(実測未実装、サーバー側も表示用の参考値扱い)。
- 不正なJSON・未知の `type` は黙って破棄(ログ出力のみ)。
- 開発用シミュレータ: リポジトリの `tools/sensor-sim.py`(start/goal打刻・ハートビートをエミュレート)。
