GitHub Actions によるCI/CDの構成とリリース手順です。定義ファイルは `.github/workflows/ci.yml`。ビルドの前提条件は [[Architecture]]、成果物の配置・起動は [[Server-Setup]] を参照してください。

> 歴史的経緯: 当初はGitLab CI(`.gitlab-ci.yml`)だったが、GitHub Actionsに移行済み(`.gitlab-ci.yml` は削除)。

## トリガー(動作条件)

```yaml
on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
```

- `main` へのpush、`v*` タグのpush、全pull requestで起動。
- 権限はデフォルト `contents: read`(releaseジョブのみ `contents: write` に昇格)。

## ジョブ構成

### verify

Ubuntu上でGoのツールチェーン検証を行う(Goバージョンは `go.mod` の `go-version-file` 指定に追従)。

```sh
test -z "$(gofmt -l .)"   # フォーマット差分ゼロ
go vet ./...
go test -race -count=1 ./...
```

ローカルの開発ルール(リポジトリの `CLAUDE.md`)と同じチェック内容+`-race`。

### build(needs: verify)

`GOARCH: [amd64, arm64]` のmatrixで linux 用バイナリを2つビルドする。

- `CGO_ENABLED=0`、`-trimpath`、`-ldflags "-s -w -X main.version=<version>"`。
- version文字列はタグpushなら `refs/tags/` のタグ名、それ以外はコミットSHAの先頭8文字。バイナリ起動時のログ(`timemon <version> listening on ...`)に埋め込まれる。
- 成果物 `timemon-linux-amd64` / `timemon-linux-arm64` はArtifactとして30日保持。

### firmware(別ワークフロー `firmware.yml`)

ESP32ファームウェア(`firmware/`)のビルド検証は、Goとはライフサイクルが独立しているため**別ワークフロー** `.github/workflows/firmware.yml` で行う。GitHub標準の `paths` フィルタにより、`firmware/**` に変更があるPR・pushでのみ起動する(外部アクションは使わない)。

**env毎にジョブを分けている。** 並列化が目的ではなく環境を分離するためである。`espressif32`(esp32dev)と `platform-seeedboards`(XIAO系)は `~/.platformio/packages/tool-esptoolpy` を共有するため、同一環境で esp32dev を先にビルドすると公式のesptool v4系が居座り、Seeedのビルドスクリプトが渡すv5系の引数を解釈できずに失敗する。ジョブを分ければランナーごとに `~/.platformio` が独立するので、この汚染経路自体が無くなる。

- matrix: `esp32dev` / `seeed_xiao_esp32c6` / `seeed_xiao_esp32c5`
- `fail-fast: false`。1つ落ちても他envの結果を見たい
- キャッシュの `key` と `restore-keys` は**必ずenv単位にする**。共通にすると他envの汚染されたキャッシュが復元され、分離した意味が無くなる
- esptool はPythonの依存モジュールを同梱しないため、`intelhex` 等をPlatformIOと同じPython環境へ導入するステップを置いている(詳細は [[Sensor-Device]] §3.1「既知のセットアップ問題」)
- `config.h` は台毎の識別情報を持ちgitignoreされているため、`config.h.example` からコピーして生成する。コンパイルが通るかのみを見る

書き込み・設定手順は [[Sensor-Device]] を参照。

### release(needs: verify, build)

`refs/tags/v*` のときのみ実行。buildジョブのArtifactをダウンロードし、`softprops/action-gh-release` で GitHub Release に `timemon-linux-*` バイナリを添付する。

## リリース手順

```sh
git tag v1.2.3
git push origin v1.2.3
```

1. タグpushでCIが起動し、verify → build(version=`v1.2.3` 埋め込み)→ release が走る。
2. GitHub Releasesページに `timemon-linux-amd64` / `timemon-linux-arm64` が添付される。
3. デプロイは手動: 本番機(RPi)で該当バイナリを `curl -LO` し、systemdユニットを再起動([[Server-Setup]])。**イベント当日の自動差し替えは行わない**(設計方針)。

## 開発時の動作確認

CIパイプラインとは別に、開発時のローカルでの動作確認は `.claude/skills/live-check/SKILL.md` の `/live-check` スキルで行います。

- **Phase A**: 一時DBに対して `tools/sensor-sim.py` でUDP打刻を送り込み、シミュレータによる自動E2E検証を行う。
- **Phase B**: 本番 `event.sqlite3` の一時コピーを別ポートで起動し、人間による最終確認を行う。

Phase Bでは **PC画面とスマホ画面を同時に表示して確認するのが標準手順**です。`tools/dual-browser.sh` が、SSH越しのX11転送を使って本物のChromiumをPCサイズ(既定 1280x800)・スマホサイズ(既定 390x844)の2窓同時に起動します。別プロファイルディレクトリを使うため2窓は別セッション(別Cookie)になり、運営コンソールと参加者マイページを同時に開く、といった使い方もできます。

手元がWindows + RLoginの場合、X11転送には内蔵Xサーバーを持たないRLoginではなくVcXsrv等が別途必要です。

1. VcXsrvをXLaunchで起動(Multiple windows / Start no client / 「Disable access control」にチェック / 「Native opengl」はオフ)。
2. RLoginで [表示] → [オプション] → 「プロトコル」→「ポートフォワード」→「X11ポートフォワードを使用する」にチェックして接続し直す。
3. `echo $DISPLAY` が `localhost:10.0` のように出れば成功。

X11が使えない場合は `tools/dual-browser.sh` の代わりにURL提示のみになり、スマホ確認は手元ブラウザのDevToolsデバイスエミュレーションか、同じLAN内の実機スマホで同じURLを開く方法を使います。

## 拡張方法

- **Goバージョン更新**: `go.mod` の `go` ディレクティブを上げれば、CIは `go-version-file: go.mod` 経由で自動追従する。ワークフロー側の変更は不要。
- **ビルドターゲット追加**(例: windows/amd64): buildジョブの `strategy.matrix` に軸を追加し、`GOOS`/`GOARCH` とバイナリ名の組み立てを合わせて変更する。releaseジョブは `timemon-linux-*` のglobでコピーしているため、命名を変える場合は `Flatten release assets` ステップのパターンも更新すること。
- **チェック追加**(lint等): verifyジョブにステップを足す。外部依存を増やさない方針(リポジトリの開発ルール)との整合に注意。
- **firmwareのビルド対象追加**: `firmware/platformio.ini` にenvを追加したら、`firmware.yml` の `strategy.matrix.env` にも同じ名前を足す。env毎にジョブを分ける構成のため、ここに書かないとCIでビルドされない。
