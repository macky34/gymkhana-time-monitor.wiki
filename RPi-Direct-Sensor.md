# Raspberry Pi に光電センサーを直結する

ESP32 を介さず、サーバである Raspberry Pi の GPIO に光電センサーを直接配線する構成のガイドです。WiFi・時刻同期が不要になるためセットアップが単純で、クロックが 1 つになるためドリフト起因の誤差もなくなります(精度の比較は [[Timing-Accuracy]] 参照)。センサーとサーバをケーブルで結べるレイアウト(スタート/ゴールが近い、または RPi をコース脇に置ける)に向きます。

ESP32 デバイスを使う標準構成 → [[Sensor-Device]]

## 1. 構成

```
[光電センサー(start)] ──ケーブル── GPIO17 ─┐
                                           ├─ [Raspberry Pi]
[光電センサー(goal)]  ──ケーブル── GPIO27 ─┘    - timemon (UDP :9999)
                                                 - rpi-gpio-sensor.py ×2 (--sensor-id start / goal)
```

ブリッジスクリプト `tools/rpi-gpio-sensor.py` が GPIO の立ち下がりエッジ(ビーム遮断)を検出し、ESP32 ファームウェアと**同一の UDP プロトコル**(トリガー 3 連送 + ハートビート)で localhost の timemon へ送信します。timemon 側からは ESP32 センサーと区別がつかないため、サーバ側の設定変更は不要です。

## 2. 回路

### 2.1 直結(最小構成)

NPN オープンコレクタ出力のセンサーなら、プルアップだけで RPi GPIO に接続できます。

```
  12/24V電源(+) ──────────┬── センサー 茶(Vs+)
                          │
  12/24V電源(GND) ───┬────┴── センサー 青(0V)
                     │
                     └──────── RPi GND (pin 6等)  ★共通GND必須
                                │
  センサー 黒(NPN-OC出力) ──────┼──── RPi GPIO17 (pin 11)
                                │        │
                                │      [10kΩ]  プルアップ
                                │        │
                                └────── RPi 3.3V (pin 1)
```

- **RPi の GPIO は 3.3V 耐圧・5V トレラントなし**です。プルアップは必ず 3.3V ピンへ。12/24V へのプルアップや、内部プルアップ付き(電圧出力型)センサーの直結は GPIO を破壊します。
- ブリッジスクリプトは GPIO の**内蔵プルアップ(約 50〜65kΩ)を有効化**するため、短いケーブルなら外付け抵抗なしでも動作します。ただし内蔵は高抵抗でノイズに弱いため、**外付け 10kΩ を推奨**(長いケーブルでは 4.7k〜2.2kΩ)。
- ダークオン(遮断で出力 ON=Low)設定にしてください([[Sensor-Device]] §2.2 と同じ)。

### 2.2 共通 GND の注意

12/24V 電源の GND と RPi の GND を接続しないと信号が成立しません。一方で、GND を共有すると 12/24V 系のノイズ・サージ(長いケーブル、モーターやインバータの近く)が RPi に回り込むリスクがあります。**恒設・屋外・ケーブルが長い場合は §2.3 のフォトカプラ絶縁を推奨**します。

### 2.3 フォトカプラ絶縁(推奨)

PC817 / LTV817 等の汎用フォトカプラ(この 2 つはピン配置・特性とも互換)で 12/24V 系と RPi を電気的に分離します。GND を共有しないため、ノイズ・サージ・配線ミスから RPi を守れます。

```
  12/24V側 (絶縁)                       │   RPi側
                                        │
  12/24V(+) ──[R1]──┐                   │        RPi 3.3V
                    │                   │           │
                 PC817 LED(1-2pin)      │        [R2 10kΩ]
                    │                   │           │
  センサー黒(NPN) ──┘                   │  PC817 C(4pin) ──── GPIO17
                                        │  PC817 E(3pin) ──── RPi GND
  センサー青(0V) ── 12/24V GND          │
                                        │  ★左右のGNDは接続しない
```

動作: ビーム遮断 → センサー NPN 出力が ON(0V へシンク)→ 12/24V(+) から R1・フォトカプラ LED を通って電流が流れる → 出力トランジスタ ON → GPIO が Low。**論理は直結時と同じ立ち下がり**なのでスクリプト側の変更は不要です。

| 電源電圧 | R1(LED 電流 ≒10mA) | R2(プルアップ) |
|---|---|---|
| 12V | 1kΩ (1/4W) | 10kΩ |
| 15V | 1.2kΩ (1/2W) | 10kΩ |
| 24V | 2.2kΩ (1/2W) | 10kΩ |

R1 は `(電源電圧 − LED 順方向電圧 1.2V − センサー残留電圧 1V) ÷ LED 電流` で算出しています(15V なら (15−1.2−1)÷0.01 = 1,280Ω → 標準値 1.2kΩ)。センサーの残留電圧を最悪値の 2V で見積もっても電流は 1〜2mA しか変わらないため、機種による作り分けは不要です。

> PC817 / LTV817 の CTR(電流伝達率)劣化を見込み、LED 電流は 5〜10mA 程度を確保してください。高速性は不要です(車両通過は ms オーダー)。CTR が最低ランク(A = 50%)でもコレクタ電流は 4mA 以上取れ、10kΩ プルアップに必要な 0.33mA に対して大幅な余裕があります。

**ピン配置(PC817 / LTV817 共通、4 ピン DIP)** — パッケージ上面のドット(●)がピン 1。刻印を正しく読める向きで左上がピン 1、以降反時計回りです。

| ピン | 機能 | 接続先 |
|---|---|---|
| 1 | LED アノード(+) | R1 経由で 12/24V(+) |
| 2 | LED カソード(−) | センサー黒(NPN 出力) |
| 3 | エミッタ(E) | RPi / ESP32 の GND |
| 4 | コレクタ(C) | GPIO(+ R2 で 3.3V へプルアップ) |

> **LED 側(1-2)を逆に挿すと、点灯しないだけでなく素子が壊れます。** センサー ON 時に LED へ逆電圧がかかり、逆耐圧(約 6V)を超えるためです。また東芝 TLP 系など**ピン配置の異なる 4 ピン品**もあるので、他の型番に替える場合は必ずデータシートで確認してください。

### 2.4 ケーブル長の注意

- 信号線が長いほど容量負荷とノイズ拾得が増えます。**目安 10m 超ならツイストペア(信号と GND を対で撚る)またはシールド線**を使い、プルアップを 4.7k〜2.2kΩ に下げてください。
- チャタリング様のノイズはソフトウェア側のロックアウト(既定 800ms)で吸収されますが、誤トリガー(車両がいないのに Low パルス)はロックアウトでは防げません。配線品質が第一です。
- さらに長距離(数十 m)では、センサー側にリレーやラインドライバを置く、あるいは ESP32 構成([[Sensor-Device]])への切替を検討してください。特に**RPiとセンサーの間が100m前後離れてWiFiが届かない会場**では、ESP32構成のESP-NOW中継モード([[Sensor-Device]] §6)が使えます。start/goal 2台のESP32がWiFiとは別の直接無線(ESP-NOW)で通信し、電波状況の良い方だけがWiFiでRPiとやり取りするため、RPi直結よりも設置の自由度が高くなります。

## 3. ブリッジスクリプト tools/rpi-gpio-sensor.py

### 3.1 仕様

| 項目 | 内容 |
|---|---|
| エッジ検出 | libgpiod v2 API、立ち下がり(falling)、内蔵プルアップ有効 |
| 打刻 | カーネルが割り込み時に押す **CLOCK_REALTIME タイムスタンプ**(=`time.time()` と同じウォールクロック)を μs で使用。非対応の古いカーネルでは読み出し時刻にフォールバック |
| デバウンス | ソフトウェアロックアウト。既定 800ms、`--lockout-ms` で変更(ファームウェアと同ロジック: 最初のエッジ採用、以後窓内は破棄) |
| プロトコル | ファームウェアと同一(trigger 3 連送 50ms 間隔 / hb 5 秒毎 / `boot_id`=起動時乱数 / `seq` 増分) |
| 送信先 | 既定 `127.0.0.1:9999`(`--host` / `--port` で変更) |
| 依存 | Python 3 標準ライブラリ + `gpiod`(v2 バインディング)のみ |
| 耐障害 | GPIO・送信エラーはログして再試行し、プロセスは落ちない |

### 3.2 インストール

libgpiod **v2** の Python バインディングが必要です。Raspberry Pi OS Bookworm の apt パッケージ `python3-libgpiod` は旧 v1 API のため使えません。pip でインストールします:

```sh
sudo apt install python3-venv python3-dev
python3 -m venv ~/timemon-venv
~/timemon-venv/bin/pip install gpiod
```

### 3.3 実行

```sh
# startセンサー (GPIO17=物理pin11)
~/timemon-venv/bin/python3 tools/rpi-gpio-sensor.py --sensor-id start --gpio 17

# goalセンサー (GPIO27=物理pin13)
~/timemon-venv/bin/python3 tools/rpi-gpio-sensor.py --sensor-id goal --gpio 27
```

| オプション | 既定値 | 説明 |
|---|---|---|
| `--sensor-id` | (必須) | `start` \| `goal` |
| `--gpio` | (必須) | BCM 番号(物理ピン番号ではない) |
| `--chip` | `/dev/gpiochip0` | gpiochip デバイス。**古いカーネルの RPi 5 では GPIO ヘッダが `gpiochip4`** の場合あり(`gpioinfo` で確認) |
| `--host` / `--port` | `127.0.0.1` / `9999` | timemon の UDP 待受 |
| `--lockout-ms` | `800` | デバウンスロックアウト(ms) |

動作確認: ビームを手で遮り、コンソールに `[trigger] seq=1 ts=...` が出て、timemon の管理画面に打刻が届くこと(コース上に車がいない場合、startセンサーは出走タブの「未割当走行中」カード、goalセンサーはログタブの警告として現れる)。ハートビートは管理画面のセンサー状態に 5 秒毎に反映されます。

> **注意**: 管理画面のロックアウト設定(`/api/internal/sensor-config`)は ESP32 が起動時に取得するものです。本スクリプトはサーバから取得しないため、変更する場合は `--lockout-ms` を指定して再起動してください。

### 3.4 systemd による自動起動

`/etc/systemd/system/timemon-sensor-start.service`:

```ini
[Unit]
Description=timemon GPIO sensor bridge (start)
After=network.target

[Service]
ExecStart=/home/pi/timemon-venv/bin/python3 /home/pi/timemon/tools/rpi-gpio-sensor.py --sensor-id start --gpio 17
Restart=always
RestartSec=2
User=pi
# gpiodグループ等でGPIOアクセス権を付与している場合は User を調整

[Install]
WantedBy=multi-user.target
```

goal 用には `--sensor-id goal --gpio 27` に変えた `timemon-sensor-goal.service` を作成し:

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now timemon-sensor-start timemon-sensor-goal
journalctl -u timemon-sensor-start -f    # ログ確認
```

## 4. chrony 設定

直結構成ではサーバ自身のクロックで打刻するため、**時刻同期は計測精度に関係ありません**(start/goal とも同一クロック)。chrony なしでも計測は成立します。

ただし **ESP32 センサーを併用する場合**(例: start は直結、goal は ESP32)は、ESP32 の SNTP 同期先として chrony が必要です。`/etc/chrony/chrony.conf` に追記:

```
# センサーのLANからのNTP/SNTP問い合わせを許可
allow 192.168.50.0/24

# 上流NTPに到達できない現地運用でも自身の時刻を配る
local stratum 10
```

```sh
sudo systemctl restart chrony
chronyc tracking     # 動作確認
```

`local stratum 10` により、インターネット非接続の現地でも ESP32 への SNTP 応答が返ります。混在構成の誤差は「RPi クロックと ESP32 の同期誤差」がそのまま乗るため、[[Timing-Accuracy]] の sensor モードの議論が適用されます。
