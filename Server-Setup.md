サーバーのビルド・起動・常駐化(systemd)・リバースプロキシ/Cloudflare設定をまとめたページです。全体像は [[Home]]、運用の流れは [[Event-Guide]] を参照してください。

## ビルド

Go 1.22+ が必要です。外部依存は `modernc.org/sqlite`(CGO不要)と `github.com/skip2/go-qrcode` のみ。

```sh
go build ./cmd/timemon
```

本番機(Raspberry Pi等、arm64)向けクロスビルド:

```sh
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath \
  -ldflags "-s -w -X main.version=$(git rev-parse --short HEAD)" \
  -o timemon-linux-arm64 ./cmd/timemon
```

CIが `linux/amd64` `linux/arm64` の両方をビルドし、タグ push (`v*`) 時にGitHub Releaseへ添付します。詳細は [[CI]]。

## CLIフラグ

`cmd/timemon/main.go` で定義されています。

| フラグ | デフォルト | 説明 |
|---|---|---|
| `-addr` | `:8080` | HTTP待受アドレス。数字のみ(例 `8080`)を渡すと `:8080` に正規化される |
| `-udp` | `:9999` | センサーUDP待受アドレス(ESP32からのtrigger/heartbeat受信) |
| `-db` | `./event.sqlite3` | イベントDBファイルパス。拡張子を省略すると `.sqlite3` が自動付与される。無ければ起動時に自動作成 |
| `-base-url` | (自動検出) | 外部から見えるベースURL。Setup URL・QRコード・ログインURL生成に使用。省略時は `-addr` のホスト部を使うか、LAN IPをUDP経由(実際のパケット送信はしない)で自動検出して `http://<IP>:<port>` を組み立てる |

起動例:

```sh
./timemon-linux-arm64 -addr 8080 -udp :9999 -db /var/lib/timemon/event.sqlite3 \
  -base-url https://timemon.example.org
```

## 初回セットアップ

未セットアップのDB(セットアップウィザード未完了 = `class_defs` 未作成)で起動すると、`web.NewServer` が一度限りのセットアップトークンを生成し、起動ログに出力します。

```
Setup URL: http://192.168.1.10:8080/setup?t=<token>
```

URLの直下には同じ内容の**QRコード**もブロック文字で描画されるため、コンソールからスマホのカメラでそのまま開けます(暗い背景の端末向けの配色。白背景の端末では読めないことがあります)。

このURLを開き、イベント名・計測ルール(センサー/手計測、PTペナルティ、参加登録モード等)・換算係数・排気量クラス・ドライバー区分/駆動方式クラス・最初の運営者を入力して送信すると、

1. イベント行 (`events` テーブル、`status='active'`) とクラス定義がシードされる
2. 入力した運営者が `role='admin'` のドライバーとして作成される
3. この端末にセッションCookie (`tm_session`) が発行され、`/admin` へ遷移する
4. セットアップトークンは即座に失効する(以後 `/setup` はセットアップ済みDBでは常に404 — 運営が0人になっても再走しない。復旧は後述の緊急管理者ログインで行う)

## 緊急管理者ログイン(ログイン不能時の復旧)

全運営がログインURLを紛失した・運営が0人になった等、**誰も運営としてログインできなくなった状態**からの復旧手段です。セットアップ済みのDBで起動すると、`web.NewServer` は毎回新しい**緊急管理者トークン**を生成し、起動ログに出力します。

```
Emergency admin URL (keep secret; rotates on every restart): http://192.168.1.10:8080/a/<token>
```

URLの直下にはSetup URLと同様、スマホでスキャンできる**QRコード**が描画されます。

- このURLは**プロセス生存中ずっと有効**で、トークンは起動(再起動)ごとに新しくなります。起動ログ(`journalctl -u timemon`)を読める人はサーバー管理者そのものであり、DBを直接編集できる権限を既に持っているため、ログ経由で新たな権限が漏れることはない、という整理です。
- ログインするとドライバー行を持たない合成の緊急管理者(`emergency-admin`, ID=0)として `/admin` に入れます。
- **復旧手順**: 緊急URLを開く → `/admin` のユーザー管理へ → 対象運営の「トークン再発行」(新しいログインURLとQRが表示される)、または既存ユーザーの昇格/新規作成→昇格 → 表示されたログインURLでその実運営としてログインし直す。
- 緊急管理者の権限は**ユーザー管理のみ**に制限されています: `/admin` にはユーザタブだけが表示され、できる操作はユーザー一覧・新規登録・トークン再発行・運営権限の付与/解除の4つです。それ以外の運営API(出走・ログ・車両・設定・イベント・CSV・センサー、ユーザーのリネーム/アイコン変更を含む)はサーバー側で403になります(ナビの Mypage も非表示 — ドライバー行が無いため)。
- トークンは起動ごとに変わるため、必ず**最新の起動分**のログを参照してください。

## systemd サービス化

`/etc/systemd/system/timemon.service` の例:

```ini
[Unit]
Description=timemon gymkhana time monitor
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=timemon
Group=timemon
WorkingDirectory=/opt/timemon
ExecStart=/opt/timemon/timemon-linux-arm64 -addr 8080 -udp :9999 -db /var/lib/timemon/event.sqlite3 -base-url https://timemon.example.org
Restart=always
RestartSec=2
# 会場LANでの直接HTTPログインを許容するため80/443へのbindは行わない(前段のプロキシ/Tunnelが終端)
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now timemon
```

### DBとバックアップの配置

- DBファイル(`-db` で指定したパス)と、その隣に自動作成される `snapshots/` ディレクトリを同じ永続ボリュームに置く。
- サーバーは1時間毎に `VACUUM INTO` で `snapshots/{unix秒}.sqlite3` へ一貫性のあるスナップショットを書き出す(`cmd/timemon/main.go` の `vacuumLoop`)。アプリ自身が持つバックアップ機能はこれのみで、世代管理・外部への転送は行わない。
- `snapshots/` ディレクトリを Nextcloud クライアント等で外部同期するのが想定運用(アプリ外のレイヤー)。イベント当日はディスク容量とスナップショット転送先の空き容量を事前に確認しておく。

### アップグレード手順

バイナリを新しいものに差し替えて再起動するだけで完了します(DBファイルはそのまま)。

```sh
sudo systemctl stop timemon
sudo cp timemon-linux-arm64-new /opt/timemon/timemon-linux-arm64
sudo systemctl start timemon
journalctl -u timemon -f
```

- 起動時、`internal/store.Store.Open` が DB の `PRAGMA user_version` を見て、今回のバイナリが期待する最新のスキーマより古ければ `internal/store/migrate.go` のマイグレーションステップ(冪等な `ALTER TABLE` 等)を順に適用します。適用対象があった場合のみ、起動ログに以下のような行が出ます。

  ```
  store: migrated to version N (<ステップ名>)
  ```

  適用対象が無いバージョンアップ(コード変更はあってもDBスキーマは不変)では、この行は出ません。

- マイグレーション適用**前**に、`VACUUM INTO` で DB と同じディレクトリの `snapshots/premigrate-<unix秒>-v<旧バージョン>.sqlite3` へバックアップが自動生成されます(既存の1時間毎バックアップとは別ファイル、[[Architecture]] のバックアップ節参照)。このバックアップ自体が失敗した場合(ディスク容量不足など)は**サーバーが起動せずエラー終了**します — DBは一切変更されていないので、原因を解消してから同じバイナリで再起動すれば問題なく続行されます。
- マイグレーションは前進のみで、ダウングレード(down migration)の仕組みはありません。アップグレード後に問題が見つかった場合のロールバック手順は:
  1. `sudo systemctl stop timemon`
  2. 旧バイナリに戻す
  3. 該当する `snapshots/premigrate-*.sqlite3` を `-db` で指定しているパス(例 `/var/lib/timemon/event.sqlite3`)に上書きコピー(アップグレード後に生成されたデータが失われる点に注意)
  4. `sudo systemctl start timemon`
- コミット前の実データ確認は [`/live-check`](https://github.com/macky34/gymkhana-time-monitor/blob/main/.claude/skills/live-check/SKILL.md) スキルで行います。Phase A(一時DBに対するシミュレータ自動E2E検証)→ Phase B(本番 `event.sqlite3` の一時コピーでの人間による最終確認)の2段階構成で、Phase Bでは本番DBコピーに対して同じマイグレーション経路を通し、上記のログ行・バックアップ生成を人間の目で確認します。Phase Bでは PC画面とスマホ画面を同時に表示して確認します。X11転送が使える環境では `tools/dual-browser.sh` でChromiumを2窓自動起動し、使えない環境ではURL提示のみになります。

### ログの確認

```sh
journalctl -u timemon -f          # リアルタイム追跡
journalctl -u timemon --since today
```

Setup URL・センサーのペアリングエラー・orphan警告などは標準出力/標準エラーへ出るため、`journalctl` でそのまま確認できます。

## リバースプロキシ

`/api/stream` はSSE(Server-Sent Events)です。プロキシ側でレスポンスバッファリングを無効化しないと、イベントがクライアントに届かない、または大幅に遅延します。

### nginx

```nginx
location /api/stream {
    proxy_pass http://127.0.0.1:8080;
    proxy_buffering off;
    proxy_read_timeout 1h;
    proxy_set_header Connection '';
    proxy_http_version 1.1;
}

location / {
    proxy_pass http://127.0.0.1:8080;
}
```

### Caddy

```caddyfile
timemon.example.org {
    reverse_proxy 127.0.0.1:8080 {
        flush_interval -1
    }
}
```

`flush_interval -1` で即時フラッシュ(バッファリングなし)になります。

## Cloudflare設定の確認ポイント

サーバー自身が `Cache-Control` を出し分けています(`internal/web/middleware.go` の `withCacheControl`)。Cloudflare(CDN/Tunnel)は**オリジンのヘッダーを尊重する**設定にしてください。独自のCache Rule/Page Ruleでこれを上書きしないよう注意が必要です。

| パス | オリジンが返すヘッダー | Cloudflare側で確認すること |
|---|---|---|
| HTML(`/` `/ranking` `/admin` 等)・`/api/*`(icon除く) | `Cache-Control: no-store` | エッジでキャッシュしない設定になっていること |
| `/api/drivers/{id}/icon`, `/api/vehicles/{id}/icon` | `Cache-Control: no-cache` + `ETag` | 再検証(revalidate)は許可、無条件キャッシュはしない。ETag再検証リクエストがオリジンまで通ること |
| `/static/*` | `Cache-Control: public, max-age=604800`(7日) | エッジキャッシュ推奨。埋め込みアセットはバイナリと一緒にバージョン管理されているため、更新時はバイナリ再デプロイでキャッシュキーが変わる前提 |
| `GET /api/stream` (SSE) | `Content-Encoding: gzip`, `X-Accel-Buffering: no` | Cloudflareのバッファリング・タイムアウト設定でSSE接続が途中で切られないこと(長時間接続を許可する設定、Timeoutを十分長く) |

`/admin` と `/api/admin/*` は Cloudflare Access 等のインフラ側アクセス制御を追加で設定することを推奨します(アプリ内の認証はLAN直アクセスにも効く本命の防御ですが、経路防御として二重化する設計です)。
