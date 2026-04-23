# Night Light Crisis

NASA Black Marble の月次夜間光を使って、都市の光が消えた瞬間を before / after で比較する縦長Webアプリです。

## Features

- 5つのケーススタディをカードで切り替え
- NASA GIBS Black Marble の月次夜間光を比較表示
- before / after スライダーと統計 HUD
- 冒頭用 `summary.html` とナレーション設定JSONを同梱

## Tech Stack

- HTML / CSS / JavaScript
- Leaflet.js
- NASA GIBS WMS
- Docker + nginx

## Usage

```bash
docker compose up -d
# Open http://localhost:8887
```

## Data Sources

- NASA GIBS / Black Marble
- GIBS の現行公開範囲に合わせ、古いケースは年次 Black Marble、近年ケースは日次 DNB を使用
- ケース説明と影響人口はアプリ内の静的データ
