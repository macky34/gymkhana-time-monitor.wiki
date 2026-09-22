Go + SQLite + SSE で作られた、ジムカーナ(自由走行形式)向け通過タイム計測・リアルタイム表示サーバーのドキュメント一式です。

## システム概要

- 単一Goバイナリ (`timemon`) に画面テンプレート・静的ファイルをすべて埋め込み。会場のRaspberry Pi等に1つ置くだけで動作。
- 計測はESP32光電センサー(UDP)または運営による手計測。
- リアルタイム表示はSSE(Server-Sent Events)。ランキング・出走待ち列・コース上車両などが全クライアントへ即時反映される。
- マルチイベント対応: アクティブなイベントは常に最大1つ、終了イベントは閲覧専用アーカイブになる。ユーザー(drivers)・車両(vehicles)はイベントをまたいで共有される資産。
- 認証はパスワードレス。登録時発行のトークンURL(QRコード)+認証Cookie(有効期限365日、ブラウザ再起動後もログイン維持)。

## システム構成図

```mermaid
flowchart TD
    subgraph LAN["会場LAN"]
        ESP32S["ESP32 (start)"]
        ESP32G["ESP32 (goal)"]
        subgraph Pi["Raspberry Pi (timemon)"]
            Timing["internal/timing<br/>(UDPペアリング/orphan)"]
            Store["internal/store<br/>(SQLite)"]
            Snapshot["internal/snapshot<br/>(ranking/queue/...)"]
            SSE["internal/sse<br/>(Hub)"]
            Web["internal/web<br/>(HTTP: pages/REST/SSE)"]
            Timing --> Store --> Snapshot --> SSE --> Web
        end
        ESP32S -- "UDP:9999 JSON<br/>trigger/hb" --> Timing
        ESP32G -- "UDP:9999 JSON<br/>trigger/hb" --> Timing
    end
    Web -- "HTTP/SSE" --> Viewer["観客<br/>(モニター/ランキング/アーカイブ)"]
    Web -- "HTTP/SSE" --> Participant["参加者<br/>(マイページ/登録/QRログイン)"]
    Web -- "HTTP/SSE" --> Admin["運営<br/>(admin画面)"]
```

外部公開する場合はリバースプロキシ(Cloudflare Tunnel等)を挟むのが前提の設計です。詳細は [[Server-Setup]] を参照してください。

> 上図は2台ともRPiとWiFiで直接通信する既定構成です。RPiの電波が届きにくい会場では、2台のESP32がESP-NOW(WiFiとは別の直接無線)で通信し、電波状況の良い方だけがWiFiでサーバーとやり取りする「中継モード」も選べます(サーバー側は無改修、詳細は[[Sensor-Device]] §6)。

## 全ページ目次

### サーバー・運用

- [[Server-Setup]] — ビルド、CLIフラグ、初回セットアップ、systemd化、リバースプロキシ/Cloudflare設定
- [[Event-Guide]] — イベントライフサイクル、運営画面の操作、複数イベント運用の考え方
- [[Pages]] — 画面(`/` `/ranking` `/archive` `/mypage` `/entry` `/admin` `/setup`)の機能と操作方法
- [[API]] — 全HTTPルート・SSEトピック・認証方式
- [[Architecture]] — ディレクトリ構成・DBスキーマ・マルチイベント設計・SSE/スナップショットの流れ
- [[CI]] — CI/CD構成・リリース手順

### ハードウェア(センサー)

- [[Sensor-Device]] — ESP32光電センサーの構成・ファームウェア
- [[RPi-Direct-Sensor]] — Raspberry Pi直結構成
- [[Timing-Accuracy]] — 計測精度・時刻同期について

## リポジトリ

[github.com/macky34/gymkhana-time-monitor](https://github.com/macky34/gymkhana-time-monitor)
