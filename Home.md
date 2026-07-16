Go + SQLite + SSE で作られた、ジムカーナ(自由走行形式)向け通過タイム計測・リアルタイム表示サーバーのドキュメント一式です。

## システム概要

- 単一Goバイナリ (`timemon`) に画面テンプレート・静的ファイルをすべて埋め込み。会場のRaspberry Pi等に1つ置くだけで動作。
- 計測はESP32光電センサー(UDP)または運営による手計測。
- リアルタイム表示はSSE(Server-Sent Events)。ランキング・出走キュー・コース上車両などが全クライアントへ即時反映される。
- マルチイベント対応: アクティブなイベントは常に最大1つ、終了イベントは閲覧専用アーカイブになる。ユーザー(drivers)・車両(vehicles)はイベントをまたいで共有される資産。
- 認証はパスワードレス。登録時発行のトークンURL(QRコード)+セッションCookie。

## システム構成図

```
                                会場LAN
   ┌──────────┐  UDP:9999 JSON   ┌───────────────────────────┐
   │ ESP32     │ ───trigger/hb──▶│ Raspberry Pi (timemon)      │
   │ (start)   │                 │  ┌─────────────────────┐  │
   └──────────┘                 │  │ internal/timing       │  │
   ┌──────────┐                 │  │  (UDPペアリング/orphan)│  │
   │ ESP32     │ ───trigger/hb──▶│  └──────────┬──────────┘  │
   │ (goal)    │                 │             │              │
   └──────────┘                 │  ┌──────────▼──────────┐  │
                                 │  │ internal/store (SQLite)│  │
                                 │  └──────────┬──────────┘  │
                                 │             │              │
                                 │  ┌──────────▼──────────┐  │
                                 │  │ internal/snapshot     │  │
                                 │  │  (ranking/queue/...)  │  │
                                 │  └──────────┬──────────┘  │
                                 │             │              │
                                 │  ┌──────────▼──────────┐  │
                                 │  │ internal/sse (Hub)    │  │
                                 │  └──────────┬──────────┘  │
                                 │             │              │
                                 │  ┌──────────▼──────────┐  │
                                 │  │ internal/web (HTTP)   │  │
                                 │  │  pages / REST / SSE   │  │
                                 │  └──────────┬──────────┘  │
                                 └─────────────┼──────────────┘
                                               │ HTTP/SSE
                       ┌───────────────────────┼───────────────────────┐
                       ▼                       ▼                       ▼
                 観客(モニター/          参加者(マイページ/       運営(admin画面)
                 ランキング/              登録/QRログイン)
                 アーカイブ)
```

外部公開する場合はリバースプロキシ(Cloudflare Tunnel等)を挟むのが前提の設計です。詳細は [[Server-Setup]] を参照してください。

## 全ページ目次

### サーバー・運用

- [[Server-Setup]] — ビルド、CLIフラグ、初回セットアップ、systemd化、リバースプロキシ/Cloudflare設定
- [[Event-Guide]] — イベントライフサイクル、運営画面の操作、複数イベント運用の考え方
- [[Pages]] — 画面(`/` `/ranking` `/archive` `/mypage` `/register` `/admin` `/setup`)の機能と操作方法
- [[API]] — 全HTTPルート・SSEトピック・認証方式
- [[Architecture]] — ディレクトリ構成・DBスキーマ・マルチイベント設計・SSE/スナップショットの流れ
- [[CI]] — CI/CD構成・リリース手順

### ハードウェア(センサー)

- [[Sensor-Device]] — ESP32光電センサーの構成・ファームウェア
- [[RPi-Direct-Sensor]] — Raspberry Pi直結構成
- [[Timing-Accuracy]] — 計測精度・時刻同期について

## リポジトリ

[github.com/macky34/gymkhana-time-monitor](https://github.com/macky34/gymkhana-time-monitor)
