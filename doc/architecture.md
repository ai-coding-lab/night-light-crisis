# night-light-crisis 設計書

## ディレクトリ構成

```text
night-light-crisis/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── doc/
│   └── architecture.md
└── src/
    ├── index.html
    ├── summary.html
    └── narration-script.json
```

## 使用ライブラリ一覧

| ライブラリ | バージョン | 用途 |
|-----------|-----------|------|
| Leaflet.js | 1.9.4 (CDN) | 地図描画、カメラ移動、WMSレイヤ表示 |
| NASA GIBS WMS | Public API | 月次 Black Marble 夜間光タイル取得 |

## コンテナレベルのデータフロー

```mermaid
flowchart LR
  Browser -->|GET :8887| Nginx
  Nginx -->|serve| StaticFiles[index.html / summary.html / narration-script.json]
  Browser -->|WMS request| NASAGIBS[NASA GIBS\nBlack Marble Monthly]
  NASAGIBS -->|imagery tiles| Browser
```

## モジュールレベルのデータフロー

```mermaid
flowchart TD
  A[CASES 定義] --> B[renderCaseCards]
  A --> C[setActiveCase]
  C --> D[Leaflet map.flyTo]
  C --> E[beforeLayer.setParams\n time=beforeDate]
  C --> F[afterLayer.setParams\n time=afterDate]
  C --> G[HUD更新\nタイトル/人口/変化率]
  C --> H[バーグラフ更新]
  I[range input] --> J[updateSplit]
  J --> K[after pane clip-path]
  J --> L[発光ディバイダー位置更新]
  M[autoplay timer] --> C
```

## 実装メモ

- 主マップは Leaflet の単一インスタンスで管理
- before は全面表示、after は専用 pane に重ねて `clip-path` で右側のみ表示
- 冒頭イントロは 3.4 秒でフェードアウトし、アプリ本体へ遷移
- HUD とケース説明は静的データから更新し、動画視聴中でも常に数値が動くようにする
- NASA 公開エンドポイントの現状に合わせ、旧ケースは年次 Black Marble、近年ケースは日次 DNB の近傍時点で比較する

## データ出典

- NASA Black Marble / NASA GIBS
- ケース説明、影響人口、光量スコアはデモ用の静的編集値
