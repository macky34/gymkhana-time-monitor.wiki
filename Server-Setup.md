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

## Raspberry Pi の構築手順

計測サーバー(Raspberry Pi 5 / Raspberry Pi OS = Debian 13 系)を新規に立ち上げる手順です。以下はいずれも**省くと必ず詰まる**項目で、実際に一通り踏んだ結果をまとめています。以降 `<user>` はログインユーザー名に読み替えてください。

### 1. 実行ユーザーの作成

後述の systemd ユニットは `User=timemon` で動くため、**先にユーザーを作成しないとサービスが `status=217/USER` で起動失敗**します。

```sh
sudo groupadd --system timemon
sudo useradd --system --gid timemon --home-dir /var/lib/timemon --shell /usr/sbin/nologin timemon
sudo mkdir -p /var/lib/timemon /opt/timemon
sudo chown -R timemon:timemon /var/lib/timemon /opt/timemon
```

サーバーは DB ファイルの隣に `snapshots/` を自動作成して書き込むため、**`-db` で指定したパスの親ディレクトリに書き込み権限が必要**です。既存 DB を移設した場合は所有者の変更も忘れずに。

### 2. 時刻同期(chrony)

sensor モード([[Sensor-Device]])では ESP32 が起動時と 1 時間毎に SNTP でサーバへ同期します。**Raspberry Pi OS の既定は `systemd-timesyncd` で、これはクライアント専用のため SNTP を配れません。**

```sh
sudo apt install -y chrony      # systemd-timesyncd は自動的に置き換わる
```

`/etc/chrony/chrony.conf` に追記:

```
allow 192.168.50.0/24    # センサーのサブネットからの問い合わせを許可
local stratum 10         # 上流NTPに到達できない現地でも自身の時刻を配る
```

**`local stratum 10` は必須です。** これが無いと、インターネットに出られない会場では chrony が「自分は未同期」と判断して stratum 16 を返し、ESP32 はそれを有効な時刻として受け付けません。結果として **LED が点滅したまま永久に打刻できなくなります**。

```sh
sudo systemctl restart chrony
chronyc tracking                 # Stratum が表示されること
sudo ss -ulnp | grep :123        # chronyd が 0.0.0.0:123 で待受していること
```

### 3. 会場用ホットスポット(AP)

ESP32 と運営端末を収容する WiFi を Raspberry Pi 自身が提供します。

```sh
# 無線の国設定(未設定だとAPが起動しません)
sudo raspi-config nonint do_wifi_country JP

sudo nmcli connection add type wifi ifname wlan0 con-name timemon-hotspot ssid timemon-lan
sudo nmcli connection modify timemon-hotspot \
  802-11-wireless.mode ap \
  802-11-wireless.band bg \
  802-11-wireless.channel 6 \
  ipv4.method shared \
  ipv4.addresses 192.168.50.1/24
sudo nmcli connection modify timemon-hotspot \
  802-11-wireless-security.key-mgmt wpa-psk \
  802-11-wireless-security.proto rsn \
  802-11-wireless-security.pairwise ccmp \
  802-11-wireless-security.group ccmp \
  802-11-wireless-security.psk "<パスワード>"
```

外せない設定とその理由:

| 設定 | 理由 |
|---|---|
| `band bg` | **2.4GHz 固定。** ESP32 DevKit と XIAO ESP32C6 は 2.4GHz 専用。`a`(5GHz)にすると 1 台も繋がりません(XIAO ESP32C5 はデュアルバンドですが、ファーム側で 2.4GHz に固定しています) |
| `proto rsn` / `pairwise ccmp` / `group ccmp` | **WPA2 を明示。** 省略すると WPA1 を含む構成になることがあり、Arduino core 3.x は最低 WPA2 を要求するため **理由コード 211(`NO_AP_FOUND_IN_AUTHMODE_THRESHOLD`)で接続拒否**されます。ESP32 が繋がらないときはまずここを疑ってください |
| `ipv4.method shared` | NetworkManager 内蔵の dnsmasq が DHCP 配布と NAT を担当。センサーは自動で IP を取得し、上流があればインターネットにも出られます |
| `ipv4.addresses 192.168.50.1/24` | `config.h` の `RPI_HOST` および chrony の `allow` と一致させる |
| `channel 6` | 1/6/11 のいずれか(この 3 つだけが互いに重ならない)。ただし **6 は市販ルーターの初期値で混みやすい**ので、当日スキャンして空いているものを選ぶのが確実です |

### 4. 自宅 WiFi と会場 AP の自動切り替え

**内蔵 WiFi は AP とクライアントを同時に兼ねられません。** AP を有効にした瞬間、それまでの WiFi クライアント接続は切断されます。

`autoconnect-priority` を使うと、**自宅では通常のクライアント接続、圏外(会場)では自動で AP** という動作にできます。NetworkManager は「スキャンで見つかる接続」から優先度の高い順に選び、AP モードのプロファイルは外部 AP に依存しないため常に利用可能と判定されるためです。

```sh
sudo nmcli connection modify "<自宅WiFiの接続名>" connection.autoconnect yes connection.autoconnect-priority 100
sudo nmcli connection modify timemon-hotspot      connection.autoconnect yes connection.autoconnect-priority 10
```

これで**どこにいても必ず入り口が残ります**(自宅 = LAN 経由、会場 = `ssh <user>@192.168.50.1`)。

> **優先度を明示しないとロックアウトします。** 両者が同じ優先度だとホットスポット側が勝ち、`connection down` しても NM が再び AP として掴み直すため、クライアント接続に戻れなくなります。

**切り替えの実地テストは SSH が切れます。** 自動復帰を仕掛けてから試してください。

```sh
sudo systemd-run --on-active=300 nmcli connection up "<自宅WiFiの接続名>"   # 5分後に自動で戻す
sudo nmcli connection down "<自宅WiFiの接続名>"                              # ここで切断される
```

この後 `timemon-lan` に繋いで `ssh <user>@192.168.50.1` で入れれば成功。放置しても 5 分で戻ります。

> **netplan 統合の注意**: Raspberry Pi OS (Debian 13) では NetworkManager が netplan と統合されており、**接続名が `netplan-wlan0-<SSID>` のような形になります**。設定の実体は `/etc/netplan/90-NM-<uuid>.yaml` で、`/run/NetworkManager/system-connections/` のファイルはそこから生成される一時ファイルです。`nmcli connection modify` での変更は netplan 側に書き戻されるので永続しますが、`nmcli connection show` で**実際の接続名を確認してから**操作してください。

### 5. 管理アクセス

- **会場**: ホットスポットに繋いで `ssh <user>@192.168.50.1`(固定 IP なので確実)
- **自宅**: 有線 LAN を挿しておくと、`wlan0` を AP にしたままでも `eth0` 側で SSH でき、切り替えのたびに閉め出される問題が消えます
- **遠隔**: Cloudflare Zero Trust を使う場合、**Public Hostname で SSH を公開する必要はありません**。Private Network に RPi の CIDR を登録し、WARP クライアントから届かせれば公開 DNS レコードを作らずに済みます。いずれにせよモバイル回線前提なので、**会場での主線はホットスポット直結**にしてください

### 6. USB テザリング(上流回線)

内蔵 WiFi を AP にすると同時にクライアントにはなれないため、インターネットが必要な場合は有線 LAN か USB テザリングを使います。NetworkManager が動いていれば基本的に挿すだけです。

```sh
# Android: 設定 → テザリング → USBテザリングON
ip link                  # usb0 または enxXXXX が現れる
nmcli device status      # connected なら自動設定済み

# iPhone の場合は先にドライバ側の準備が必要
sudo apt install -y usbmuxd libimobiledevice-1.0-6 libimobiledevice-utils
```

ホットスポットの `ipv4.method shared` が NAT を張るため、**センサーや運営端末もテザリング経由でインターネットに出られます**(追加設定不要)。テザリングのサブネット(Android は 192.168.42.0/24、iPhone は 172.20.10.0/28)は 192.168.50.0/24 と衝突しません。

> **⚠ 計測中にテザリングを抜き差ししないでください。** RPi には RTC が無く、オフライン起動直後の絶対時刻はずれています。その状態で競技を始めた後に接続すると chrony が**時刻をステップ補正**し、ESP32 が張ったアンカーとの整合が崩れて**タイムが壊れます**。**競技開始前に時刻を確定させてから**センサーの電源を入れてください。完全オフラインで通す場合は `local stratum 10` により計測は成立します(絶対時刻はずれますが、タイムは差分なので問題ありません)。

## SD カードの運用

### 書き込みを減らす(常時稼働向け)

Raspberry Pi OS の最近の版は `noatime`・`/tmp` の tmpfs・zram swap が既定で有効なので、**残る主な書き込み元は journald** です。RAM のみに変更すると SD の摩耗を大きく減らせます。

```ini
# /etc/systemd/journald.conf
[Journal]
Storage=volatile
RuntimeMaxUse=64M
```

```sh
sudo systemctl stop systemd-journald.socket systemd-journald-dev-log.socket
sudo mv /var/log/journal /var/log/journal.disabled
sudo systemctl restart systemd-journald
sudo journalctl --header | grep "File path"    # /run/log/journal/... になっていること
```

稼働中は `journalctl` が通常どおり使え、**再起動でログが消えます**。障害解析でログを残したい場合は `Storage=persistent` + `SystemMaxUse=100M` を選んでください。

現状の確認:

```sh
findmnt -no OPTIONS /        # noatime が含まれるか
findmnt -no FSTYPE /tmp      # tmpfs か
/usr/sbin/swapon --show      # zram なら RAM 上なので SD に書かない
```

> **ext4 の `commit=` は延ばさないでください。** 書き込みをまとめれば摩耗は減りますが、電源断時に直近の打刻を失う危険があります。計測システムとしては安全側に倒すべきです。

### 破損の検出

SD カードには SMART に相当する仕組みがありません(eMMC の `life_time` / `pre_eol_info` は SD カードには存在しません)。**カードは壊れたデータをエラーなしで返すことがある**ため、I/O エラーが出ていなくても油断できません。

実際に、原因不明のクラッシュ(`systemd-journald` が SIGILL、`sshd-auth` が ELF エラーで接続を即切断)を追った結果、**カードの読み出しが非決定的に壊れていた**という事例がありました。有効だった検査手順を残します。

```sh
# 1. パッケージのチェックサム監査(最も直接的)
sudo dpkg -V

# 2. 読み出し安定性テスト(キャッシュを捨てて毎回ストレージから読む)
for i in 1 2 3; do
  sudo sh -c 'echo 3 > /proc/sys/vm/drop_caches'
  md5sum /usr/lib/systemd/systemd-journald /usr/bin/bash
done
```

判定の勘所:

- `dpkg -V` の結果が**実行のたびに変わる**なら、ディスク上の静的な破損ではなく**読み出しが不安定**。カードの故障です
- 2 のハッシュが毎回一致すれば健全。**壊れているカードでは、キャッシュを捨てた直後から `md5sum` や `sudo` 自体が segfault し始めます**
- Raspberry Pi OS では `/usr/share/firefox/distribution/distribution.ini` と `/usr/lib/modprobe.d/g_ether.conf` が**正常でも常に不一致**として出ます(OS 側が書き換えるファイル)。これらが**毎回同じように出るだけ**なら問題ありません
- 電源不足も似た症状を起こすので、切り分けに `vcgencmd get_throttled`(`0x0` なら正常)も確認してください

カードの素性は `/sys/block/mmcblk0/device/` で確認できます。製造日と容量が矛盾する(例: SDXC なのに 2009 年より前)、製品名が汎用文字列、シリアルが極端に小さい、といった場合は粗悪品を疑ってください。

```sh
for f in name manfid oemid serial date; do printf "%-8s: " "$f"; cat /sys/block/mmcblk0/device/$f; done
```

**常時稼働の計測サーバーには、SD カードより USB SSD / NVMe ブートを推奨します。**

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

### 自動アップデート

GitHub Releaseが公開されたら、RPi側が定期的にチェックして自動的にバイナリを差し替える仕組みです。**イベント運用中(`GET /api/settings` の `event_status=="active"`)は適用を見送り、次回の定期実行(既定1時間毎)で再チェック**します。計測中にサービスが再起動されて中断することはありません。

`tools/rpi-auto-update.sh` が本体です。現在稼働中のバイナリの `--version`(v0.3.0以降に追加。それより前のバイナリで初めて導入する場合は、まず手動で一度[アップグレード手順](#アップグレード手順)を実施して `--version` 付きのバイナリに入れ替えてから、以下のタイマーを有効化してください)と GitHub Releases API の `tag_name` を比較し、差異があり かつ イベント非アクティブ時のみ、ダウンロード→検証→バックアップ→`systemctl stop/start`→ヘルスチェック(失敗時は自動ロールバック)まで一貫して行います。

```sh
sudo cp tools/rpi-auto-update.sh /opt/timemon/rpi-auto-update.sh
sudo chmod 755 /opt/timemon/rpi-auto-update.sh
```

`sudo`権限が必要な操作(`systemctl stop/start`)を含むため、`timemon`ユーザーに `visudo` でパスワード無し実行を許可します(`/etc/sudoers.d/timemon-autoupdate`):

```
timemon ALL=(root) NOPASSWD: /usr/bin/systemctl stop timemon, /usr/bin/systemctl start timemon
```

systemdサービス・タイマー(`/etc/systemd/system/timemon-autoupdate.service` / `.timer`):

```ini
[Unit]
Description=timemon auto-update from GitHub Release

[Service]
Type=oneshot
User=timemon
ExecStart=/opt/timemon/rpi-auto-update.sh
```

```ini
[Unit]
Description=timemon auto-update timer

[Timer]
OnBootSec=5min
OnUnitActiveSec=1h
Persistent=true

[Install]
WantedBy=timers.target
```

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now timemon-autoupdate.timer
```

- ログは `journalctl -u timemon-autoupdate` で確認できます。イベント運用中で見送った場合は `event is active, deferring update to next scheduled run` と出ます。
- バックアップ(`/opt/timemon/timemon-linux-arm64.bak-<unix秒>`)は直近5世代のみ自動保持され、それより古いものは次回実行時に削除されます。
- ヘルスチェック(`GET /api/settings`)が失敗した場合は自動的に旧バイナリへロールバックします。ロールバック自体が失敗する(exit 5)場合のみ手動対応が必要です。
- DBスキーマのマイグレーションは通常のアップグレードと同じ経路(`internal/store/migrate.go`)を通るため、上記の「マイグレーション適用前のバックアップ」の挙動もそのまま適用されます。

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

## LAN内直接アクセス(Cloudflareを経由しない同一URL構成)

インターネット経由(`https://gtm.tm34.dev`、Cloudflare Tunnel)でもLAN内(会場ホットスポット)でも、**同じURL・同じ有効なHTTPS証明書**でアクセスできるようにする構成です。RPi自身がnginxでTLS終端し、LAN内クライアントは会場ホットスポットのDNSでこのRPiに直接解決されるため、会場のモバイル回線が不安定でもLAN内のアクセスはインターネットを経由しません。

### 構成の全体像

```
[インターネット] --Cloudflare Tunnel--> nginx:80(ACME challenge+proxy) --> timemon:8080
[会場ホットスポットLAN] --DNS override--> nginx:443(TLS終端+proxy) ------> timemon:8080
```

- Cloudflare Tunnelの Public Hostname(`gtm.tm34.dev`)の Service URL は `http://localhost:8080`(timemon直接)ではなく **`http://localhost:80`(nginx)** に向ける。これによりLet's EncryptのHTTP-01チャレンジがTunnel経由でRPiまで届く。
- nginxはポート80(ACME challenge配信+timemonへのプロキシ、Tunnel経由のインターネットアクセスもここを通る)とポート443(TLS終端、LAN内直接アクセス用)の両方を待ち受ける。
- 証明書はcertbotのwebroot方式(HTTP-01)で取得。DNS-01(Cloudflare APIトークン管理)は使わない。

### セットアップ手順

```sh
sudo apt-get install -y certbot nginx
sudo mkdir -p /var/www/certbot/.well-known/acme-challenge
sudo chown -R www-data:www-data /var/www/certbot
```

`/etc/nginx/sites-available/timemon`(80番+443番、443は証明書取得後に有効になる):

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name gtm.tm34.dev;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    location /api/stream {
        proxy_pass http://127.0.0.1:8080;
        proxy_buffering off;
        proxy_read_timeout 1h;
        proxy_set_header Connection '';
        proxy_http_version 1.1;
        proxy_set_header Host $host;
    }
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
    }
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name gtm.tm34.dev;
    ssl_certificate /etc/letsencrypt/live/gtm.tm34.dev/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/gtm.tm34.dev/privkey.pem;

    location /api/stream {
        proxy_pass http://127.0.0.1:8080;
        proxy_buffering off;
        proxy_read_timeout 1h;
        proxy_set_header Connection '';
        proxy_http_version 1.1;
        proxy_set_header Host $host;
    }
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
    }
}
```

```sh
sudo ln -sf /etc/nginx/sites-available/timemon /etc/nginx/sites-enabled/timemon
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl restart nginx   # reloadでは反映されないことがある(反映漏れの実例あり)。restartが確実
```

Cloudflareダッシュボード(Zero Trust → Networks → Tunnels → 対象トンネル → Public Hostname)で、`gtm.tm34.dev` の Service URL を `http://localhost:8080` から **`http://localhost:80`** に変更する(手動、1回のみ)。

証明書取得(HTTP-01、webroot。メール登録なしで進める場合は失効前通知が来ない点に注意):

```sh
sudo certbot certonly --webroot -w /var/www/certbot -d gtm.tm34.dev \
  --agree-tos --register-unsafely-without-email
# メール通知を受け取りたい場合は --register-unsafely-without-email の代わりに
# -m <email> を指定する
```

取得後、443番のserver blockを有効にするため(上記Caddyfile例には既に443を含めているので変更不要な場合が多いが)`sudo nginx -t && sudo systemctl restart nginx` で反映を確認する。

証明書自動更新時にnginxへ確実に反映させるためのdeploy hook:

```sh
sudo mkdir -p /etc/letsencrypt/renewal-hooks/deploy
printf '#!/bin/sh\nsystemctl restart nginx\n' | sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

`certbot.timer`(Debianパッケージに標準で入っている)が自動更新を担う。`sudo certbot renew --dry-run` で動作確認できる。

### LAN内DNS override

会場ホットスポット(`timemon-hotspot`、NetworkManagerの `ipv4.method shared` で `192.168.50.1/24` 固定)接続時、`gtm.tm34.dev` をRPi自身に解決させる:

```sh
sudo mkdir -p /etc/NetworkManager/dnsmasq-shared.d
echo 'address=/gtm.tm34.dev/192.168.50.1' | sudo tee /etc/NetworkManager/dnsmasq-shared.d/timemon.conf
```

`timemon-hotspot` 接続を張り直す(`nmcli connection up timemon-hotspot`)と反映される。**この動作確認はwlan0を使う接続の切替を伴うため、同じwlan0経由でSSH接続している状態でテストするとSSHが切断される**(有線LAN経由でSSHしている場合は問題ない)。会場での実運用時に、LAN内クライアントから `https://gtm.tm34.dev` にアクセスしてブラウザの証明書エラーが出ないこと・Cloudflareを経由せず低レイテンシで応答することを確認する。

- **`nslookup`はRPi自身では確認できない**: `dnsmasq-shared.d` の設定はhotspotクライアント向けに配布するDNSの内容であり、RPi自身のシステムDNS解決には影響しない(RPi上で`nslookup gtm.tm34.dev`を実行すると通常のパブリックDNS経由でCloudflareのIPが返る。これは想定通りで異常ではない)。確認は**hotspotに接続した別のクライアント端末**(スマホ・PC)で行うこと。
- **接続先IP切替直後、既にそのホスト名にアクセス歴があるブラウザで `SSL_ERROR_BAD_CERT_DOMAIN` 等の証明書エラーが出ることがある**: サーバー側の証明書自体は常に正しい(`gtm.tm34.dev` のCN・SANとも一致)。これは、ブラウザがCloudflare経由でアクセスしていた時のTLS接続情報(セッション再開・HTTP/2コネクション)を再利用しようとして、接続先IPが `192.168.50.1` に変わった後の状態と整合しなくなるために起きる。**ブラウザの再起動、またはシークレット/プライベートウィンドウでの再アクセスで解消する**。会場で参加者に同じURLへの切替を案内する際、この現象が起きる可能性を周知しておくとよい。

### 注意点

- 証明書は90日で失効する。`--register-unsafely-without-email` で登録した場合、失効前のメール通知が来ないため、`sudo certbot certificates` で有効期限を時々確認するか、後から `-m <email> --update-registration` でメール登録を追加するのが望ましい。
- 自動更新(`certbot.timer`)にはRPiがインターネットに到達できる必要がある(HTTP-01はTunnel経由で外部からの到達性に依存)。会場でモバイル回線が不安定な期間が90日以内に発生し続けても、次に安定した時に自動更新されるので実害は小さい。
