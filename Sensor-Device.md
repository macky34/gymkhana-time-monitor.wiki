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

- start / goal 各 1 台、計 2 台の ESP32 を使用します。ファームウェア・`config.h` とも完全に共通で、役割は基板上の物理スイッチ(D7、§2.5)で切り替えます。
- ESP32 は起動時と 1 時間毎に RPi 上の chrony へ SNTP 同期し、遮断エッジを **割り込み(ISR)内で μs 打刻** してから UDP JSON で送信します。無線の遅延や再送は打刻時刻に影響しません(詳細は [[Timing-Accuracy]])。

> RPi の内蔵アンテナでは電波が届かない会場向けに、2台のセンサーが ESP-NOW で直接通信し、電波状況の良い方だけが WiFi でサーバとやり取りする「中継モード」も選べます。両構成の比較図・詳細は [6. ESP-NOW 中継モード](#6-esp-now-中継モード)を参照してください。

## 2. ハードウェア

### 2.1 対応ボード

| ボード | PlatformIO env | 備考 |
|---|---|---|
| Seeed Studio XIAO ESP32C6(メイン) | `seeed_xiao_esp32c6` | 小型。外部アンテナ(u.FL)切替可。`config.h.example` のデフォルト値はこのボード向け。配布バイナリ(§3.7)もこのボードのみ |
| Seeed Studio XIAO ESP32C5 | `seeed_xiao_esp32c5` | 小型。240MHz/8MB flash。u.FL アンテナ付属(切替なし)。2.4/5GHz デュアルバンドだがファームで 2.4GHz 固定。設定は維持しCIでコンパイル確認も行うが、配布バイナリには含まない |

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

**採用構成(共通GND版・非絶縁、フォトカプラ経由)**: 本システムのセンサー筐体(センサーと ESP32 を同一筐体に収め、ESP32 も同じ 12〜18V 系統から DC-DC で給電する構成、主な想定電源は12〜15V)では、センサー信号をフォトカプラ(PC817 / LTV817)経由で ESP32 へ入力しています。目的は絶縁ではなく**レベルシフト + GPIO 過電圧保護**です。電源部を含めた回路図は §2.3.3 を参照してください。

| 接続 | 内容 |
|---|---|
| センサー電源 | 12/18V 電源からセンサーの茶(+)・青(0V)へ(逆接保護 MOSFET Q1・TVS で保護済みのラインから分岐) |
| 共通 GND | 12/18V 電源の GND・ESP32 の GND・センサーの 0V をすべて共通接続 |
| 信号線 | センサー黒(NPN 出力)→ フォトカプラ(PC817)の LED 側 → フォトトランジスタ側 → ESP32 の `SENSOR_GPIO` |
| R1(電流制限) | 12/18V(+) と PC817 アノード間に 2.2kΩ 1/2W(18V 時 約7.2mA、12V 時 約4.5mA、CTR 最低ランクでも十分な電流を確保) |
| R2(出力プルアップ) | PC817 コレクタと ESP32 3.3V(オンボード LDO 出力)間に 4.7kΩ |
| 線色の注意 | 上図は OMRON の色。**KEYENCE は電源 + が「赤」**(青・黒は同じ)→ §2.2.1 |

- **論理は直結時と同じ立ち下がり**なのでファームウェアの変更は不要です(フォトトランジスタが ON で GPIO が Low)。
- フォトカプラを入れると、§2.2.1 の**残留電圧と `VIL` の問題も解消します**。ESP32 側はフォトトランジスタが直接 Low へ引き下げる(飽和電圧 0.1〜0.2V 程度)ため、センサーの残留電圧は Low 判定に関与しなくなります。
- **伝搬遅延に注意**: フォトカプラの立ち下がり(打刻エッジ)は、数kΩ級プルアップ負荷で数µs〜十数µs程度かかり、電源電圧・CTR ランク・温度で変動します。start/goal 間で完全には相殺されないため、詳細は [[Timing-Accuracy]] を参照してください。

> **⚠ 代替構成1: 直結(保護なし、非推奨)**
> 配線を簡略化したい場合の直結構成です。GPIO の過電圧保護が無いため、通常は上記のフォトカプラ経由を推奨します。
> ```
>   12/18V電源(+)            ──────────── センサー 茶(Vs+)
>
>   12/18V電源(GND)          ──────┬───── センサー 青(0V)
>                                  │
>                                  └───── ESP32 GND  ★共通GND必須
>
>   センサー 黒(出力/NPN-OC) ──────┬───── ESP32 SENSOR_GPIO
>                                  │
>                               [10kΩ]  プルアップ
>                                  │
>                                  └───── ESP32 3.3V
> ```
> - **プルアップは必ず ESP32 の 3.3V へ**。12/18V や 5V へプルアップすると GPIO が壊れます。ケーブルが長い場合は 4.7kΩ 程度まで下げるとノイズに強くなります。
> - センサーによっては出力に **内部プルアップ(Vs へ)** を持つもの(プッシュプル/電圧出力型)があります。その場合は出力に Vs(12/18V)が現れるため直結禁止です。必ず「NPN オープンコレクタ(シンク)出力」であることをデータシートで確認するか、フォトカプラ経由にしてください。
> - §2.2.1 で触れた残留電圧と `VIL` の問題(E3Z-R61 の規格値 1V が ESP32 の Low 判定閾値 0.825V に近接)は、直結構成では解消されないため設置時の実測確認が必須です。

> **⚠ 代替構成2: 絶縁版(屋外長距離配線等)**
> 屋外・長距離配線で**ノイズ・サージ対策としての絶縁**が必要な場合は、回路例は [[RPi-Direct-Sensor]] §2.3 と同じものが使え、**⚠ 共通 GND を接続しないでください。** 12/18V 系と ESP32 系の GND を切り離し、**ESP32 は別電源(USB バッテリ等)で動かします**。同じ 12/18V から DC-DC で ESP32 に給電して GND が繋がっていると、フォトカプラを入れても絶縁になりません(過電圧から GPIO を守る効果は残りますが、ノイズ・サージ対策としては無効です)。回路・定数・フォトカプラのピン配置は [[RPi-Direct-Sensor]] §2.3 と共通で、RPi 3.3V / GPIO17 / GND を ESP32 3.3V / `SENSOR_GPIO` / GND に読み替えます。

#### 2.3.1 カプラー(コネクタ)で分離する場合

センサー側と制御箱側をカプラーで分離する場合のピン配置です。**電源(+)と信号を隣接させない**のが要点です。

```
ピン1: 茶 +12/18V
ピン2: 青 0V (GND)      ← 電源と信号の間に GND を挟む
ピン3: 黒 信号 (SENSOR_GPIO へ)
ピン4: 空き(または 2 本目の GND)
```

- **保護**: 屋外では水・砂・端子の曲がりで隣接ピンが短絡し得ます。`+V` と `信号` が隣だと 12/18V が GPIO に直接乗って破壊されますが、間に GND があれば短絡電流は GND に落ちます(電源側が落ちるだけで ESP32 は守られる)。
- **ノイズ**: 信号とその帰り(GND)を隣接させるとループ面積が減り、長い屋外配線でノイズを拾いにくくなります。
- **結線順序**: 電源 OFF で作業し、`GND(青) → 信号(黒) → +V(茶)` の順に繋ぎます。**取り外しは逆順**(+V を最初に、GND を最後に)。共通 GND が未接続のまま信号・電源を繋ぐと、信号線が帰り経路になり GPIO に過大電流が流れ得ます。
- **極性キー付き(逆挿し不可)のカプラーを使用**してください。左右反転で挿さると `+V` が信号ピンに入り、一発で GPIO が壊れます。
- 屋外常設なので **IP67 相当の防水グレード**を選びます。
- **E3Z-R61 の白線はカプラーに入れず個別に絶縁**します(空きピンに挿すと、後で誤って何かを繋いでしまう温床になります)。
- 上のピン配置の線色は OMRON のものです。**KEYENCE を繋ぐ場合、ピン1 は「赤」**になります(§2.2.1)。**両メーカーを混在させるなら、カプラー側にピン番号と役割(+V / GND / 信号)を書いたラベルを貼る**と取り違えを防げます。

### 2.3.2 パイロットランプ(外部LED)の配線

筐体を組むとオンボード LED が外から見えなくなるため、外部 LED を 2 個(LED1 = 電源ランプ、接続・同期状態を表示、LED2 = パイロットランプとして打刻フラッシュ・ESP-NOW リンク状態などを表示)追加しています。どちらも同じローサイド スイッチング回路を使い、LED1 は緑、LED2 は橙で色分けします。

![LEDインジケータ駆動回路](images/led-indicator-circuit.svg)

センサー信号(フォトカプラ経由、共通GND版・非絶縁)・ESP32・電源部(12〜18V → 5V)も含めた回路は次のとおりです。

![センサー信号 + 電源部回路](images/power-circuit.svg)

- 部品: CRD(定電流ダイオード)+ LED + Nチャンネル MOSFET 2SK1398(NEC、TO-92S、50V/100mA、廃番在庫品。追加・補修時は2N7000 / BSS138 / RE1C002UN等の現行ロジックレベル品で代替可能)+ ゲート直列抵抗 1kΩ + ゲートプルダウン抵抗 10kΩ(LED1・LED2それぞれに1組ずつ)。LED は同シリーズ(OptoSupply 5mm低消費)で LED1(電源ランプ)が緑 OSG58A5A33A-1MA(Vf 2.8V typ、IF=1mAで2180mcd)、LED2(パイロットランプ)が橙 OSO5PA5A33A-1MA(Vf 1.8V typ、IF=1mAで1120mcd)。**CRDはLED1がE-102(1mA)、LED2はE-202(2mA)と異なる値を使用**(LED2は屋外直射日光下での視認性向上のため2mA化)。CRD により電源電圧の変動に関わらず常時一定電流で LED を駆動し、GPIO が 12〜18V 系統に直接触れないよう MOSFET で緩衝します。
- GPIO は HIGH で点灯。MOSFET はゲート電流がほぼゼロなのでバイポーラトランジスタのようなベース電流計算は不要です。ゲート直列抵抗は当初220Ωでしたが、1mA駆動の表示用途では発振防止の効果が1kΩ程度でも実質変わらない一方、ゲート配線が誤って12〜18Vラインに接触した場合にGPIOへ流れ込む電流を大幅に低減できるため1kΩに変更しました。Gate-GND間の10kΩプルダウンは、GPIO が能動的に駆動していない間(起動直後など)にゲートがフローティングになり静電気・誘導ノイズで LED が誤点灯するのを防ぎます。緑 LED は Vf が橙より約1V高いですが、CRD のヘッドルームは12V入力でも9V超あるため動作に問題ありません。

#### 2.3.3 電源部(12〜18V → 5V)

入力電圧は**12〜18V**(主な想定電源は12〜15V、上限18Vはマージン)。24V系のバッテリー・電源には対応しません。

- **入力保護**: 入力直列にヒューズF1(ポリスイッチ、自己復帰型、保持0.5A/トリップ1A)を挿入。続けてTVS1(大電力ツェナーダイオード AW01-30、降伏電圧28〜32V、1W)を+ラインとGND間に接続し、会場設備・バッテリー・発電機からの誘導サージをクランプする。入力上限18Vに対し降伏電圧まで8V以上のマージンがあり通常運転で導通しない。リード品TVSダイオードの入手性が悪くツェナーで代用しており、TVS本来のサージ耐性(瞬間数百W級)には及ばない(連続1W定格)が、無保護よりは有効。
- **逆接保護**: PchパワーMOSFET Q1(MTB060P06I3、60V/-14A(Tc=25℃)、Rds(on)=typ66mΩ/max86mΩ)によるハイサイド方式。**Drain=VIN+側(F1直後)、Source=負荷側(DC-DC入力側)**。PchMOSFETのボディダイオードはアノード=Drain・カソード=Sourceのため、この向きでないと逆接続時に保護が機能しない(正常接続時は問題なく動作するため、通常のベンチテストでは発見できない誤配線パターンなので特に注意)。Gate-GND間はRg(10kΩ)でプルダウンし、正常時にVgsを負にしてオンさせる。入力上限18Vではプルダウンのみでもゲート耐圧(Vgs(max)=±20V)を超えないがマージンが薄いため、Gate-Source間にツェナーD2(BZX55C9V1、9.1V)を追加してVgsを-9.1Vにクランプする。**D2のカソードはSource(負荷)側、アノードはGate側**(逆にするとVgsが-0.7V程度で頭打ちになりMOSFETが十分にオンしない)。
- **DC-DCコンバータ**: M78AR05-1(5V/1A、入力6.5〜32V対応、入力サージ絶対最大34V)。入力直近にC1(10µF/50V 積層セラミック)、出力直近にC3(100µF/16V 105℃電解)を配置。
- **XIAOへの給電**: XIAOの **3V3ピンは出力専用**(オンボードLDOの出力)であり、直接給電はできない(実機で起動不可を確認済み)。給電はXIAOの **5V/VBUSピン** へ行い、オンボードLDOが3.3Vを生成する。DC-DC出力とXIAOの5V/VBUSピンの間には逆流防止ダイオードD3(ショットキー 30V/1.5A 11EQS03L)を挿入する。実質必要なスペックは耐圧10〜15V以上・電流1A以上程度で、条件を満たせば型番は入手性に応じて選んでよい(アノード=DC-DC側、カソード=XIAO側)。これはUSB接続時にXIAOの5V/VBUSネット(USBコネクタのVBUSと同一)からDC-DC出力側へ電流が逆流するのを防ぐためで、Seeed公式Wiki([Pin Multiplexing With Seeed Studio XIAO ESP32C6](https://wiki.seeedstudio.com/xiao_pin_multiplexing_esp32c6/))が明記している推奨構成。D3の下流・XIAOの5Vピン直近にはC5(22µF/16V 105℃電解)を追加し、WiFi送信バースト電流の過渡応答をD3・配線インピーダンスだけに頼らないようにしている。
- C2(1µF/50V 積層セラミック)はXIAOの3V3(OUT)パッド直近の任意バイパスで、必須ではない。
- **XIAOオンボードLDOの発熱**: D3通過後の5Vピン電圧は約4.4〜4.6V。WiFi送信時0.4〜0.5AでLDO損失は瞬時0.6W程度とバースト動作なので通常は問題ないが、ケース(タカチTWN5-3-7W、使用温度上限+60℃)の内部が直射日光下で上限に近づく可能性があるため、日除け・通気を配慮すること。

### 2.4 XIAO ESP32C6 / C5 のピンと注意点

**ESP32C6:**

| 項目 | 値 | 説明 |
|---|---|---|
| センサー入力 | **D2 = GPIO2** 推奨 | `#define SENSOR_GPIO 2` |
| 外部 LED1(電源ランプ) | **D3 = GPIO21**(**active-high**) | `#define STATUS_LED_GPIO 21` + `#define LED_ACTIVE_LOW 0`。MOSFET 経由で GPIO HIGH 点灯(回路は §2.3.2)。オンボード LED(GPIO15)はヘッダーに出ていない専用ピンのため外部回路を接続できず、未使用のまま(ファームからも参照しない) |
| 外部 LED2(パイロットランプ) | **D6 = GPIO16** | `#define PILOT_LED_GPIO 16`。MOSFET 経由で GPIO HIGH 点灯 |
| start/goal 切替スイッチ | **D7 = GPIO17** | `#define MODE_SWITCH_GPIO 17`。§2.5 参照 |
| ESP-NOW 切替スイッチ | **D8 = GPIO19** | `#define LINK_SWITCH_GPIO 19`。§6 参照 |
| アンテナ切替 | GPIO3 / GPIO14 | ファームウェアが起動時に自動設定。`USE_EXTERNAL_ANTENNA 1` で外部 u.FL アンテナを選択(GPIO3=Low で RF スイッチ有効、GPIO14=High で外部側) |

屋外コースで RPi から距離がある場合は、外部アンテナ(u.FL 接続)への切替を推奨します。

**ESP32C5:**

| 項目 | 値 | 説明 |
|---|---|---|
| センサー入力 | **D2 = GPIO25** 推奨 | `#define SENSOR_GPIO 25`。C6 と物理的に同じ D2 ピンなので配線はそのまま挿し替え可能(GPIO 番号だけ違う)。C5 では D2 がストラッピングピン(SDIO エッジ選択)だが本設計は SDIO 未使用のため無関係 |
| 外部 LED1(電源ランプ) | **D3 = GPIO7**(**active-high**) | `#define STATUS_LED_GPIO 7` + `#define LED_ACTIVE_LOW 0`。MOSFET 経由で GPIO HIGH 点灯(回路は §2.3.2)。オンボード LED(GPIO27)はヘッダーに出ていない専用ピンのため外部回路を接続できず、未使用のまま(ファームからも参照しない)。C5 では D3 もストラッピングピン(JTAG ソース選択)だが本設計は外部 JTAG 未使用のため無関係 |
| 外部 LED2(パイロットランプ) | **D6 = GPIO11** | `#define PILOT_LED_GPIO 11`。MOSFET 経由で GPIO HIGH 点灯 |
| start/goal 切替スイッチ | **D7 = GPIO12** | `#define MODE_SWITCH_GPIO 12`。§2.5 参照 |
| ESP-NOW 切替スイッチ | **D8 = GPIO8** | `#define LINK_SWITCH_GPIO 8`。§6 参照 |
| アンテナ切替 | **無し** | GPIO 制御の RF スイッチを持たず、u.FL アンテナ固定。`USE_EXTERNAL_ANTENNA` は無効(未定義のままでよい) |
| WiFi バンド | **2.4GHz 固定**(ファーム側で強制) | C5 は 2.4/5GHz デュアルバンド機。会場 AP は 2.4GHz 帯のみのため、ファームウェアが起動時に `WiFi.setBandMode(WIFI_BAND_MODE_2G_ONLY)` を呼んで固定する(5GHz を走査しない分、接続・再接続が速い) |

C5 は u.FL コネクタにアンテナが付属していますが、GPIO による切替機構自体が無いため、外部アンテナへの切替設定は不要です(そのまま使用してください)。**C6用の外部ロッドアンテナをC5に接続しないでください**(インピーダンス不整合で送受信品質が劣化し、特に`ESPNOW_LR_MODE`(§3.2)使用時に接続が不安定になりやすくなります)。

### 2.5 start/goal 切替スイッチ

ファームウェアは start/goal 用に分ける必要がなく、同一バイナリを両方のセンサーに書き込みます。役割は `MODE_SWITCH_GPIO`(D7)に繋いだトグルスイッチで実行時に決まります。

- 配線: `MODE_SWITCH_GPIO` と GND の間にスイッチ(`INPUT_PULLUP`)。**GND に短絡 = start、開放(OPEN) = goal**(未配線時の安全側デフォルト)。物理部品は2Pトグルスイッチ MS-500K-B(ON-OFF、パネル取付用)を使用。`LINK_SWITCH_GPIO`(D8、§6.1)も同一部品・同一配線方式。
- 起動時にスイッチの状態を読み、パイロットランプ(LED2)で役割を表示してから通常動作に入ります: **start = 長い点滅 1 回、goal = 短い点滅 2 回**。
- 走行中にスイッチを切り替えた場合、チャタリング対策として**読み取り値が 1 秒間連続で一致してから**役割変更を確定します。確定後、**直近のロックアウト窓内に打刻を受理していなければ即座に再起動**、受理していれば窓が経過するまで再起動を保留します(走行中に役割が切り替わって打刻を取りこぼすことを防ぐため)。

## 3. ソフトウェア(ファームウェア書き込み)

### 3.1 PlatformIO 環境構築

Linux機(RPi 等)であれば CLI と `config.h` 編集だけで完結します(§3.2〜3.4)。GUI で作業したい場合は [VS Code](https://code.visualstudio.com/) をインストールし、拡張機能 **PlatformIO IDE** を追加してリポジトリの `firmware/` ディレクトリをプロジェクトとして開いてください。

```sh
pipx install platformio        # 初回のみ。apt 版 PlatformIO は非互換のため使わない(下記「既知のセットアップ問題」参照)
git clone <このリポジトリ> && cd gymkhana-time-monitor/firmware
```

`platformio.ini` には XIAO ESP32C5/C6 の 2 つの env が定義されています。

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

いずれも `platformio.ini` の問題ではなく、ツールチェーン側の事情です。

| 症状 | 原因と対処 |
|---|---|
| `AttributeError: 'PlatformioCLI' object has no attribute 'resultcallback'` | ディストリ同梱(apt)の **PlatformIO 4.x が現在の Click と非互換**。そもそも本プロジェクトは `platform-seeedboards` が要求する **PlatformIO 6.1.16 以上**が必要です。`sudo apt remove platformio` して `pipx install platformio` か公式インストーラで入れ直してください |
| `ModuleNotFoundError: No module named 'intelhex'` | **esptool は Python の依存モジュールを同梱しておらず、PlatformIO もそれらを導入しません。** esptool のバージョンを問わず発生します。**PlatformIO が使っている Python に**入れてください(システムの `python` に入れても効きません)。例: `<PlatformIOのpenv>/Scripts/python.exe -m pip install intelhex reedsolo bitstring ecdsa pyserial cryptography pyyaml` |
| `esptool: error: unrecognized arguments: --flash-mode ...`(esptool v4系が動いている) | **Seeed指定のesptool v5.1.2が正しく用意できておらず、PlatformIO公式のv4系にフォールバックしている。** よくある原因は次の `rich_click` の項目(esptool v5自体がImportErrorで起動できずフォールバックする)。ビルドログの `PACKAGES:` 行で esptool のバージョンを確認し、5.x になっていなければこのフォールバックが起きている |
| `ModuleNotFoundError: No module named 'rich_click'`(ビルドが数分止まった末に失敗する) | **Seeed platformがビルド時にpipで`rich_click<2`を自動インストールしようとするが、Debian/Ubuntu系のPEP668保護(`externally-managed-environment`)がある環境では失敗し、警告を出すだけで処理が続行してしまう。** esptool v5.1.2自体がrich_clickに依存しているため、後段の書き込み処理でこのエラーになる。**PlatformIOが使っているPythonに**`--break-system-packages`を付けて手動インストールしてください: `python3 -m pip install --user --break-system-packages "rich_click<2"` |

WSL から書き込もうとして `--upload-port COM5` を指定しても動きません。**WSL2 は Windows の COM ポートを直接扱えない**ためです(`usbipd-win` で USB ごと渡せば `/dev/ttyACM0` として見えます)。素直に Windows 側の PlatformIO から書き込むのが簡単です。

> **なぜ platform-seeedboards?** XIAO 系(C5/C6)は Seeed 公式の [platform-seeedboards](https://github.com/Seeed-Studio/platform-seeedboards) に統一しています。ESP32-C5 のボード定義はコミュニティフォーク [pioarduino](https://github.com/pioarduino/platform-espressif32)にはまだ無く、Seeed の当該リポジトリにしか存在しないためです。C5/C6 を同じ platform に載せることで、XIAO 系 2 台が同じ Arduino core バージョンで揃います。`1.0.0` タグ(Arduino core 3.3.7)にピン留めしています。

### 3.2 config.h の作成

`firmware/src/config.h.example` を `firmware/src/config.h` にコピーして編集します(`config.h` は gitignore 済み)。start/goal の役割はビルド時設定ではなく物理スイッチ(§2.5)で決まるため、**start/goal 2 台で `config.h` の内容を変える必要はありません**(ボードの型番だけ違います)。

| 設定項目 | 既定値(example) | 説明 |
|---|---|---|
| `WIFI_SSID` | `"timemon-lan"` | 会場 WiFi(RPi のホットスポット / LAN)の SSID。**両方とも未定義**にすると配布ビルド向けのプロビジョニングモードになる(下記参照) |
| `WIFI_PASS` | `"changeme"` | WiFi パスワード。同上 |
| `RPI_HOST` | `"192.168.50.1"` | RPi の IP。UDP 送信先・SNTP サーバ・設定取得先を兼ねる |
| `RPI_UDP_PORT` | `9999` | トリガー / ハートビートの UDP ポート |
| `RPI_HTTP_PORT` | `8080` | `GET /api/internal/sensor-config`(ロックアウト取得)用 HTTP ポート |
| `SENSOR_GPIO` | `25`(C5)/`2`(C6) | 光電センサー出力を接続する GPIO(10kΩ プルアップ→3.3V)。**両ボードとも D2**(GPIO 番号のみ違う)。立ち下がり=遮断 |
| `STATUS_LED_GPIO` | `7`(C5)/`21`(C6) | 外部 LED1(電源ランプ)の GPIO。**両ボードとも D3**(GPIO 番号のみ違う)。MOSFET 経由で筐体外に駆動(§2.3.2) |
| `PILOT_LED_GPIO` | `11`(C5)/`16`(C6) | 外部 LED2(パイロットランプ)の GPIO。**両ボードとも D6**。MOSFET 経由で GPIO HIGH 点灯 |
| `MODE_SWITCH_GPIO` | `12`(C5)/`17`(C6) | start/goal 切替スイッチの GPIO。**両ボードとも D7**(§2.5) |
| `LINK_SWITCH_GPIO` | `8`(C5)/`19`(C6) | ESP-NOW 切替スイッチの GPIO。**両ボードとも D8**(§6.1) |
| `DEFAULT_LOCKOUT_MS` | `10000` | サーバから設定取得できなかった場合のデバウンスロックアウト(ms単位の内部フォールバック値。サーバ側の設定・ワイヤプロトコルは秒単位で、既定10秒に相当) |
| `LED_ACTIVE_LOW` | (未定義=0) | LED1 が Low 点灯なら `1`。外部 LED1・LED2 とも MOSFET 経由で GPIO HIGH 点灯のため既定 `0`(未定義のまま) |
| `USE_EXTERNAL_ANTENNA` | (未定義=0) | XIAO C6 で外部 u.FL アンテナを使うなら `1`。**C5 では無効**(アンテナ切替機構が無いため未定義のままでよい) |
| `ESPNOW_LMK` | (未定義) | 定義するとホスト-クライアント間のユニキャストESP-NOW通信(Relay/Config/TimeReq/TimeResp)を暗号化する(16バイト固定長の文字列、PMK・LMK双方に使用)。ブロードキャスト(Discover/Announce)は仕様上暗号化不可のため対象外 |
| `DEBUG_FORCE_ROLE_START` / `_GOAL` | (未定義) | 定義すると物理スイッチを無視して start/goal を強制(排他、両方定義はビルドエラー)。ベンチテスト用 |
| `DEBUG_FORCE_LINK_ESPNOW` / `_WIFI` | (未定義) | 定義すると物理スイッチを無視して ESP-NOW クライアント/WiFi 直結を強制(排他) |
| `DEBUG_VERBOSE` | (未定義=OFF) | 定義すると LED1/LED2 状態遷移・NTP 同期状況・NTPオフセット実測値をシリアルに周期出力(1秒毎、状態変化時は即時)。ESP-NOW クライアント時は RSSI・ロール衝突状態も出力 |

XIAO ESP32C6 用の設定例:

```c
#define WIFI_SSID "timemon-lan"
#define WIFI_PASS "********"
#define RPI_HOST "192.168.50.1"
#define RPI_UDP_PORT 9999
#define RPI_HTTP_PORT 8080
#define SENSOR_GPIO 2          // D2 (GPIO2)
#define STATUS_LED_GPIO 21     // D3、外部LED1(電源ランプ)
#define PILOT_LED_GPIO 16      // D6、外部LED2(パイロットランプ)
#define MODE_SWITCH_GPIO 17    // D7、start/goal切替スイッチ
#define LINK_SWITCH_GPIO 19    // D8、ESP-NOW切替スイッチ
#define USE_EXTERNAL_ANTENNA 0 // 1=外部u.FLアンテナ
#define DEFAULT_LOCKOUT_MS 10000 // 10秒
```

XIAO ESP32C5 用の設定例:

```c
#define WIFI_SSID "timemon-lan"
#define WIFI_PASS "********"
#define RPI_HOST "192.168.50.1"
#define RPI_UDP_PORT 9999
#define RPI_HTTP_PORT 8080
#define SENSOR_GPIO 25         // D2 (GPIO25) -- C6 と同じ物理ピン
#define STATUS_LED_GPIO 7      // D3、外部LED1(電源ランプ)
#define PILOT_LED_GPIO 11      // D6、外部LED2(パイロットランプ)
#define MODE_SWITCH_GPIO 12    // D7、start/goal切替スイッチ
#define LINK_SWITCH_GPIO 8     // D8、ESP-NOW切替スイッチ
#define DEFAULT_LOCKOUT_MS 10000 // 10秒
// USE_EXTERNAL_ANTENNA は定義しない(C5 はアンテナ切替機構が無い)
```

### 3.3 ビルドと書き込み

USB でボードを接続し、`firmware/` ディレクトリで:

```sh
pio run -e seeed_xiao_esp32c6                                      # ビルドのみ(XIAO ESP32C6、メイン)
pio run -e seeed_xiao_esp32c6 -t upload --upload-port /dev/ttyACM0 # 書き込み

# XIAO ESP32C5(参照用。配布バイナリには含まれない)の場合は env を差し替え
pio run -e seeed_xiao_esp32c5 -t upload --upload-port /dev/ttyACM0
```

シリアルポートが複数ある場合は `--upload-port` で対象を指定します(Windows は `COM5` 等)。省略すると自動検出を試みますが、複数台接続時は誤爆を避けるため明示指定を推奨します。

### 3.4 シリアルモニタ

```sh
pio device monitor -p /dev/ttyACM0 -b 115200
```

`-p` は省略可能ですが、複数台接続時は`3.3`と同様に明示指定を推奨します。

### 3.5 WiFi認証情報のプロビジョニング

`config.h`に`WIFI_SSID`/`WIFI_PASS`を定義していれば、そのまま使う(開発ビルド向け、ビルド時に埋め込まれる)。**両方とも未定義**の場合は配布ビルド向けのプロビジョニングモードになり、起動時にNVS(不揮発メモリ)から認証情報を読み込む。NVSに保存されていなければ、シリアルコンソールでSSID・パスワードの入力を一度だけ求め、入力後はNVSに保存して次回起動以降は再入力不要になる。配布用バイナリ(WIFI_SSID/PASS非埋め込み)にはパスワードが一切含まれないため、公開リポジトリのReleaseに添付しても安全。

### 3.6 シリアル診断コマンド

現場でのトラブルシュート用に、`pio device monitor`等でシリアルに接続した状態でコマンドを入力できる(常時有効、`DEBUG_VERBOSE`不要)。

| コマンド | 内容 |
|---|---|
| `status` | role・link mode(WiFi直結/ESP-NOWクライアント)・uplink状態・NTP同期状況を表示。ESP-NOWクライアントならRSSI・ロール衝突・ホストのアップリンク生死も表示 |
| `restart` | `ESP.restart()`で手動再起動 |
| `help` | コマンド一覧を表示 |

### 3.7 配布用ビルド(現場で焼くだけの利用者向け)

開発フロー(§3.1〜3.4、`pio`でビルド・書き込み)とは別に、ファームウェアを変更しない**書き込むだけの利用者向け**にesptoolのみで完結する配布フローがある。

`vX.Y.Z`形式のタグをpushすると、GitHub Actions(`.github/workflows/firmware.yml`)がWiFi認証情報を含まない`config.h`(`WIFI_SSID`/`WIFI_PASS`未定義、§3.5のプロビジョニングモード)でメインボード(C6)のみをビルドし、`esptool merge_bin`でbootloader・partition-table・appを単一の`.bin`ファイル(`timemon-firmware-esp32c6.bin`)に結合してGitHub Releaseへ添付する。C5は`build`ジョブでのコンパイル確認は続けるが、配布バイナリの対象外(手元で必要なら`firmware/tools/gen_dist_config.py seeed_xiao_esp32c5 < firmware/src/config.h.example > firmware/src/config.h`で生成できる)。結合済みイメージは各セグメントのオフセットが埋め込まれているため、書き込み先は常に`0x0`でよい。

```sh
pip install esptool
esptool.py --chip esp32c6 write_flash 0x0 timemon-firmware-esp32c6.bin
# シリアルコンソール(`screen /dev/ttyACM0 115200` 等)で起動ログを見ながらWiFi SSID/PASSを入力(初回のみ、§3.5参照)
```

start/goalロール・WiFi直結/ESP-NOW切替は物理スイッチ(§2.5・§6.1)で決まるため、配布バイナリはC6用の1種類のみで全構成をカバーできる。

正常起動時のログ例:

```
[wifi] connected, ip=192.168.50.23 boot_id=1234567890
[sync] clock synced
[config] lockout=10.000 sec
[trigger] seq=1 ts=1720000000000000
```

## 4. 運用

### 4.1 起動シーケンスと LED ステータス

起動フロー: **WiFi 接続 → SNTP 同期(chrony@RPi)→ ロックアウト設定取得 → 準備完了**。時刻同期が完了するまでトリガー送信は禁止されます。

| LED | 状態 |
|---|---|
| 速い点滅(約 4Hz) | WiFi 接続中 / WiFi 切断からの再接続中 |
| 点滅(約 2.5Hz) | SNTP 時刻同期の待機中 |
| **点灯(常時)** | **準備完了**(時刻同期済み・トリガー送信可) |
| 消灯 | SNTP 同期失敗(次の再同期まで打刻不能 → §4.3 参照) |

バッテリー交換などで ESP32 が再起動しても、操作なしで自動復帰します(WiFi 再接続 → SNTP 再同期 → LED 点灯)。

### 4.2 start / goal 2 台の設置

1. 同一ファームウェアを 2 台に書き込み、`MODE_SWITCH_GPIO`(D7)のスイッチで役割を設定(GND 短絡=start、開放=goal、§2.5)。起動直後にパイロットランプ(LED2)が start=長い点滅 1 回、goal=短い点滅 2 回で役割を表示するので、書き込み後に必ず目視確認する。
2. スタートライン・ゴールラインに光電センサーを設置し、車両のボディ(ノーズ)が確実にビームを横切る高さに調整。
3. 両方の LED1 が点灯(準備完了)していることを確認。
4. 管理画面のセンサー状態表示(`sensor_status`: 最終受信時刻・ロス率)でハートビートが 5 秒毎に届いていることを確認。

デバウンスロックアウト(既定10秒)は起動時に `GET /api/internal/sensor-config` でサーバから取得されます(サーバ側は秒単位で管理・送信し、ファームウェア内部ではms単位に変換して保持)。管理画面で変更した場合は、センサーが5秒毎に送るハートビートへの応答(UDP、`{"type":"config","lockout_sec":N}`)に相乗りして自動的に反映されます(最大5秒程度のタイムラグ、デバイスの再起動は不要)。

### 4.3 トラブルシュート

| 症状 | 確認・対処 |
|---|---|
| LED が速い点滅のまま(WiFi 不達) | SSID / パスワードのタイプミス、RPi ホットスポットの起動、電波強度(XIAO C6 は外部アンテナ切替を検討。XIAO C5 はファームで 2.4GHz 固定済みなのでバンドの心配は不要、アンテナ接続のみ確認)。2.4GHz 帯であること |
| LED が消灯(SNTP 失敗) | RPi で chrony が動作しているか(`chronyc tracking`)、chrony の `allow` にセンサーのサブネットが含まれるか、`RPI_HOST` が正しいか。**同期失敗のまま放置すると打刻されない**(再同期は 1 時間毎)ので、シリアルモニタで `[sync] clock synced` を確認して再起動するのが早い |
| トリガー不発 | ①LED が点灯(準備完了)か ②配線: プルアップが 3.3V か、共通 GND があるか ③センサーがダークオン設定か(遮ると出力が Low になるかテスターで確認。**3.3V プルアップを接続した状態で 0.8V 未満**であること。ESP32 の Low 判定閾値は 0.25×3.3V=0.825V なので、1V 前後だと Low と認識されない) ④`SENSOR_GPIO` の番号が実配線と一致するか ⑤サーバ側: `timemon` が UDP :9999 で待受けているか、`tools/sensor-sim.py trigger start` で疎通確認 |
| 多重検知(1 台で複数トリガー) | ロックアウト(既定10秒)内のエッジは破棄されるのが正常。それでも多重になる場合はロックアウトを延長、またはセンサー光軸の調整(ミラーや車体の隙間で複数回遮断されていないか) |
| 設定取得失敗ログ `[config] fetch failed` | `RPI_HTTP_PORT` がサーバの待受ポートと一致するか。失敗時は `DEFAULT_LOCKOUT_MS` で動作を継続するので致命的ではない |
| ホットスポット切断後、LED が速い点滅のまま復帰しない(シリアルに `wifi:sta is connecting, return error` が連続出力される) | 起動時にAPが無い、または稼働中に切断された場合、5秒毎に`WiFi.disconnect()`→`WiFi.begin()`で再試行し、5分以上復帰しなければ自動的に`ESP.restart()`する。会場ホットスポットを先に起動しておけば発生しない |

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

## 6. ESP-NOW 中継モード

> ESP-NOW基盤(Discover/Announce/hb中継)、全チャンネル(1〜13、150ms滞在)ディスカバリ、ロール衝突検知、アップリンク断時のtriggerリトライキュー(3秒)、パイロットランプのRSSI周期パルス表示、4点式時刻同期(§6.3)、Long Rangeモード(`ESPNOW_LR_MODE`)、通信の暗号化(`ESPNOW_LMK`)、start/goal 実行時切替、デバッグモード(`DEBUG_FORCE_ROLE_*`/`DEBUG_FORCE_LINK_*`・`DEBUG_VERBOSE`)、WiFiプロビジョニング(§3.5)、シリアル診断コマンド(§3.6)、配布用CI(§3.7)を実装しています。**未実施**: 同一光電センサー出力の並列入力によるtrigger中継の精度実測、LRモード・暗号化の屋外/複数台実運用実測(いずれも実機・現地環境が必要)。

RPi(内蔵アンテナ)からセンサーまで距離があり WiFi が届かない会場向けに、2台のセンサーが ESP-NOW(WiFi とは別の ESP32 同士の直接無線プロトコル)で通信し、電波状況の良い方(ホスト)だけが WiFi でサーバとやり取りする構成を選べます。ホスト/クライアントは `LINK_SWITCH_GPIO`(D8)の物理スイッチで切り替えます(`INPUT_PULLUP`、GND 短絡 = OFF = WiFi 直結(安全側デフォルト)、OPEN = ON = ESP-NOW クライアント)。**OFF のセンサーは常に ESP-NOW ホスト候補としても動作**するため、WiFi 直結のまま追加設定なしで中継役を兼務できます。**サーバ側(`internal/timing/`)は無改修**で成立する設計です。

### 6.1 構成比較

```mermaid
flowchart LR
    subgraph LEGACY["a. 既定構成 — WiFi直結"]
        direction TB
        PB1["光電センサー<br/>START"]
        PB2["光電センサー<br/>GOAL"]
        ES1["ESP32 START<br/>SW=OFF"]
        ES2["ESP32 GOAL<br/>SW=OFF"]
        AP1{{"WiFi ホットスポット<br/>RPi内蔵AP"}}
        RPI1[["Raspberry Pi<br/>計測サーバー + chrony"]]
        PB1 -->|GPIO 立下り| ES1
        PB2 -->|GPIO 立下り| ES2
        ES1 -.->|"WiFi / UDP trigger・hb"| AP1
        ES2 -.->|"WiFi / UDP trigger・hb"| AP1
        AP1 --- RPI1
    end

    subgraph RELAY["b. ESP-NOW中継構成 — オプション"]
        direction TB
        PB3["光電センサー<br/>START"]
        PB4["光電センサー<br/>GOAL"]
        ES3["ESP32 START<br/>SW=ON クライアント"]
        ES4["ESP32 GOAL<br/>SW=OFF ホスト<br/>電波状況が良い側"]
        AP2{{"WiFi ホットスポット<br/>RPi内蔵AP"}}
        RPI2[["Raspberry Pi<br/>計測サーバー + chrony"]]
        PB3 -->|GPIO 立下り| ES3
        PB4 -->|GPIO 立下り| ES4
        ES3 ==>|"ESP-NOW<br/>Relay / Announce / TimeSync"| ES4
        ES4 -.->|"WiFi / UDP 自機分 + 中継分"| AP2
        AP2 --- RPI2
    end
```

凡例: 点線 = WiFi(UDP)、太実線 = ESP-NOW、実線 = GPIO/有線。

### 6.2 ペアリング(ディスカバリ)

クライアントは起動後、WiFiチャンネル1〜13を順にスキャンしながらブロードキャストで Discover パケットを送出します。ホストは自分の現在の WiFi チャンネル上で 2 秒毎に Announce ビーコン(MAC・チャンネル・役割・アップリンク生死を含む)をブロードキャストしており、これによりクライアントは受動的にもホストを発見できます。MAC アドレスの事前ハードコードは不要です。

```mermaid
sequenceDiagram
    autonumber
    participant C as クライアント ESP32<br/>SW=ON
    participant B as ブロードキャスト<br/>FF:FF:FF:FF:FF:FF
    participant H as ホスト ESP32<br/>SW=OFF
    participant S as RPi サーバー

    Note over H,S: ホストはWiFi接続済み<br/>自機のWiFiチャンネル ch_h に固定される

    loop 2秒毎(常時)
        H->>B: Announce {mac, ch_h, role=host, uplink_ok, fw_ver}
    end

    Note over C: 起動 — ESP-NOW初期化<br/>ホスト未知のためチャンネル不明

    loop ch = 1..13 を巡回(各ch 約200ms滞在)
        C->>C: esp_wifi_set_channel(ch)
        C->>B: Discover {mac, role=client, sensor_id}
        alt ch == ch_h(ホストと同じチャンネル)
            B-->>H: Discover 受信
            H->>B: Announce 即時応答(Discover応答)
            B-->>C: Announce 受信 {mac_h, ch_h, uplink_ok}
        else ch != ch_h
            Note over C,H: 届かない — 次チャンネルへ
        end
    end

    Note over C: Announce受信でチャンネルを ch_h に固定
    C->>C: esp_now_add_peer(mac_h, ch_h) ユニキャストピア登録

    Note over C,H: ピア登録完了 → 時刻同期フェーズへ
    Note over C: Announce未受信のままでも<br/>1〜13chのスイープを継続(タイムアウトなし)
```

### 6.3 時刻同期(ESP-NOW経由)

クライアントは WiFi に繋がらず SNTP できないため、ESP-NOW でホストと NTP 風の4タイムスタンプ交換を行い、オフセットを推定します(ホストの応答処理遅延が誤差に乗らない方式)。

```mermaid
sequenceDiagram
    autonumber
    participant C as クライアント ESP32
    participant H as ホスト ESP32

    Note over H: ホストはSNTPでRPi(chrony)と同期済み<br/>ウォールクロックが権威

    loop 5回繰り返す
        C->>C: t1 = 自分の単調クロック esp_timer_get_time()
        C->>H: TimeReq {seq, t1}
        H->>H: t2rx = 自分のウォールクロック(受信直後に取得)
        H->>H: t2tx = 自分のウォールクロック(送信直前に取得)
        H-->>C: TimeResp {seq, t1, t2rx, t2tx}
        C->>C: t3 = 自分の単調クロック(受信直後に取得)
        C->>C: delay = (t3-t1)-(t2tx-t2rx) / offset = ((t2rx-t1)+(t2tx-t3))/2
    end

    Note over C: 5サンプルのうち delay が最小のものを採用(NTP minimum filter)
    Note over C,H: 採用した offset で単調クロックをサーバー時刻基準にアンカーする
    Note over C: 5分毎にこの交換を再実行してドリフトを補正
```

### 6.4 中継(Relay)データフロー

ホストはクライアントから受け取ったペイロードを一切書き換えずそのまま UDP でサーバへ転送する透過プロキシです。`sensor_id`・`timestamp_us`・`seq` はクライアント自身の値のまま届くため、サーバ側の重複排除・ペアリングロジックは無改修で機能します。

```mermaid
sequenceDiagram
    autonumber
    participant PB as 光電センサー
    participant C as クライアント ESP32
    participant H as ホスト ESP32
    participant S as RPi サーバー<br/>UDP :9999

    rect rgb(235, 245, 255)
        Note over PB,S: 打刻(trigger) — クライアント → サーバー
        PB->>C: ビーム遮断(GPIO立下り、ISRで ts 取得)
        C->>C: trigger JSON生成(type/sensor_id/timestamp_us/seq)
        loop 3回バースト(50ms間隔)
            C->>H: ESP-NOW Relay{dir=up, payload=JSON}
            H->>S: UDP sendto(payload) ※無変換
        end
    end

    rect rgb(240, 255, 240)
        Note over C,S: 生存通知(heartbeat)と設定配信 — 双方向
        C->>C: hb JSON生成(type/sensor_id/seq)
        C->>H: ESP-NOW Relay(dir=up, payload=JSON)
        H->>S: UDP sendto(payload) ※無変換
        S-->>H: UDP 応答(config, lockout_sec)
        H-->>C: ESP-NOW Relay(dir=down, payload=応答JSON) ※無変換
        C->>C: lockout_sec を適用(再起動不要)
    end

    rect rgb(255, 248, 235)
        Note over H,S: ホスト自身のセンサー分は直接UDP
        H->>S: UDP trigger / hb(自機のセンサー)
        S-->>H: UDP 応答(config)
    end
```

### 6.5 Uplink 状態遷移

**クライアント側(SW=ON):**

```mermaid
stateDiagram-v2
    direction LR
    state "INIT 初期化" as INIT
    state "DISCOVERING 全チャンネルスキャン" as DISCOVERING
    state "TIME_SYNCING TimeReq/Resp交換" as TIME_SYNCING
    state "LINKED 通常運用" as LINKED
    state "FAILED ロール衝突" as FAILED

    [*] --> INIT
    INIT --> DISCOVERING: スイッチ読取 SW=ON<br/>ESP-NOW初期化完了
    DISCOVERING --> DISCOVERING: ホスト未発見<br/>チャンネルスイープ継続(タイムアウトなし)
    DISCOVERING --> TIME_SYNCING: Announce受信<br/>ユニキャストピア確立
    DISCOVERING --> FAILED: Announceのhost roleが自分と同じ<br/>(設定ミス、リンク拒否)
    FAILED --> FAILED: チャンネルスイープ継続<br/>相手のroleが変われば再判定
    TIME_SYNCING --> LINKED: 5サンプル取得<br/>最小遅延のoffset採用
    TIME_SYNCING --> DISCOVERING: TimeResp無応答タイムアウト
    LINKED --> TIME_SYNCING: 5分経過(定期再同期)
    LINKED --> DISCOVERING: Announce途絶10秒 / 連続送信失敗5回
```

**ホスト側(SW=OFF):**

```mermaid
stateDiagram-v2
    direction LR
    state "INIT 初期化" as INIT
    state "CONNECTING WiFi接続試行" as CONNECTING
    state "SYNCING SNTP時刻同期" as SYNCING
    state "READY 通常運用" as READY

    [*] --> INIT
    INIT --> CONNECTING: スイッチ読取 SW=OFF WiFi.begin()
    CONNECTING --> CONNECTING: 接続失敗リトライ
    CONNECTING --> SYNCING: WiFi接続成功 チャンネル確定
    SYNCING --> READY: chrony/SNTP同期完了
    SYNCING --> CONNECTING: WiFi切断検知
    READY --> CONNECTING: WiFi切断検知
    CONNECTING --> [*]: READYに5分間復帰できずESP.restart()
    SYNCING --> [*]: READYに5分間復帰できずESP.restart()
```

ホストは自分の Uplink 状態のみを LED に反映します。クライアントの LED はホストの `uplink_ok` フラグ(Announce に含まれる)を見て、ESP-NOW は繋がっているがホストのサーバ接続が死んでいる状態を独自に表示します。

### 6.6 トラブルシュート(ESP-NOW中継)

| 症状 | 確認・対処 |
|---|---|
| クライアントのLED2が探索中(遅い点滅)のまま繋がらない(ホスト未検出) | ホスト側(SW=OFF)が起動しているか、Wi-Fiに接続済みか(未接続でもESP-NOWホストとしては機能するが、`WiFi.mode(WIFI_STA)`実行前は動作しない)。シリアル診断コマンド`status`(§3.6)でクライアント側の`link mode`・`uplink状態`を確認。ホスト未検出でも全13チャンネルのスイープを無期限に継続するため、時間経過での自動復旧は待たず配線・電源を確認する |
| チャンネルが一致しない(ホストのAPが会場で別チャンネルに切り替わった) | クライアントは起動時・再探索時に1〜13ch(150ms滞在)を毎回スイープするため、通常は自動追従する。復帰しない場合はホスト側のWi-Fi接続自体が切れていないか(`status`コマンドでホストの`uplink state`を確認)、あるいはクライアント側が古いピア情報のまま(`[espnow] host announce timed out, re-discovering`のログが出ているか)を確認 |
| ロール重複(両センサーが同じstart/goalに設定されている) | クライアント側シリアルに`[espnow] ROLE COLLISION: host announced the same role as this client, refusing to link`が出力される。LED2は`RoleCollision`背景パターン(超高速点滅)。物理スイッチ(§2.5)またはconfig.hの`DEBUG_FORCE_ROLE_*`で片方の役割を訂正する |
