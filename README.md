# 桃園市豪雨災害調查團平台

創作者：HHHuang

豪雨災害事件與災害點現地調查系統，Rust axum 單一服務，前端內嵌 binary，後端 JSON 持久化。

## 功能

- 工作儀表板：豪雨事件數、災害點數、受災人口、受損額度統計
- 豪雨事件建立（名稱/日期/累積雨量/影響行政區/概要）
- 災害點紀錄（行政區、淹水區別、地點、座標、相關河川、深度/面積/退水時間、受災人口/戶數/受損額度、備註；依事件篩選）
- 災害原因判定（降雨/排水/河川地形/人為土地使用複選＋說明）
- 建議對策（工程/非工程措施複選＋具體建議）
- 六大調查分析柱（降雨特性、治水系統、氾濫實態、地形關係、功能影響、多源資料整合）＋綜合備註
- JSON 匯出/匯入（覆蓋或合併）、列印調查報告、清除資料
- 易淹水河川/區域參考、個資保護與品質檢核提醒

> 本平台為輔助紀錄與整理工具，原因判定、對策與分析結論均屬調查團初步意見，須經主管機關專業人員現地會勘與正式審查後，始得作為官方結論。

## 架構

- Rust + axum + tokio，單一 binary，前端 `src/index.html` 以 `include_str!` 內嵌
- 綁定 `127.0.0.1:8896`（可用環境變數 `BIND_ADDR` 覆寫）
- 後端持久化：`GET/PUT/DELETE /api/state`，狀態存 `data/state.json`（`DATA_DIR` 可覆寫），原子寫入、單筆上限 10MB、結構驗證（須含 events/points 陣列）；瀏覽器 localStorage 同步備份與 fallback
- `GET /api/health` 健康檢查

## 建置與執行

```bash
cargo build --release
./target/release/taoyuan-rain-survey
# 開啟 http://127.0.0.1:8896
```

systemd user service 範例：

```ini
[Unit]
Description=Taoyuan Rain Survey
After=network.target

[Service]
WorkingDirectory=%h/projects/taoyuan-rain-survey
ExecStart=%h/projects/taoyuan-rain-survey/target/release/taoyuan-rain-survey
Restart=on-failure

[Install]
WantedBy=default.target
```

## 資料與隱私

- 調查資料存於本機 `data/`（已 gitignore，不進 repo）；請定期匯出 JSON 備份
- 填寫時請避免記錄非必要個人資料（姓名、電話、身分證字號、門牌），訪談內容請去識別化
- 僅綁 localhost、無登入驗證；對外服務需自行加反向代理與驗證
- 頁首機關標誌已移除；本 repo 不含機關標誌，MIT 授權不及於任何商標

## 授權

MIT License，Copyright (c) 2026 HHHuang
