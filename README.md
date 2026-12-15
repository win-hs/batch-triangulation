# 批次三角定位工具

CSV 批次版的無線電追蹤三角定位工具。上傳一份 CSV，一次批次計算多個定位組的目標位置，並全部顯示在同一張地圖上。

線上版：https://win-hs.github.io/batch-triangulation/

## CSV 格式

每列一個觀測站。上傳後在欄位對應畫面指定 group／經度／緯度／方位角（必填）與日期（可選，磁北用）對應的欄位，同名欄（`group, lat, lon, azimuth, date` 等）會自動預選。其餘欄位忽略但保留於輸出。同一 group 的多列構成一個定位組（≥ 2 站才能定位）。

```csv
group,lat,lon,azimuth,date
A,24.05,120.45,63.4,2026-05-01
A,24.05,120.65,296.6,2026-05-01
A,24.15,120.55,180,2026-05-01
```

頁面內提供「下載範例」可直接取得示範資料。

## 功能

- 左側地圖：每組一色，畫出各站、方位線與估算目標（✕）。
- 全域設定（套用所有組）：真北／磁北（日期可用 CSV 或自訂）、平面／Geodesic、Centroid／MLE。
- 依 group 分類的圖例：可勾選控制顯示，支援「全選／全取消／取消無交會點」。
- 容錯：組內不交會的站會自動忽略、以其餘有效交點定位並標示。
- 下載結果 CSV：保留原欄位，附加 `tri_lat, tri_long, tri_status`。

## 技術

純 vanilla JS，無 build：Leaflet（地圖，CDN）、geomag.js（WMM2025 磁偏角，self-hosted）。介面採 Field-Box 共用 UI（日／夜模式、中文／EN）。
