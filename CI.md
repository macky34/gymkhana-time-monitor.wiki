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

### firmware

ESP32ファームウェアのビルド検証。`dorny/paths-filter` で `firmware/**` に変更があった場合のみ実際にビルドする(変更が無ければ各ステップをスキップして成功扱い)。

- Python 3.12 + PlatformIO をインストール
- `config.h.example` を `config.h` にコピー(実物の `config.h` はWiFi認証情報等を含むためgitignore)
- `pio run` で全env(`esp32dev` / `seeed_xiao_esp32c6` の2ボード。start/goalの区別は `config.h` の `SENSOR_ID` で行うためenvは分かれていない)をビルドし、`firmware/.pio/build/*/firmware.bin` をArtifact化(30日保持)

ファームウェア自体の書き込み・設定手順は [[Sensor-Device]] を参照。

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

## 拡張方法

- **Goバージョン更新**: `go.mod` の `go` ディレクティブを上げれば、CIは `go-version-file: go.mod` 経由で自動追従する。ワークフロー側の変更は不要。
- **ビルドターゲット追加**(例: windows/amd64): buildジョブの `strategy.matrix` に軸を追加し、`GOOS`/`GOARCH` とバイナリ名の組み立てを合わせて変更する。releaseジョブは `timemon-linux-*` のglobでコピーしているため、命名を変える場合は `Flatten release assets` ステップのパターンも更新すること。
- **チェック追加**(lint等): verifyジョブにステップを足す。外部依存を増やさない方針(リポジトリの開発ルール)との整合に注意。
- **firmwareのenv追加**: `firmware/platformio.ini` にenvを足せば `pio run` が全envをビルドするため、ワークフロー変更は不要。
