---
name: taoyuan-rain-survey
description: 桃園市豪雨災害調查團平台（Rust axum 本機服務）。當使用者要建立豪雨事件、紀錄災害點、做災害原因判定/建議對策/六大調查分析、匯出匯入調查 JSON 或列印調查報告時使用。Taoyuan heavy-rain disaster survey platform; use for rain events, disaster-point records, cause/countermeasure analysis, and survey report export.
---

# 桃園市豪雨災害調查團平台 / Taoyuan Heavy-Rain Disaster Survey Platform

創作者 / Creator: HHHuang · MIT License · 預設埠 / Default port: `8896`

## 用途 / Purpose

豪雨災害事件與災害點現地調查系統：工作儀表板統計、豪雨事件建立、災害點
紀錄（行政區、淹水區別、座標、深度/面積/受災人口等）、災害原因判定、建議
對策、六大調查分析柱、JSON 匯出/匯入與列印調查報告。Rust axum 單一服務，
前端內嵌 binary，狀態以 JSON 持久化於本機 `data/state.json`。
本平台為輔助紀錄工具，原因判定與分析結論屬初步意見，須經主管機關專業人員
現地會勘與正式審查，始得作為官方結論。

## 安裝與啟動 / Install & run

Release binary（Linux x86_64，v1.0.0）：

```sh
curl -LO https://github.com/thorughbred78ai-svg/taoyuan-rain-survey/releases/download/v1.0.0/taoyuan-rain-survey-v1.0.0-linux-x86_64.tar.gz
tar xzf taoyuan-rain-survey-v1.0.0-linux-x86_64.tar.gz
cd taoyuan-rain-survey-v1.0.0-linux-x86_64 && ./taoyuan-rain-survey
# 開啟 http://127.0.0.1:8896
```

或由原始碼：`git clone https://github.com/thorughbred78ai-svg/taoyuan-rain-survey.git && cd taoyuan-rain-survey && cargo run --release`。

環境變數：`BIND_ADDR`（預設 `127.0.0.1:8896`）、`DATA_DIR`（預設 `data`）、
`IDLE_TIMEOUT_SECS`（預設 600，閒置自動退出；`0` 停用）。支援 systemd
socket activation（見 repo `systemd/`），首次連線喚醒。

## API 端點 / Endpoints

完整說明見 [docs/API.md](docs/API.md)。後端只有整份狀態的讀寫，沒有逐筆
事件/災害點 CRUD——agent 修改資料時須先 GET 整份狀態、保留未知欄位、合併
後再 PUT 整份寫回。

| 方法 | 路徑 | 說明 |
|---|---|---|
| GET | `/` | 內嵌前端頁面 |
| GET | `/api/health` | `{"status":"ok","service":"taoyuan-rain-survey"}` |
| GET | `/api/state` | 整份狀態 JSON；尚無資料回 `404` |
| PUT | `/api/state` | 整份寫入（須含 `events`、`points` 陣列，上限 10MB） |
| DELETE | `/api/state` | 清除狀態檔 |

```sh
curl http://127.0.0.1:8896/api/health
curl http://127.0.0.1:8896/api/state
# 警告：以下會以空狀態覆蓋現有資料，執行前必須先備份並經使用者確認
curl -X PUT -H 'Content-Type: application/json' \
  -d '{"events":[],"points":[]}' http://127.0.0.1:8896/api/state
curl -X DELETE http://127.0.0.1:8896/api/state
```

## 輸入與輸出 / Inputs & outputs

- 輸入：瀏覽器表單，或整份狀態 JSON（`events`/`points` 陣列為必要結構，
  其餘欄位由前端定義）。
- 輸出：儀表板統計、列印調查報告、JSON 匯出檔；狀態存 `data/state.json`
  （原子寫入），瀏覽器 localStorage 另有同步備份。

## 限制與安全 / Limits & safety

- 綁定 `127.0.0.1`、**無登入驗證**；切勿改綁對外位址或直接暴露到區域
  網路/網際網路，對外服務須自加反向代理與驗證。
- PUT 為整份覆蓋、DELETE 為清除：執行前**必須先取得使用者明確確認**，
  並先 GET 備份現有狀態。單筆上限 10MB。
- 調查紀錄避免記載不必要個資（姓名、電話、身分證字號、住址），訪談內容
  應去識別化；呈現資料時遮罩個資。

## English summary

Local Rust/axum platform for Taoyuan heavy-rain disaster surveys (events,
disaster points, cause determination, countermeasures, six-pillar analysis,
JSON import/export, printable reports) on `127.0.0.1:8896`. A v1.0.0 Linux
x86_64 release binary is available, or build with `cargo run --release`.
The backend API is whole-state only (`GET/PUT/DELETE /api/state`, requiring
`events` and `points` arrays) — fetch, merge preserving unknown fields, then
write back. Loopback-only with no login; confirm and back up before any
overwrite or delete. Findings are preliminary and require official review.
