# Night Light Crisis - Conversation Log

## Design Decisions / 設計判断

### Data Source / データソース

- **選択**: NASA GIBS の Black Marble 月次レイヤを Leaflet から WMS で利用
- **理由**: 同じレイヤを before / after で簡潔に切り替えでき、Leaflet 側の互換性を高く保てるため

### Endpoint Adjustment / エンドポイント調整

- **選択**: 実装は WMTS に切り替え、古いケースは `VIIRS_Black_Marble` 年次タイル、近年ケースは `VIIRS_SNPP_DayNightBand_At_Sensor_Radiance` 日次タイルを利用
- **理由**: プロンプト記載の月次 `SurfaceRadiance_At_Sensor_M11_Monthly` は現在の公開 GIBS エンドポイントで解決できず、現行 Capabilities 上の有効レイヤへ寄せる必要があったため

### Date Handling / 日付の扱い

- **選択**: 2010 指定のシリア、リビアは `2012-01-01` を before の代替として使用
- **理由**: Black Marble の月次データ提供開始が 2012 年以降のため。プロンプトの意図を保ちつつ、実データに合わせるため

### Before/After Correction / Before・After修正

- **選択**: シリア、プエルトリコ、ウクライナ、リビアは `VIIRS_SNPP_DayNightBand` の日次タイルへ統一し、韓国の恒常比較はベネズエラ全国停電の時系列比較へ差し替え
- **理由**: 年次 `VIIRS_Black_Marble` では中央線の左右が実イベント前後にならず差が読みにくかったため。各ケースで実際に変化が出る日付へ寄せ、比較UIの意味を揃えるため

### UI Direction / UI方針

- 漆黒背景にシアンの比較ライン、アンバー/レッドの危機HUDを採用
- 9:16 縦長で、冒頭数秒の引きになるよう巨大テロップと常時変化する数値を配置
- スライダーは CSS クリップで after レイヤを露出させるカスタム実装
