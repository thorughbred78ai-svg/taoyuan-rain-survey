# Taiwan Rain Survey — Structured heavy-rain disaster investigation

> **Maintenance status: frozen / 維護狀態：凍結。** No new features; security/dependency fixes only. For active development see [taoyuan-impact](https://github.com/thorughbred78ai-svg/taoyuan-impact) (Taiwan disaster impact assessment). 本專案已凍結新功能，僅修安全與依賴問題；現役開發請見 [taoyuan-impact](https://github.com/thorughbred78ai-svg/taoyuan-impact)。


> **Pain point:** Post-storm surveys produce inconsistent reports. This platform structures disaster points, cause determination and countermeasures for Taiwan survey teams.

[English](#english) | [繁體中文](#zh-tw)

**One-line install:** `git clone https://github.com/thorughbred78ai-svg/taoyuan-rain-survey && cd taoyuan-rain-survey && cargo run --release → http://127.0.0.1:8896`

![screenshot](docs/screenshot.png)

**Ecosystem:** [Taiwan GIS AI](https://github.com/thorughbred78ai-svg/taiwan-gis-ai) · [Gov Data MCP](https://github.com/thorughbred78ai-svg/taiwan-gov-data-mcp) · [Showcase](https://thorughbred78ai-svg.github.io/)

---

<a id="zh-tw"></a>

# 台灣豪雨災害調查團平台

[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Release](https://img.shields.io/github/v/release/thorughbred78ai-svg/taoyuan-rain-survey)](https://github.com/thorughbred78ai-svg/taoyuan-rain-survey/releases) [![Rust](https://img.shields.io/badge/Rust-axum-orange?logo=rust&logoColor=white)](https://www.rust-lang.org/)

![主畫面截圖 Screenshot](docs/screenshot.png)

**一行啟動 / Quick start：** `git clone https://github.com/thorughbred78ai-svg/taoyuan-rain-survey.git && cd taoyuan-rain-survey && cargo run --release`，然後開啟 <http://127.0.0.1:8896>。預編譯 binary（Linux x86_64）見 [Releases](https://github.com/thorughbred78ai-svg/taoyuan-rain-survey/releases)。

[繁體中文](#繁體中文) | [English](#english)

## 繁體中文

創作者：HHHuang

豪雨災害事件與災害點現地調查系統，Rust axum 單一服務，前端內嵌 binary，後端 JSON 持久化。

### 功能

- 工作儀表板：豪雨事件數、災害點數、受災人口、受損額度統計
- 豪雨事件建立（名稱/日期/累積雨量/影響行政區/概要）
- 災害點紀錄（行政區、淹水區別、地點、座標、相關河川、深度/面積/退水時間、受災人口/戶數/受損額度、備註；依事件篩選）
- 災害原因判定（降雨/排水/河川地形/人為土地使用複選＋說明）
- 建議對策（工程/非工程措施複選＋具體建議）
- 六大調查分析柱（降雨特性、治水系統、氾濫實態、地形關係、功能影響、多源資料整合）＋綜合備註
- JSON 匯出/匯入（覆蓋或合併）、列印調查報告、清除資料
- 易淹水河川/區域參考、個資保護與品質檢核提醒
- 繁體中文 / English 即時切換（右下角按鈕，偏好存於 localStorage；介面文字、選項、placeholder、結果與錯誤/確認訊息隨切換重繪，儲存的資料值不變；使用者輸入內容保留原文）

> 本平台為輔助紀錄與整理工具，原因判定、對策與分析結論均屬調查團初步意見，須經主管機關專業人員現地會勘與正式審查後，始得作為官方結論。

### 架構

- Rust + axum + tokio，單一 binary，前端 `src/index.html` 以 `include_str!` 內嵌
- 綁定 `127.0.0.1:8896`（可用環境變數 `BIND_ADDR` 覆寫）
- 後端持久化：`GET/PUT/DELETE /api/state`，狀態存 `data/state.json`（`DATA_DIR` 可覆寫），原子寫入、單筆上限 10MB、結構驗證（須含 events/points 陣列）；瀏覽器 localStorage 同步備份與 fallback
- `GET /api/health` 健康檢查

### Telegram 查詢與推播範例

[`telegram/`](telegram/) 提供標準函式庫 Python Bot 範例：`/status`、`/events`、`/subscribe` 指令查詢與訂閱推播（去重）。token 只走 `TELEGRAM_BOT_TOKEN` 環境變數、chat id 白名單，詳見 [telegram/README.md](telegram/README.md)。

### 建置與執行

```bash
cargo build --release
./target/release/taoyuan-rain-survey
# 開啟 http://127.0.0.1:8896
```

systemd user service 範例：

```ini
[Unit]
Description=Taiwan Rain Survey
After=network.target

[Service]
WorkingDirectory=%h/projects/taoyuan-rain-survey
ExecStart=%h/projects/taoyuan-rain-survey/target/release/taoyuan-rain-survey
Environment=IDLE_TIMEOUT_SECS=600
Restart=on-failure

[Install]
WantedBy=default.target
```

### systemd socket activation（閒置自動停）

systemd user unit 範本見 `systemd/taoyuan-rain-survey.service` 與
`systemd/taoyuan-rain-survey.socket`。平時只有 socket 在監聽 `127.0.0.1:8896`，
第一個連線進來才啟動服務（systemd 以 fd 3 傳入 listening socket，程式偵測
`LISTEN_FDS` 後接手，無額外依賴）；閒置 `IDLE_TIMEOUT_SECS` 秒（service 預設
600）無請求，程序以 exit 0 自動退出釋放資源（`Restart=on-failure` 不會重啟），
下次連線再由 socket 喚醒（本機實測首次喚醒約 15ms）。

```bash
cp systemd/taoyuan-rain-survey.service systemd/taoyuan-rain-survey.socket ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user disable --now taoyuan-rain-survey.service   # 不要 enable service 本身
systemctl --user enable --now taoyuan-rain-survey.socket
curl http://127.0.0.1:8896/api/health          # 觸發喚醒
```

- `IDLE_TIMEOUT_SECS=0` 可停用閒置退出；直接執行 binary（無 `LISTEN_FDS`）時
  仍自行 bind `BIND_ADDR`（預設 `127.0.0.1:8896`），行為不變。
- 若要改回常駐：先 `systemctl --user disable --now taoyuan-rain-survey.socket`，
  再 enable service，避免 socket 與服務同時 bind 同一 port。

### 資料與隱私

- 調查資料存於本機 `data/`（已 gitignore，不進 repo）；請定期匯出 JSON 備份
- 填寫時請避免記錄非必要個人資料（姓名、電話、身分證字號、門牌），訪談內容請去識別化
- 僅綁 localhost、無登入驗證；對外服務需自行加反向代理與驗證
- 頁首機關標誌已移除；本 repo 不含機關標誌，MIT OR Apache-2.0 雙授權不及於任何商標

### 授權

MIT License，Copyright (c) 2026 HHHuang

### 記憶體分配器

全域分配器採 [mimalloc](https://github.com/microsoft/mimalloc)（feature `mimalloc`，預設啟用）；以 `cargo build --release --no-default-features` 可改回系統分配器。小型服務建議設定環境變數 `MIMALLOC_ARENA_EAGER_COMMIT=0` 降低閒置 RSS。

## English

Creator: HHHuang

A system for heavy-rain disaster events and on-site disaster-point surveys: a single Rust axum service with the frontend embedded in the binary and backend JSON persistence.

### Features

- Work dashboard: counts of heavy-rain events and disaster points, affected population, estimated losses
- Heavy-rain event creation (name/date/cumulative rainfall/affected districts/summary)
- Disaster-point records (district, flooding area type, location, coordinates, related river, depth/area/drainage time, affected population/households/estimated losses, notes; filterable by event)
- Disaster cause assessment (rainfall/drainage/river-terrain/human land-use multiple selection + explanation)
- Recommended countermeasures (structural/non-structural multiple selection + specific recommendations)
- Six survey analysis pillars (rainfall characteristics, flood-control system, inundation conditions, terrain relationship, functional impacts, multi-source data integration) + integrated notes
- JSON export/import (overwrite or merge), print survey report, clear data
- Flood-prone river/area reference, personal-data protection and quality-check reminders
- Traditional Chinese / English instant toggle (button at bottom right; preference stored in localStorage; interface text, options, placeholders, results and error/confirmation messages redraw on switching, stored data values unchanged; user-entered content remains in the original language)

> This platform is a record-keeping and organization aid. Cause assessments, countermeasures and analysis conclusions are the survey team's preliminary opinions and may serve as official conclusions only after on-site joint inspection and formal review by professionals of the competent authorities.

### Architecture

- Rust + axum + tokio, a single binary; the frontend `src/index.html` is embedded with `include_str!`
- Binds `127.0.0.1:8896` (overridable with the `BIND_ADDR` environment variable)
- Backend persistence: `GET/PUT/DELETE /api/state`; state stored in `data/state.json` (`DATA_DIR` overridable), atomic writes, 10MB single-record limit, structure validation (must contain events/points arrays); browser localStorage synchronous backup and fallback
- `GET /api/health` health check

### Telegram query & push example

[`telegram/`](telegram/) contains a standard-library Python bot example: `/status`, `/events`, `/subscribe` queries plus deduplicated subscription pushes. Token via `TELEGRAM_BOT_TOKEN` environment only, chat-ID allow-list; see [telegram/README.md](telegram/README.md).

### Build and run

```bash
cargo build --release
./target/release/taoyuan-rain-survey
# Open http://127.0.0.1:8896
```

Example systemd user service:

```ini
[Unit]
Description=Taiwan Rain Survey
After=network.target

[Service]
WorkingDirectory=%h/projects/taoyuan-rain-survey
ExecStart=%h/projects/taoyuan-rain-survey/target/release/taoyuan-rain-survey
Environment=IDLE_TIMEOUT_SECS=600
Restart=on-failure

[Install]
WantedBy=default.target
```

### systemd socket activation (idle auto-stop)

systemd user unit templates are in `systemd/taoyuan-rain-survey.service` and
`systemd/taoyuan-rain-survey.socket`. Normally only the socket listens on `127.0.0.1:8896`;
the service starts on the first connection (systemd passes the listening socket
as fd 3; the program detects `LISTEN_FDS` and takes over, with no extra
dependencies); after `IDLE_TIMEOUT_SECS` seconds (service default 600) with no
requests, the process exits with exit 0 to release resources (`Restart=on-failure`
does not restart it), and the next connection wakes it via the socket (measured
first wake-up about 15ms locally).

```bash
cp systemd/taoyuan-rain-survey.service systemd/taoyuan-rain-survey.socket ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user disable --now taoyuan-rain-survey.service   # do not enable the service itself
systemctl --user enable --now taoyuan-rain-survey.socket
curl http://127.0.0.1:8896/api/health          # trigger wake-up
```

- `IDLE_TIMEOUT_SECS=0` disables idle exit; when running the binary directly
  (without `LISTEN_FDS`) it still binds `BIND_ADDR` itself (default `127.0.0.1:8896`), unchanged.
- To return to always-on: first `systemctl --user disable --now taoyuan-rain-survey.socket`,
  then enable the service, to avoid the socket and service binding the same port.

### Data and privacy

- Survey data is stored in local `data/` (gitignored, not in the repo); export JSON backups regularly
- When filling in data, avoid recording unnecessary personal data (names, phone numbers, ID numbers, home addresses); de-identify interview content
- Binds localhost only, no login authentication; add your own reverse proxy and authentication for external service
- The header agency logo has been removed; this repo contains no agency logo, and the MIT license does not extend to any trademark

### License

MIT License, Copyright (c) 2026 HHHuang

### Memory allocator

The global allocator is [mimalloc](https://github.com/microsoft/mimalloc) (feature `mimalloc`, enabled by default); build with `cargo build --release --no-default-features` to return to the system allocator. For small services, setting the environment variable `MIMALLOC_ARENA_EAGER_COMMIT=0` is recommended to reduce idle RSS.

## AI Agent / Skill / MCP

**繁體中文：** 本 repo 附 [SKILL.md](SKILL.md)（供 AI agent 判斷何時使用本工具、
如何啟動與呼叫）、[docs/API.md](docs/API.md)（依實際路由盤點的 HTTP API）與
[mcp/README.md](mcp/README.md)（**未內建 MCP server**，僅提供建議 tool 映射與
HTTP-to-MCP wrapper 設定範例）。服務預設綁定 `127.0.0.1:8896`、無登入驗證，
請勿直接暴露到區域網路或網際網路；寫入/刪除類操作應先經使用者確認。

**English:** This repo includes [SKILL.md](SKILL.md) (when an AI agent should
use this tool, how to start and call it), [docs/API.md](docs/API.md) (the
HTTP API as inventoried from the actual routes), and
[mcp/README.md](mcp/README.md) (**no MCP server is bundled** — only a
suggested tool mapping and an HTTP-to-MCP wrapper configuration example).
The service binds `127.0.0.1:8896` by default with no login authentication;
do not expose it directly to a LAN or the internet, and confirm with the user
before any write/delete operation.

<!-- related-projects -->
## 相關專案 / Related projects

- 台灣水資源開放系列入口 / Taiwan Water Open Series portal: https://github.com/thorughbred78ai-svg/taiwan-water-open-series
- 全部公開專案 / All public projects: https://github.com/thorughbred78ai-svg?tab=repositories
- 創作者 / Creator: HHHuang（MIT License）

---

## Offline behaviour / 離線行為

- 繁體中文：核心計算與內嵌資料皆在本機執行，不抓取上游即時資料，斷網可正常使用；結果僅依使用者輸入與內嵌參數，仍須專業覆核。
- English: Core computation and embedded data run locally with no upstream realtime fetch, so it works offline; results depend only on user input and embedded parameters and still need professional review.

## Batch A flagship parity / 旗艦比照改版 (2026-12-31, unreleased / 未發布)

- 日夜主題：Primer 色票 + Linear 字體/圓角/陰影，右下角切換鈕（附加 CSS/JS，
  不改原版面結構與操作），localStorage `hhhuang-theme`，預設跟隨系統。
  Day/night Primer+Linear theme via additive CSS/JS; original layout/operations unchanged.
- 六語 UI（部分翻譯）：繁體中文/English/日本語/한국어/Français/Deutsch，
  僅 AI 狀態卡與主要文案；未譯內容維持繁中/英文並如實標示。README 另有
  ja/ko/fr/de 摘要存根（非全文）。Six-language UI is partial, labelled honestly.
- 本機 AI 狀態卡：`GET /api/ai/status`、`POST /api/ai/start|stop`（僅切換本服務
  AI 閘門，不啟停共用 Ollama）；負載/溫度自動降載（≥85°C 小模型、≥90°C 延後
  推論且不升級雲端）；讀不到負載/溫度 = `cannot_judge`，不代表閒置/安全。
  AI 輸出需專家最終判斷，不取代專業判斷。
- 證據/PMTiles 標示：`GET /api/evidence` 公布證據類別（observed/satellite/
  model/registry/statistics/cannot_judge）；本套為 GIS 相關，PMTiles 單檔圖磚尚未整合，明示 cannot_judge 不假造，既有圖層維持原狀。
- 離線行為：本機服務（127.0.0.1:8896）可離線啟動；CDN/圖磚/上游即時資料
  需連網，斷網時可能空白、缺漏或過期，不得視為即時或安全結論
  （cannot_judge ≠ 安全）。未提供 service worker（除非本套另有說明）。
  Offline: local service starts offline; CDN/tiles/upstream data need connectivity.
- 截圖：docs/screenshot.png 存在，但為改版前擷取、本批未重拍，日夜主題外觀以實機為準（缺口如實）。
- 授權/作者：MIT · HHHuang。無密鑰、無個資；金鑰一律由使用者本機填入。


Dual-licensed under MIT OR Apache-2.0; see `LICENSE` and `LICENSE-APACHE`. 本專案採 MIT OR Apache-2.0 雙授權。
