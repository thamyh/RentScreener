# 看房快篩（Rent Screener）

> 看完房當場輸入，立刻知道這間該不該再考慮，以及為什麼。

**狀態：Design Only（尚未實作）**｜網際服務軟體工程 W02–W07 個人作業

---

## 使用者與問題

在校外租屋的大學生，在找房季常常一週內看 5–10 間房。每間的租金、通勤時間、能不能開伙、有沒有對外窗，散落在手機備忘錄和照片裡。最後要自己一項一項對照「哪間超預算、哪間不能開伙」，容易漏看，也很難說清楚為什麼最後選這間。

## 主要使用情境

小安要找下學期的房子：預算每月 7,000 元以內、通勤 20 分鐘內、一定要能開伙，另外很在意有沒有對外窗。一週內看了 5 間房，每看完一間就用手機輸入資料，回家後打開比較結果，決定要回頭再看哪幾間。

## 系統亮點

| 亮點 | 原本的做法 | 使用本系統後 |
|---|---|---|
| **淘汰原因講得出來** | 自己逐間對照預算、通勤、開伙 | 不符必要條件的房子直接標為「淘汰」，並逐項列出原因，例如「月租金 8,500 超過上限 7,000」 |
| **只差一項不會被埋沒** | 差一點的房子和完全不合的混在一起 | 只違反一項必要條件的房子標示「只差一項」，讓使用者判斷要不要放寬條件 |
| **依自己的在意程度排序** | 憑印象比較 | 對外窗、陽台、洗衣機可各設權重 1–3，可考慮的房子依加權分數排名 |
| **改條件立刻重算** | 改了預算要重新對照一次 | 比較結果不儲存，每次查詢都依當下的條件重新計算 |

## 核心使用流程

1. 建立一份比較清單，設定必要條件（可留空代表不限）和加分項目的權重，並保存系統給的清單連結。
2. 每看完一間房，輸入月租金、通勤時間、可否開伙和三項設施。
3. 打開比較結果：看到「可考慮」房子的排名，以及每間被淘汰的原因。
4. 發現 B 雅房被標示「只差一項：不可開伙」，決定把「必須可開伙」改成不限。
5. 再查一次比較結果，B 雅房進入排名，決定要回頭再看哪幾間。

> 不需要登入：清單連結（內含清單編號 profileId）就是存取方式。拿到連結的人都能查看和修改這份清單，所以連結要自己保管。

## 本次不做什麼（Out of Scope）

- 帳號登入、權限、把清單分享給室友
- 自動計算通勤時間（地圖 API）、爬取或串接租屋網站
- 照片上傳、地圖顯示
- 聯絡房東、預約看房、簽約與付款
- 真實地址與房東個資（全部使用模擬資料）
- 自訂新的條件種類（條件固定為 3 項必要條件、3 項加分項目）

## 系統情境（Client–Server）

```mermaid
flowchart LR
    C["瀏覽器／手機網頁<br/>(Client)"] -- "HTTP + JSON" --> S["看房快篩 API<br/>(Server)"]
    S --> D[("資料儲存")]
```

前端以 HTTP 呼叫本系統的 RESTful API，資料以 JSON 交換。本次只設計 API 與資料模型，不設計前端畫面。

## 設計規模

- 1 條主要流程、2 個 Entity（SearchProfile 比較清單、Listing 房屋）、7 個 API Operations。
- 規範建議 2–4 個 API Operations。多出的「修改房屋」「刪除房屋」用來修正輸入錯誤，「查詢單一房屋」讓修改前能讀取該間的完整資料；取捨理由見 [05-ai-collaboration.md](docs/05-ai-collaboration.md) 第 3 輪和第 5 輪。

## 文件與閱讀順序

| 順序 | 文件 | 內容 | 狀態 |
|---|---|---|---|
| 1 | [README.md](README.md) | 題目入口、亮點、核心流程 | 初稿 |
| 2 | [docs/01-requirements.md](docs/01-requirements.md) | Problem、User、Scenario、Scope、FR、Business Rules、Acceptance Criteria | 初稿 |
| 3 | [docs/02-api-design.md](docs/02-api-design.md) | Resources、Paths、Methods、Status Codes、FR–API 對應 | 初稿 |
| 4 | [docs/03-openapi.yaml](docs/03-openapi.yaml) | OpenAPI 3.1.0 契約 | 初稿 |
| 5 | [docs/04-architecture-data-model.md](docs/04-architecture-data-model.md) | Router／Service／Repository、Request Flow、Entity、Traceability | 初稿 |
| 6 | [docs/05-ai-collaboration.md](docs/05-ai-collaboration.md) | 與 AI 協作的過程與修正紀錄 | 進行中 |

## Repository 結構

```text
.
├── README.md
└── docs/
    ├── 01-requirements.md
    ├── 02-api-design.md
    ├── 03-openapi.yaml
    ├── 04-architecture-data-model.md
    └── 05-ai-collaboration.md
```
