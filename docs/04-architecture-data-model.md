# 04 Architecture & Data Model｜看房快篩

> 狀態：初稿（Design Only）｜對應課程 W07｜[回到 README](../README.md)｜上一份：[03-openapi.yaml](03-openapi.yaml)

## 1. 架構總覽

系統分成 Router、Service、Repository 三層，每一層只和下一層溝通。程式語言和框架在實作時再決定；本文件只規定各層的責任和介面。

```mermaid
flowchart TB
    Client["Client（瀏覽器／手機網頁）"]
    subgraph RL["Router 層"]
        R1["SearchProfileRouter"]
        R2["ListingRouter"]
        R3["ComparisonRouter"]
        EH["ErrorHandler"]
    end
    subgraph SL["Service 層"]
        S1["SearchProfileService"]
        S2["ListingService"]
        S3["ComparisonService"]
    end
    subgraph PL["Repository 層"]
        P1["SearchProfileRepository"]
        P2["ListingRepository"]
    end
    DB[("資料儲存")]

    Client -- "HTTP + JSON" --> RL
    R1 --> S1
    R2 --> S2
    R3 --> S3
    S1 --> P1
    S2 --> P1
    S2 --> P2
    S3 --> P1
    S3 --> P2
    P1 --> DB
    P2 --> DB
```

`ListingService` 和 `ComparisonService` 也會用到 `SearchProfileRepository`，因為它們都要先確認比較清單存在。

## 2. 各層職責

| 層 | 負責 | 不負責 |
|---|---|---|
| **Router** | 定義路徑和 HTTP Method；依 [03-openapi.yaml](03-openapi.yaml) 的 schema 驗證 Request（型別、必填、範圍、未知欄位、空的 PATCH）；檢查 ID 格式；呼叫 Service；把結果轉成狀態碼和 JSON（201 加上 `Location`、204 沒有 body）；由 `ErrorHandler` 把 Domain Error 轉成 HTTP 錯誤 | 業務規則、存取資料 |
| **Service** | 業務規則：確認清單存在、房屋屬於這份清單（BR-15）；套用 Merge Patch；產生 `id` 和時間戳；淘汰判定、加分、排序（BR-03 ～ BR-10）；產生淘汰原因的文字 | HTTP 狀態碼、資料怎麼儲存 |
| **Repository** | 讀寫 SearchProfile 和 Listing；在「巢狀的領域物件」（和 API 相同的形狀）與「扁平的 Entity 欄位」之間轉換（見第 6 節） | 業務判斷、HTTP |

### 2.1 元件與方法

| 元件 | 方法 | 對應 API |
|---|---|---|
| SearchProfileRouter | `POST /search-profiles`、`PATCH /search-profiles/{profileId}` | API-1、API-2 |
| ListingRouter | `POST …/listings`、`GET …/listings/{listingId}`、`PATCH …/listings/{listingId}`、`DELETE …/listings/{listingId}` | API-3 ～ API-5、API-7 |
| ComparisonRouter | `GET …/comparison` | API-6 |
| SearchProfileService | `createProfile(input)`、`updateProfile(profileId, patch)` | API-1、API-2 |
| ListingService | `createListing(profileId, input)`、`getListing(profileId, listingId)`、`updateListing(profileId, listingId, patch)`、`deleteListing(profileId, listingId)` | API-3 ～ API-5、API-7 |
| ComparisonService | `getComparison(profileId)`；內部步驟 `evaluateMustHave`、`scoreBonuses`、`sortEligible`、`sortEliminated` | API-6 |
| SearchProfileRepository | `create(profile)`、`findById(id)`、`update(profile)` | — |
| ListingRepository | `create(listing)`、`findByIdAndProfileId(id, profileId)`、`findAllByProfileId(profileId)`、`update(listing)`、`delete(id)` | — |

`ComparisonService` 的四個內部步驟只依賴傳入的資料，不讀寫資料庫，所以可以直接用 01 第 3 節的情境資料驗證。

### 2.2 Business Rules 放在哪裡

| Business Rule | 負責的元件 |
|---|---|
| BR-01、BR-06：條件與加分項目固定 | OpenAPI schema（Router 驗證）、Entity 的固定欄位 |
| BR-02：留空代表不限 | `ComparisonService.evaluateMustHave` 略過 `null`／`false` 的條件；`SearchProfileService.updateProfile` 把 `null` 寫入 |
| BR-03、BR-04、BR-05：判定、原因、只差一項 | `ComparisonService.evaluateMustHave` |
| BR-07：加分 | `ComparisonService.scoreBonuses` |
| BR-08、BR-09：排序 | `ComparisonService.sortEligible`、`sortEliminated` |
| BR-10：比較結果不儲存 | `ComparisonService` 只讀取、不寫入 Repository |
| BR-11 ～ BR-13：欄位限制 | Router（schema 驗證）、Entity 欄位限制 |
| BR-14：不輸入門牌和房東資料 | 給使用者的輸入說明（將來由前端提示）；系統不檢查內容，只限制 `location`、`note` 的長度 |
| BR-15：房屋只屬於一份清單 | `ListingService` 先用 `SearchProfileRepository.findById` 確認清單存在（不存在回 `PROFILE_NOT_FOUND`），再用 `ListingRepository.findByIdAndProfileId` 查房屋（查不到回 `LISTING_NOT_FOUND`） |

## 3. Request Flow：取得比較結果（API-6）★

選這條 API 說明，因為它是系統亮點，而且會經過三層的所有主要元件。

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as ComparisonRouter
    participant S as ComparisonService
    participant PR as SearchProfileRepository
    participant LR as ListingRepository

    C->>R: GET /api/v1/search-profiles/{profileId}/comparison
    R->>R: 檢查 profileId 是否為 UUID 格式
    alt 格式錯誤
        R-->>C: 404 PROFILE_NOT_FOUND
    end
    R->>S: getComparison(profileId)
    S->>PR: findById(profileId)
    alt 清單不存在
        PR-->>S: 查無資料
        S-->>R: ProfileNotFoundError
        R-->>C: 404 PROFILE_NOT_FOUND
    end
    PR-->>S: SearchProfile
    S->>LR: findAllByProfileId(profileId)
    LR-->>S: 多筆 Listing
    S->>S: 每間房屋 evaluateMustHave 與 scoreBonuses
    S->>S: 分成 eligible 與 eliminated，排序並給名次
    S-->>R: Comparison
    R-->>C: 200 OK，回傳 Comparison JSON
```

### 步驟說明（以 01 第 3 節的情境為例）

1. **Router**：收到 `GET /api/v1/search-profiles/7c9e6679-…/comparison`，確認 `profileId` 是 UUID 格式，呼叫 `ComparisonService.getComparison`。
2. **Service → Repository**：`SearchProfileRepository.findById` 取得小安的條件：月租金上限 7,000、通勤上限 20、必須可開伙、權重對外窗 3／陽台 1／洗衣機 2。找不到就丟出 `ProfileNotFoundError`。
3. **Service → Repository**：`ListingRepository.findAllByProfileId` 取得 A ～ E 五間房。
4. **evaluateMustHave**（BR-02 ～ BR-05）：逐間檢查已設定的條件。B 雅房只有「不可開伙」未通過，所以 `nearMiss = true`；C 套房月租金和通勤 2 項未通過。
5. **scoreBonuses**（BR-06、BR-07）：A 套房有對外窗（3）和洗衣機（2），得 5 分；淘汰的 B 雅房也計算，得 6 分。
6. **sortEligible／sortEliminated**（BR-08、BR-09）：可考慮的依 A（5）、D（4）、E（2）排序並給名次；淘汰的依未通過條件數排序，B 在 C 前。
7. **Service → Router**：回傳組好的 `Comparison` 物件，不寫入任何資料（BR-10）。
8. **Router → Client**：回 `200 OK`，body 和 [03-openapi.yaml](03-openapi.yaml) 的 `ComparisonScenario` 範例相同。

### 錯誤在哪一層處理

| 錯誤 | 發現的層 | Domain Error | HTTP | `code` |
|---|---|---|---|---|
| Request 不符合 schema（缺欄位、超出範圍、未知欄位、空的 PATCH） | Router | — | 400 | `VALIDATION_ERROR` |
| `profileId`／`listingId` 不是 UUID 格式 | Router | — | 404 | `PROFILE_NOT_FOUND`／`LISTING_NOT_FOUND` |
| 比較清單不存在 | Service | `ProfileNotFoundError` | 404 | `PROFILE_NOT_FOUND` |
| 房屋不存在或不屬於這份清單 | Service | `ListingNotFoundError` | 404 | `LISTING_NOT_FOUND` |
| 其他未預期的錯誤 | 任何一層 | — | 500 | `INTERNAL_ERROR` |

Service 只丟出 Domain Error，不知道 HTTP 狀態碼；由 Router 層的 `ErrorHandler` 統一轉換。

## 4. Data Model

### 4.1 ER Diagram

```mermaid
erDiagram
    SearchProfile ||--o{ Listing : contains
    SearchProfile {
        uuid id PK
        string name "1-30 字"
        int max_monthly_rent "nullable, 1-100000"
        int max_commute_minutes "nullable, 1-180"
        boolean must_allow_cooking "default false"
        int weight_exterior_window "nullable, 1-3"
        int weight_balcony "nullable, 1-3"
        int weight_washing_machine "nullable, 1-3"
        datetime created_at
        datetime updated_at
    }
    Listing {
        uuid id PK
        uuid profile_id FK
        string name "1-30 字"
        int monthly_rent "1-100000"
        int commute_minutes "1-180"
        boolean allows_cooking
        boolean has_exterior_window
        boolean has_balcony
        boolean has_washing_machine
        string location "nullable, max 50"
        date viewed_on "nullable"
        string note "nullable, max 200"
        datetime created_at
        datetime updated_at
    }
```

### 4.2 Entity：SearchProfile（比較清單）

| 屬性 | 型別 | 必填 | 限制 | 說明 | 來源規則 |
|---|---|:---:|---|---|---|
| `id` | UUID | ✓ | **PK** | Service 產生 | — |
| `name` | string | ✓ | 1–30 字，不可只有空白 | 清單名稱 | BR-11 |
| `max_monthly_rent` | integer | | 1–100,000 | NULL 代表不限 | BR-02、BR-11 |
| `max_commute_minutes` | integer | | 1–180 | NULL 代表不限 | BR-02、BR-11 |
| `must_allow_cooking` | boolean | ✓ | 預設 false | false 代表不限 | BR-02 |
| `weight_exterior_window` | integer | | 1–3 | NULL 代表不計分 | BR-06 |
| `weight_balcony` | integer | | 1–3 | NULL 代表不計分 | BR-06 |
| `weight_washing_machine` | integer | | 1–3 | NULL 代表不計分 | BR-06 |
| `created_at` | datetime | ✓ | | 建立時間 | — |
| `updated_at` | datetime | ✓ | | 最後修改時間 | — |

### 4.3 Entity：Listing（房屋）

| 屬性 | 型別 | 必填 | 限制 | 說明 | 來源規則 |
|---|---|:---:|---|---|---|
| `id` | UUID | ✓ | **PK** | Service 產生 | — |
| `profile_id` | UUID | ✓ | **FK → SearchProfile.id** | 所屬清單 | BR-15 |
| `name` | string | ✓ | 1–30 字，不可只有空白 | 房屋名稱 | BR-12 |
| `monthly_rent` | integer | ✓ | 1–100,000 | 月租金（含管理費） | BR-13 |
| `commute_minutes` | integer | ✓ | 1–180 | 單程通勤分鐘數 | BR-13 |
| `allows_cooking` | boolean | ✓ | | 可否開伙 | BR-12 |
| `has_exterior_window` | boolean | ✓ | | 有對外窗 | BR-12 |
| `has_balcony` | boolean | ✓ | | 有陽台 | BR-12 |
| `has_washing_machine` | boolean | ✓ | | 有洗衣機 | BR-12 |
| `location` | string | | 最多 50 字 | 只到路段或區域 | BR-14 |
| `viewed_on` | date | | | 看房日期 | — |
| `note` | string | | 最多 200 字 | 備註 | — |
| `created_at` | datetime | ✓ | | 新增時間；同分排序的最後依據 | BR-08 |
| `updated_at` | datetime | ✓ | | 最後修改時間 | — |

### 4.4 Relationship

| 關係 | 說明 |
|---|---|
| SearchProfile **1 ── 0..*** Listing | 一份比較清單可以有 0 到多間房屋；每間房屋只屬於一份清單（BR-15），以 `Listing.profile_id` 參照 `SearchProfile.id`。 |
| 索引 | `Listing(profile_id)`：取得比較結果時要讀出一份清單的所有房屋。 |
| 刪除 | 刪除房屋是永久刪除（BR-15）。本次範圍不提供刪除比較清單的 API；如果未來新增，需要連帶刪除底下的房屋。 |

### 4.5 Comparison 不是 Entity

比較結果每次查詢時由 `ComparisonService` 依 SearchProfile 和 Listing 即時算出（BR-10），**不建立資料表**。這樣條件或房屋一改，下一次查詢就自動反映，不需要處理「快取的結果過期」的問題。房屋數量是一份清單幾間到十幾間，每次重新計算的成本很低。

## 5. 資料模型的設計決策

| # | 決策 | 理由 |
|---|---|---|
| M-1 | 必要條件和加分權重直接作為 SearchProfile 的欄位，不另建「條件」資料表 | 條件種類固定（BR-01、BR-06），而且自訂條件是 Out of Scope。另建條件表會讓設計往規則引擎發展，超出題目範圍。 |
| M-2 | 三項設施作為 Listing 的三個 boolean 欄位 | 和 M-1 相同；欄位名稱和權重欄位一一對應（`has_balcony` ↔ `weight_balcony`）。 |
| M-3 | API 用巢狀物件，Entity 用扁平欄位，由 Repository 轉換 | API 的 `mustHave`、`bonusWeights`、`features` 分組讓 Client 好讀；資料儲存用扁平欄位比較單純。轉換集中在 Repository，Service 和 Router 都只看到巢狀的形狀。 |
| M-4 | `id` 和時間戳由 Service 產生，不交給資料庫預設值 | 同分排序的最後依據是 `created_at`（BR-08），由 Service 產生比較容易在測試中控制。 |
| M-5 | 查詢、修改、刪除房屋時先查清單，再用 `id` 和 `profile_id` 一起查房屋 | 第一步分辨出「清單不存在」（`PROFILE_NOT_FOUND`），和 02、03 的錯誤碼一致。第二步用一次查詢同時確認房屋「存在」和「屬於這份清單」（BR-15）；兩種情況都回 `LISTING_NOT_FOUND`，不透露其他清單的房屋是否存在。 |

## 6. 欄位對照：OpenAPI ↔ Entity

| OpenAPI 欄位 | Entity 屬性 |
|---|---|
| `SearchProfile.id` | `SearchProfile.id`（PK） |
| `SearchProfile.name` | `SearchProfile.name` |
| `mustHave.maxMonthlyRent` | `SearchProfile.max_monthly_rent` |
| `mustHave.maxCommuteMinutes` | `SearchProfile.max_commute_minutes` |
| `mustHave.mustAllowCooking` | `SearchProfile.must_allow_cooking` |
| `bonusWeights.exteriorWindow`／`balcony`／`washingMachine` | `SearchProfile.weight_exterior_window`／`weight_balcony`／`weight_washing_machine` |
| `Listing.id` | `Listing.id`（PK） |
| `Listing.profileId` | `Listing.profile_id`（FK） |
| `Listing.name`／`monthlyRent`／`commuteMinutes`／`allowsCooking` | `Listing.name`／`monthly_rent`／`commute_minutes`／`allows_cooking` |
| `features.exteriorWindow`／`balcony`／`washingMachine` | `Listing.has_exterior_window`／`has_balcony`／`has_washing_machine` |
| `Listing.location`／`viewedOn`／`note` | `Listing.location`／`viewed_on`／`note` |
| `createdAt`／`updatedAt`（兩個 Entity 都有） | `created_at`／`updated_at` |
| `Comparison.profileName` | 計算時讀取 `SearchProfile.name` |
| `Comparison` 的其他欄位 | 不儲存，由 ComparisonService 計算（4.5） |

## 7. Traceability

### 7.1 追蹤範例：只差一項（FR-05、AC-05-3）

以「B 雅房被標示只差一項，原因是不可開伙」為例，從需求一路追到資料：

| 層次 | 內容 |
|---|---|
| **FR** | FR-05 淘汰判定與原因；AC-05-3：B 雅房標示「只差一項」，原因為「不可開伙」 |
| **API** | API-6 `GET /search-profiles/{profileId}/comparison` → 200 |
| **OpenAPI Schema** | `Comparison.eliminated[]` → `EliminatedItem.nearMiss`、`EliminatedItem.failedConditions[]` → `FailedCondition`（`condition` 使用 `MustHaveCondition` enum 的 `mustAllowCooking`） |
| **Component** | `ComparisonRouter` → `ComparisonService.getComparison` → `evaluateMustHave` 回傳 1 項未通過條件，因此 `nearMiss = true`；資料來自 `SearchProfileRepository.findById` 和 `ListingRepository.findAllByProfileId` |
| **Entity** | `SearchProfile.must_allow_cooking = true`、`Listing(B 雅房).allows_cooking = false` |

### 7.2 全部 FR 的追蹤表

| FR | API | OpenAPI Schema | Component | Entity |
|---|---|---|---|---|
| FR-01 建立比較清單 | API-1 `POST /search-profiles` | `SearchProfileCreate` → `SearchProfile` | SearchProfileRouter → `SearchProfileService.createProfile` → `SearchProfileRepository.create` | SearchProfile |
| FR-02 調整比較條件 | API-2 `PATCH /search-profiles/{profileId}` | `SearchProfilePatch` → `SearchProfile` | SearchProfileRouter → `SearchProfileService.updateProfile` → `SearchProfileRepository.findById`、`update` | SearchProfile |
| FR-03 新增房屋 | API-3 `POST …/listings` | `ListingCreate` → `Listing` | ListingRouter → `ListingService.createListing` → `SearchProfileRepository.findById`、`ListingRepository.create` | SearchProfile、Listing |
| FR-04 查看、修改與刪除房屋 | API-7 `GET …/listings/{listingId}`、API-4 `PATCH …/listings/{listingId}`、API-5 `DELETE …/listings/{listingId}` | 查詢回 `Listing`；`ListingPatch` → `Listing`；刪除回 204 | ListingRouter → `ListingService.getListing`、`updateListing`、`deleteListing` → `SearchProfileRepository.findById`、`ListingRepository.findByIdAndProfileId`、`update`、`delete` | SearchProfile、Listing |
| FR-05 淘汰判定與原因 ★ | API-6 `GET …/comparison` | `Comparison`、`EliminatedItem`、`FailedCondition`、`MustHaveCondition` | ComparisonRouter → `ComparisonService.getComparison` → `evaluateMustHave`、`sortEliminated` | SearchProfile（`max_*`、`must_allow_cooking`）、Listing（`monthly_rent`、`commute_minutes`、`allows_cooking`） |
| FR-06 加權排名 ★ | API-6 `GET …/comparison` | `Comparison`、`EligibleItem`、`MatchedBonus`、`Score`、`BonusFeature` | ComparisonRouter → `ComparisonService.getComparison` → `scoreBonuses`、`sortEligible` | SearchProfile（`weight_*`）、Listing（`has_*`） |

## 8. 給未來實作的注意事項

以下是依現有文件實作時容易出錯、需要特別交代給 AI 或自己注意的地方：

1. **PATCH 要分得出「沒有這個欄位」和「欄位是 null」**：前者代表不變，後者代表把數值上限或權重清除為不限（BR-02）。很多框架解析 JSON 時會把兩者都變成空值，Router 傳給 Service 時必須保留這個差別。「必須可開伙」不接受 `null`，改回不限要用 `false`。
2. **ID 格式錯誤要回 404**：一般的 OpenAPI 驗證工具遇到 path 參數格式錯誤通常回 400。這裡要在 Router 自行檢查 UUID 格式，再回 404（02 第 6 節）。
3. **排序條件要完整**：BR-08 的四層排序（加分、月租金、通勤、新增時間）全部都要實作，否則同分時順序不固定，AC-06-2 會時好時壞。
4. **淘汰原因的數字格式**：訊息中的金額要加千分位，例如「8,500」，才會和 AC-05-2 的文字一致。
