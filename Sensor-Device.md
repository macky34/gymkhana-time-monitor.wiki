# ESP32 センサーデバイス 設定ガイド

光電センサーの遮断エッジを ESP32 が μs 精度で打刻し、UDP でサーバ(Raspberry Pi)へ送信するセンサーデバイスの、ハードウェア組み立てからファームウェア書き込み・運用までの手引きです。

- サーバに光電センサーを直結する構成 → [[RPi-Direct-Sensor]]
- 計測精度の分析 → [[Timing-Accuracy]]

## 1. システム構成

```
[光電センサー(start)]--(信号線)--[ESP32 #1]~~~WiFi~~~+
                                                     |--> [Raspberry Pi]
[光電センサー(goal)]---(信号線)--[ESP32 #2]~~~WiFi~~~+     - timemon (UDP :9999)
                                                           - chrony (SNTP :123)
```

- start / goal 各 1 台、計 2 台の ESP32 を使用します。ファームウェアは共通で、`config.h` の `SENSOR_ID` だけが異なります。
- ESP32 は起動時と 1 時間毎に RPi 上の chrony へ SNTP 同期し、遮断エッジを **割り込み(ISR)内で μs 打刻** してから UDP JSON で送信します。無線の遅延や再送は打刻時刻に影響しません(詳細は [[Timing-Accuracy]])。

## 2. ハードウェア

### 2.1 対応ボード

| ボード | PlatformIO env | 備考 |
|---|---|---|
| Seeed Studio XIAO ESP32C5(既定) | `seeed_xiao_esp32c5` | 小型。240MHz/8MB flash。u.FL アンテナ付属(切替なし)。2.4/5GHz デュアルバンドだがファームで 2.4GHz 固定。`config.h.example` のデフォルト値はこのボード向け |
| Seeed Studio XIAO ESP32C6 | `seeed_xiao_esp32c6` | 小型。外部アンテナ(u.FL)切替可 |

### 2.2 光電センサー

想定するのは **NPN オープンコレクタ出力** の産業用光電センサー(回帰反射型・透過型など、DC 12〜24V 駆動)です。

- NPN オープンコレクタ出力は「検出時に出力線を GND へ引き込む(シンクする)」動作です。出力線自体は電圧を出さないため、**3.3V へのプルアップ抵抗を付ければそのまま ESP32 の GPIO に接続できます**。
- 遮光時(ビーム遮断時)に出力が ON(=Low)になる **ダークオン(D-ON / NC)設定** にしてください。ファームウェアは **立ち下がりエッジ = ビーム遮断** として打刻します。ライトオン設定の場合は通過の「終わり」を打刻してしまいます。

#### 2.2.1 使用機種と設定値

採用・検討した機種のカタログ値です(実測が必要な項目は後述)。

| 項目 | OMRON E3Z-R61 | KEYENCE PZ2-61 |
|---|---|---|
| 検出方式 | 回帰反射形(M.S.R. 偏光) | 回帰反射形(偏光) |
| 制御出力 | NPN オープンコレクタ 0〜100mA | NPN オープンコレクタ 100mA / 40V 以下 |
| 残留電圧 | 1V 以下(負荷 10mA 未満)/ 2V 以下(10〜100mA) | 1V 以下 |
| 負荷印加電圧 | DC26.4V 以下 | DC40V 以下 |
| 電源電圧 | DC12〜24V ±10%(リップル p-p 10% 以下) | DC12〜24V ±10%(同) |
| 消費電流 | 30mA 以下 | 35mA 以下 |
| 検出距離 | 0.1〜**4m**(反射板 E39-R1S) | 〜**2.5m**(反射板 R-2 付属) |
| 応答時間 | 1ms 以下 | 1ms 以下 |
| 動作切換 | 入光時 ON / 遮光時 ON(**本体スイッチ**) | LIGHT-ON / DARK-ON(**本体スイッチ**) |
| リード線 | 茶=+V / 青=0V / 黒=出力 / **白=未使用(空端子)** | **赤**=+V / 青=0V / 黒=出力 |
| 備考 | 本システムの標準機 | **生産終了**(後継 PZ-G61N) |

- **どちらも本体スイッチでダークオン(遮光時 ON)に設定**してください。
- **⚠ 電源 + の線色がメーカーで異なります。** OMRON は **茶**、KEYENCE は **赤** が +V です(0V=青・出力=黒は共通)。以降の配線図・カプラーのピン配置は OMRON の色で書いてあるので、**KEYENCE を繋ぐときは「茶」を「赤」に読み替えてください**。習慣で茶を探すと配線を取り違え、電源をショートさせます。
- **E3Z-R61 の白線は空端子**です。+V に触れるとショートするので必ず絶縁してください。
- **残留電圧と ESP32 の Low 判定**: 残留電圧の規格値は負荷電流基準の値で、本システムは 10kΩ プルアップのため約 0.33mA しか流さず、実測はこれを大きく下回るはずです。ただし E3Z-R61 の規格値 1V は ESP32 の Low 判定閾値(`VIL` = 0.25 × 3.3V = **0.825V**)と近接するため、設置時にテスターで遮光時の電圧を実測し **0.8V 未満**であることを確認してください(→ §4.3)。
- 両機種とも**偏光形**なので、光沢のある車体でも誤検出しにくい構成です。
- **検出距離は定格に対して余裕を見てください**。屋外では雨・汚れ・反射板のアライメントずれで実効距離が落ちます。センサー〜反射板が **2.5〜4m のスパンでは PZ2-61(定格 2.5m)は不足**するため、E3Z-R61 を使用します。
- start / goal で**機種を揃えると応答時間が差分で相殺**されます(→ [[Timing-Accuracy]])。

### 2.3 配線

```
  12/24V電源(+)            ──────────── センサー 茶(Vs+)

  12/24V電源(GND)          ──────┬───── センサー 青(0V)
                                 │
                                 └───── ESP32 GND  ★共通GND必須

  センサー 黒(出力/NPN-OC) ──────┬───── ESP32 SENSOR_GPIO
                                 │
                              [10kΩ]  プルアップ
                                 │
                                 └───── ESP32 3.3V
```

| 接続 | 内容 |
|---|---|
| センサー電源 | 12/24V 電源からセンサーの茶(+)・青(0V)へ |
| 共通 GND | **12/24V 電源の GND と ESP32 の GND を必ず接続**(これがないと信号が成立しません)。※これは**直結時**の話です。フォトカプラで絶縁する場合は**逆に接続してはいけません**(下記) |
| 信号線 | センサー黒(NPN 出力)→ ESP32 の `SENSOR_GPIO` |
| 線色の注意 | 上図は OMRON の色。**KEYENCE は電源 + が「赤」**(青・黒は同じ)→ §2.2.1 |
| プルアップ | `SENSOR_GPIO` ↔ 3.3V 間に 10kΩ(ファームは内部プルアップも有効化しますが、外付け 10kΩ を推奨。ケーブルが長い場合は 4.7kΩ 程度まで下げるとノイズに強くなります) |

> **⚠ レベル変換の注意**
> - **プルアップは必ず ESP32 の 3.3V へ**。12/24V や 5V へプルアップすると GPIO が壊れます。
> - センサーによっては出力に **内部プルアップ(Vs へ)** を持つもの(プッシュプル/電圧出力型)があります。その場合は出力に Vs(12/24V)が現れるため直結禁止です。必ず「NPN オープンコレクタ(シンク)出力」であることをデータシートで確認するか、フォトカプラで絶縁してください(回路例は [[RPi-Direct-Sensor]] §2.3 と同じものが使えます)。
> - 屋外・長距離配線ではフォトカプラ絶縁がノイズ・サージ対策としても有効です。
> - **⚠ フォトカプラで絶縁する場合は、共通 GND を接続しないでください。** 12/24V 系と ESP32 系の GND を切り離し、**ESP32 は別電源(USB バッテリ等)で動かします**。同じ 12/24V から DC-DC で ESP32 に給電して GND が繋がっていると、フォトカプラを入れても絶縁になりません(過電圧から GPIO を守る効果は残りますが、ノイズ・サージ対策としては無効です)。回路・定数・フォトカプラのピン配置は [[RPi-Direct-Sensor]] §2.3 と共通で、RPi 3.3V / GPIO17 / GND を ESP32 3.3V / `SENSOR_GPIO` / GND に読み替えます。**論理は直結時と同じ立ち下がり**なのでファームウェアの変更は不要です。
> - フォトカプラを入れると、§2.2.1 の**残留電圧と `VIL` の問題も解消します**。ESP32 側はフォトトランジスタが直接 Low へ引き下げる(飽和電圧 0.1〜0.2V 程度)ため、センサーの残留電圧は Low 判定に関与しなくなります。

#### 2.3.1 カプラー(コネクタ)で分離する場合

センサー側と制御箱側をカプラーで分離する場合のピン配置です。**電源(+)と信号を隣接させない**のが要点です。

```
ピン1: 茶 +12/24V
ピン2: 青 0V (GND)      ← 電源と信号の間に GND を挟む
ピン3: 黒 信号 (SENSOR_GPIO へ)
ピン4: 空き(または 2 本目の GND)
```

- **保護**: 屋外では水・砂・端子の曲がりで隣接ピンが短絡し得ます。`+V` と `信号` が隣だと 12/24V が GPIO に直接乗って破壊されますが、間に GND があれば短絡電流は GND に落ちます(電源側が落ちるだけで ESP32 は守られる)。
- **ノイズ**: 信号とその帰り(GND)を隣接させるとループ面積が減り、長い屋外配線でノイズを拾いにくくなります。
- **結線順序**: 電源 OFF で作業し、`GND(青) → 信号(黒) → +V(茶)` の順に繋ぎます。**取り外しは逆順**(+V を最初に、GND を最後に)。共通 GND が未接続のまま信号・電源を繋ぐと、信号線が帰り経路になり GPIO に過大電流が流れ得ます。
- **極性キー付き(逆挿し不可)のカプラーを使用**してください。左右反転で挿さると `+V` が信号ピンに入り、一発で GPIO が壊れます。
- 屋外常設なので **IP67 相当の防水グレード**を選びます。
- **E3Z-R61 の白線はカプラーに入れず個別に絶縁**します(空きピンに挿すと、後で誤って何かを繋いでしまう温床になります)。
- 上のピン配置の線色は OMRON のものです。**KEYENCE を繋ぐ場合、ピン1 は「赤」**になります(§2.2.1)。**両メーカーを混在させるなら、カプラー側にピン番号と役割(+V / GND / 信号)を書いたラベルを貼る**と取り違えを防げます。

### 2.4 XIAO ESP32C6 / C5 のピンと注意点

**ESP32C6:**

| 項目 | 値 | 説明 |
|---|---|---|
| センサー入力 | **D1 = GPIO1** 推奨 | `#define SENSOR_GPIO 1` |
| オンボード LED | GPIO15 (**active-low**) | `#define STATUS_LED_GPIO 15` + `#define LED_ACTIVE_LOW 1` |
| アンテナ切替 | GPIO3 / GPIO14 | ファームウェアが起動時に自動設定。`USE_EXTERNAL_ANTENNA 1` で外部 u.FL アンテナを選択(GPIO3=Low で RF スイッチ有効、GPIO14=High で外部側) |

屋外コースで RPi から距離がある場合は、外部アンテナ(u.FL 接続)への切替を推奨します。

**ESP32C5:**

| 項目 | 値 | 説明 |
|---|---|---|
| センサー入力 | **D1 = GPIO0** 推奨 | `#define SENSOR_GPIO 0`。C6 と物理的に同じ D1 ピンなので配線はそのまま挿し替え可能(GPIO 番号だけ違う) |
| オンボード LED | GPIO27 (**active-low**) | `#define STATUS_LED_GPIO 27` + `#define LED_ACTIVE_LOW 1` |
| アンテナ切替 | **無し** | GPIO 制御の RF スイッチを持たず、u.FL アンテナ固定。`USE_EXTERNAL_ANTENNA` は無効(未定義のままでよい) |
| WiFi バンド | **2.4GHz 固定**(ファーム側で強制) | C5 は 2.4/5GHz デュアルバンド機。会場 AP は 2.4GHz 帯のみのため、ファームウェアが起動時に `WiFi.setBandMode(WIFI_BAND_MODE_2G_ONLY)` を呼んで固定する(5GHz を走査しない分、接続・再接続が速い) |

C5 は u.FL コネクタにアンテナが付属していますが、GPIO による切替機構自体が無いため、外部アンテナへの切替設定は不要です(そのまま使用してください)。

## 3. ソフトウェア(ファームウェア書き込み)

### 3.1 PlatformIO 環境構築

1. [VS Code](https://code.visualstudio.com/) をインストールし、拡張機能 **PlatformIO IDE** を追加(または `pip install platformio` で CLI のみでも可)。
2. リポジトリの `firmware/` ディレクトリを PlatformIO プロジェクトとして開きます。

`platformio.ini` には 2 つの env が定義されています(汎用ESP32 DevKit向けの `esp32dev` env は廃止済み。XIAO ESP32C5/C6のみ運用)。

```ini
[seeed_xiao]
platform = https://github.com/Seeed-Studio/platform-seeedboards.git#1.0.0

[env:seeed_xiao_esp32c6]
extends = seeed_xiao
board = seeed-xiao-esp32-c6

[env:seeed_xiao_esp32c5]
extends = seeed_xiao
board = seeed-xiao-esp32-c5
```

#### 既知のセットアップ問題

環境構築時に実際に踏んだものです。いずれも `platformio.ini` の問題ではなく、ツールチェーン側の事情です。

| 症状 | 原因と対処 |
|---|---|
| `AttributeError: 'PlatformioCLI' object has no attribute 'resultcallback'` | ディストリ同梱(apt)の **PlatformIO 4.x が現在の Click と非互換**。そもそも本プロジェクトは `platform-seeedboards` が要求する **PlatformIO 6.1.16 以上**が必要です。`sudo apt remove platformio` して `pipx install platformio` か公式インストーラで入れ直してください |
| `ModuleNotFoundError: No module named 'intelhex'` | **esptool は Python の依存モジュールを同梱しておらず、PlatformIO もそれらを導入しません。** esptool のバージョンを問わず発生します。**PlatformIO が使っている Python に**入れてください(システムの `python` に入れても効きません)。例: `<PlatformIOのpenv>/Scripts/python.exe -m pip install intelhex reedsolo bitstring ecdsa pyserial cryptography pyyaml` |
| `esptool: error: unrecognized arguments: --flash-mode ...`(esptool v4系が動いている) | **Seeed指定のesptool v5.1.2が正しく用意できておらず、PlatformIO公式のv4系にフォールバックしている。** よくある原因は次の `rich_click` の項目(esptool v5自体がImportErrorで起動できずフォールバックする)。ビルドログの `PACKAGES:` 行で esptool のバージョンを確認し、5.x になっていなければこのフォールバックが起きている |
| `ModuleNotFoundError: No module named 'rich_click'`(ビルドが数分止まった末に失敗する) | **Seeed platformがビルド時にpipで`rich_click<2`を自動インストールしようとするが、Debian/Ubuntu系のPEP668保護(`externally-managed-environment`)がある環境では失敗し、警告を出すだけで処理が続行してしまう。** esptool v5.1.2自体がrich_clickに依存しているため、後段の書き込み処理でこのエラーになる。**PlatformIOが使っているPythonに**`--break-system-packages`を付けて手動インストールしてください: `python3 -m pip install --user --break-system-packages "rich_click<2"` |

WSL から書き込もうとして `--upload-port COM5` を指定しても動きません。**WSL2 は Windows の COM ポートを直接扱えない**ためです(`usbipd-win` で USB ごと渡せば `/dev/ttyACM0` として見えます)。素直に Windows 側の PlatformIO から書き込むのが簡単です。

> **なぜ platform-seeedboards?** XIAO 系(C5/C6)は Seeed 公式の [platform-seeedboards](https://github.com/Seeed-Studio/platform-seeedboards) に統一しています。ESP32-C5 のボード定義はコミュニティフォーク [pioarduino](https://github.com/pioarduino/platform-espressif32)(以前 C6 で使っていたもの)にはまだ無く、Seeed の当該リポジトリにしか存在しないためです。C5/C6 を同じ platform に載せることで、XIAO 系 2 台が同じ Arduino core バージョンで揃います。`1.0.0` タグ(Arduino core 3.3.7)にピン留めしています。

### 3.2 config.h の作成

`firmware/src/config.h.example` を `firmware/src/config.h` にコピーして編集します(`config.h` は gitignore 済み。台毎に固有の値を持ちます)。

| 設定項目 | 既定値(example) | 説明 |
|---|---|---|
| `SENSOR_ID` | `"start"` | このデバイスの役割。`"start"` または `"goal"`。**2 台で必ず別の値にする** |
| `WIFI_SSID` | `"timemon-lan"` | 会場 WiFi(RPi のホットスポット / LAN)の SSID |
| `WIFI_PASS` | `"changeme"` | WiFi パスワード |
| `RPI_HOST` | `"192.168.50.1"` | RPi の IP。UDP 送信先・SNTP サーバ・設定取得先を兼ねる |
| `RPI_UDP_PORT` | `9999` | トリガー / ハートビートの UDP ポート |
| `RPI_HTTP_PORT` | `8080` | `GET /api/internal/sensor-config`(ロックアウト取得)用 HTTP ポート |
| `SENSOR_GPIO` | `27` | 光電センサー出力を接続する GPIO(10kΩ プルアップ→3.3V)。立ち下がり=遮断 |
| `STATUS_LED_GPIO` | `2` | 状態表示 LED の GPIO |
| `DEFAULT_LOCKOUT_MS` | `10000` | サーバから設定取得できなかった場合のデバウンスロックアウト(ms単位の内部フォールバック値。サーバ側の設定・ワイヤプロトコルは秒単位で、既定10秒に相当) |
| `LED_ACTIVE_LOW` | (未定義=0) | LED が Low 点灯なら `1`(XIAO C6 / C5 のオンボード LED はいずれも `1`) |
| `USE_EXTERNAL_ANTENNA` | (未定義=0) | XIAO C6 で外部 u.FL アンテナを使うなら `1`。**C5 では無効**(アンテナ切替機構が無いため未定義のままでよい) |

XIAO ESP32C6 用の設定例:

```c
#define SENSOR_ID "goal"
#define WIFI_SSID "timemon-lan"
#define WIFI_PASS "********"
#define RPI_HOST "192.168.50.1"
#define RPI_UDP_PORT 9999
#define RPI_HTTP_PORT 8080
#define SENSOR_GPIO 1          // D1 (GPIO1)
#define STATUS_LED_GPIO 15     // オンボードLED
#define LED_ACTIVE_LOW 1       // Low点灯
#define USE_EXTERNAL_ANTENNA 0 // 1=外部u.FLアンテナ
#define DEFAULT_LOCKOUT_MS 10000 // 10秒
```

XIAO ESP32C5 用の設定例:

```c
#define SENSOR_ID "start"
#define WIFI_SSID "timemon-lan"
#define WIFI_PASS "********"
#define RPI_HOST "192.168.50.1"
#define RPI_UDP_PORT 9999
#define RPI_HTTP_PORT 8080
#define SENSOR_GPIO 0          // D1 (GPIO0) -- C6 と同じ物理ピン
#define STATUS_LED_GPIO 27     // オンボードLED
#define LED_ACTIVE_LOW 1       // Low点灯
#define DEFAULT_LOCKOUT_MS 10000 // 10秒
// USE_EXTERNAL_ANTENNA は定義しない(C5 はアンテナ切替機構が無い)
```

### 3.3 ビルドと書き込み

USB でボードを接続し、`firmware/` ディレクトリで:

```sh
# XIAO ESP32C5(既定)
pio run -e seeed_xiao_esp32c5 -t upload

# XIAO ESP32C6
pio run -e seeed_xiao_esp32c6 -t upload
```

シリアルポートが複数ある場合は `--upload-port COM5` 等で指定します。

### 3.4 シリアルモニタ

```sh
pio device monitor -b 115200
```

正常起動時のログ例:

```
[wifi] connected, ip=192.168.50.23 boot_id=1234567890
[sync] clock synced
[config] lockout=10.000 sec
[trigger] seq=1 ts=1720000000000000
```

## 4. 運用

### 4.1 起動シーケンスと LED ステータス

起動フロー: **WiFi 接続 → SNTP 同期(chrony@RPi)→ ロックアウト設定取得 → 就緒**。時刻同期が完了するまでトリガー送信は禁止されます。

| LED | 状態 |
|---|---|
| 速い点滅(約 4Hz) | WiFi 接続中 / WiFi 切断からの再接続中 |
| 点滅(約 2.5Hz) | SNTP 時刻同期の待機中 |
| **点灯(常時)** | **就緒**(時刻同期済み・トリガー送信可) |
| 消灯 | SNTP 同期失敗(次の再同期まで打刻不能 → §4.3 参照) |

バッテリー交換などで ESP32 が再起動しても、操作なしで自動復帰します(WiFi 再接続 → SNTP 再同期 → LED 点灯)。

### 4.2 start / goal 2 台の設置

1. 2 台それぞれに `SENSOR_ID "start"` / `"goal"` のファームウェアを書き込む。
2. スタートライン・ゴールラインに光電センサーを設置し、車両のボディ(ノーズ)が確実にビームを横切る高さに調整。
3. 両方の LED が点灯(就緒)していることを確認。
4. 管理画面のセンサー状態表示(`sensor_status`: 最終受信時刻・ロス率)でハートビートが 5 秒毎に届いていることを確認。

デバウンスロックアウト(既定10秒)は起動時に `GET /api/internal/sensor-config` でサーバから取得されます(サーバ側は秒単位で管理・送信し、ファームウェア内部ではms単位に変換して保持)。管理画面で変更した場合は、センサーが5秒毎に送るハートビートへの応答(UDP、`{"type":"config","lockout_sec":N}`)に相乗りして自動的に反映されます(最大5秒程度のタイムラグ、デバイスの再起動は不要)。

### 4.3 トラブルシュート

| 症状 | 確認・対処 |
|---|---|
| LED が速い点滅のまま(WiFi 不達) | SSID / パスワードのタイプミス、RPi ホットスポットの起動、電波強度(XIAO C6 は外部アンテナ切替を検討。XIAO C5 はファームで 2.4GHz 固定済みなのでバンドの心配は不要、アンテナ接続のみ確認)。2.4GHz 帯であること |
| LED が消灯(SNTP 失敗) | RPi で chrony が動作しているか(`chronyc tracking`)、chrony の `allow` にセンサーのサブネットが含まれるか、`RPI_HOST` が正しいか。**同期失敗のまま放置すると打刻されない**(再同期は 1 時間毎)ので、シリアルモニタで `[sync] clock synced` を確認して再起動するのが早い |
| トリガー不発 | ①LED が点灯(就緒)か ②配線: プルアップが 3.3V か、共通 GND があるか ③センサーがダークオン設定か(遮ると出力が Low になるかテスターで確認。**3.3V プルアップを接続した状態で 0.8V 未満**であること。ESP32 の Low 判定閾値は 0.25×3.3V=0.825V なので、1V 前後だと Low と認識されない) ④`SENSOR_GPIO` の番号が実配線と一致するか ⑤サーバ側: `timemon` が UDP :9999 で待受けているか、`tools/sensor-sim.py trigger start` で疎通確認 |
| 多重検知(1 台で複数トリガー) | ロックアウト(既定10秒)内のエッジは破棄されるのが正常。それでも多重になる場合はロックアウトを延長、またはセンサー光軸の調整(ミラーや車体の隙間で複数回遮断されていないか) |
| 設定取得失敗ログ `[config] fetch failed` | `RPI_HTTP_PORT` がサーバの待受ポートと一致するか。失敗時は `DEFAULT_LOCKOUT_MS` で動作を継続するので致命的ではない |
| ホットスポット切断後、LED が速い点滅のまま復帰しない(シリアルに `wifi:sta is connecting, return error` が連続出力される) | 起動時にAPが無い、または稼働中に切断された場合の再接続処理(issue #35)。5秒毎に`WiFi.disconnect()`→`WiFi.begin()`で再試行し、5分以上復帰しなければ自動的に`ESP.restart()`する(以前は手動での再起動が必要だった)。会場ホットスポットを先に起動しておけば発生しない |

## 5. プロトコル仕様(要点)

UDP :9999、1 パケット 1 JSON オブジェクト(実装の正: `internal/timing/timing.go` / `firmware/src/main.cpp`)。

```jsonc
// トリガー (3連送50ms間隔、同一内容)
{"type":"trigger","sensor_id":"start","boot_id":123456789,"seq":1,"timestamp_us":1720000000000000}
// ハートビート (5秒毎)
{"type":"hb","sensor_id":"goal","boot_id":123456789,"seq":42,"ntp_offset_ms":0.4}
```

| フィールド | 説明 |
|---|---|
| `sensor_id` | `"start"` \| `"goal"` |
| `boot_id` | 起動毎の乱数(uint32 範囲)。再起動検知と重複排除キーの一部 |
| `seq` | 増分カウンタ。トリガーと hb は独立カウンタでよい |
| `timestamp_us` | 遮断エッジの打刻(μs、chrony 時刻系=サーバのウォールクロック) |
| `ntp_offset_ms` | ハートビートのみ。時刻同期オフセットの目安(参考情報、0 可) |

- 重複排除キーはトリガーの `(sensor_id, boot_id, seq)`。3 連送のうち 2 通目以降はサーバが黙って捨てます(1 パケット欠損しても計測が失われない冗長化)。
- 不正 JSON・未知 `type` はサーバ側で黙って破棄されます。
- 開発時はデバイスなしで `tools/sensor-sim.py` により同一プロトコルの打刻を模擬できます。

```sh
python tools/sensor-sim.py trigger start   # start打刻を3連送
python tools/sensor-sim.py run 83.456      # start→83.456秒後→goal
python tools/sensor-sim.py hb              # ハートビート送出ループ
```
