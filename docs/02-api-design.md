# 02 RESTful API Design｜看房快篩

> 狀態：初稿（Design Only）｜對應課程 W04｜[回到 README](../README.md)｜上一份：[01-requirements.md](01-requirements.md)

## 1. 從需求找出 Resources

| Resource | 對應名詞（01 第 5 節） | 來源需求 | 性質 |
|---|---|---|---|
| `search-profiles` | 比較清單 SearchProfile | FR-01、FR-02 | 儲存的資源 |
| `listings` | 房屋 Listing | FR-03、FR-04 | 儲存的資源，屬於某一份比較清單（BR-15） |
| `comparison` | 比較結果 Comparison | FR-05、FR-06 | **計算出來的唯讀資源**，不儲存（BR-10） |

### Resource 結構

```text
/api/v1
└── /search-profiles                              POST
    └── /{profileId}                              PATCH
        ├── /listings                             POST
        │   └── /{listingId}                      GET, PATCH, DELETE
        └── /comparison                           GET
```

## 2. API 總覽

| # | Method | Path | 用途 | 成功 | 失敗 | FR |
|---|---|---|---|---|---|---|
| 1 | POST | `/search-profiles` | 建立比較清單 | 201 | 400 | FR-01 |
| 2 | PATCH | `/search-profiles/{profileId}` | 調整比較條件 | 200 | 400、404 | FR-02 |
| 3 | POST | `/search-profiles/{profileId}/listings` | 新增房屋 | 201 | 400、404 | FR-03 |
| 4 | PATCH | `/search-profiles/{profileId}/listings/{listingId}` | 修改房屋 | 200 | 400、404 | FR-04 |
| 5 | DELETE | `/search-profiles/{profileId}/listings/{listingId}` | 刪除房屋 | 204 | 404 | FR-04 |
| 6 | GET | `/search-profiles/{profileId}/comparison` | 取得比較結果 ★ | 200 | 404 | FR-05、FR-06 |
| 7 | GET | `/search-profiles/{profileId}/listings/{listingId}` | 查詢單一房屋 | 200 | 404 | FR-04 |

- Base URL：`/api/v1`
- 資料格式：Request 和 Response 都是 `application/json`（204 沒有 body）
- 欄位命名：camelCase
- ID：UUID 字串，由 Server 產生

## 3. 設計決策

| # | 決策 | 理由 |
|---|---|---|
| D-1 | `listings` 放在 `search-profiles/{profileId}` 底下 | 每間房屋只屬於一份清單（BR-15）。Path 表達擁有關係；房屋不屬於這份清單時回 404。 |
| D-2 | 比較結果用名詞 `comparison` 搭配 GET，不用 `POST /compare` | 比較結果是依當下資料算出的唯讀資源（BR-10），查詢不改變任何資料，符合 GET 的安全與冪等特性。Path 用名詞，動作由 HTTP Method 表達。 |
| D-3 | 修改用 PATCH，採 JSON Merge Patch 語意（RFC 7396） | 使用者通常只改一兩個欄位。**沒有出現的欄位不變；數值上限和權重填 `null` 代表清除**，對應 BR-02「已設定的條件可以再清除為不限」。「必須可開伙」是 boolean，用 `false` 改回不限，填 `null` 回 400；`mustHave`、`bonusWeights` 整個物件也不可為 `null`。 |
| D-4 | 房屋的 `features` 和清單的 `bonusWeights` 使用同一組 key | `exteriorWindow`、`balcony`、`washingMachine` 在兩邊一一對應，計算加分時直接比對，也避免文件之間名稱不一致。 |
| D-5 | 必要條件和房屋欄位成對命名 | `maxMonthlyRent` ↔ `monthlyRent`、`maxCommuteMinutes` ↔ `commuteMinutes`、`mustAllowCooking` ↔ `allowsCooking`，看名稱就知道哪個條件檢查哪個欄位。 |
| D-6 | 不提供「列出所有比較清單」 | 沒有登入（Out of Scope），列出全部清單會讓任何人看到別人的資料。使用者自行保存清單的 `profileId`（例如存成書籤連結）。 |
| D-7 | 提供「查詢單一房屋」（API-7），不提供「查詢單一清單」 | 修改房屋前，前端需要讀取那一間的完整資料，不必為了一間房屋取回整份比較結果，所以加上 API-7。清單名稱（`profileName`）和目前的條件已經包含在比較結果裡，所以不另外提供查詢單一清單。API 共 7 條。 |
| D-8 | 欄位驗證錯誤一律回 400，不使用 409、422 | 本系統沒有狀態衝突的情境；用一個狀態碼搭配 `details` 指出錯誤欄位，前後端都比較單純。 |
| D-9 | 回應一律包含完整欄位，「不限」和「不計分」以 `null` 表示 | 前端不必判斷欄位存不存在；`null` 的意義和 Request 一致（D-3）。 |

## 4. 資料表示法（Representations）

### 4.1 SearchProfile（比較清單）

| 欄位 | 型別 | 說明 | 規則 |
|---|---|---|---|
| `id` | string (uuid) | 清單編號 | Server 產生、唯讀 |
| `name` | string | 清單名稱 | 必填，1–30 字，不可只有空白（BR-11） |
| `mustHave.maxMonthlyRent` | integer \| null | 月租金上限（元） | 1–100,000；`null` = 不限（BR-02、BR-11） |
| `mustHave.maxCommuteMinutes` | integer \| null | 通勤時間上限（分鐘） | 1–180；`null` = 不限（BR-02、BR-11） |
| `mustHave.mustAllowCooking` | boolean | 必須可開伙 | `false` = 不限（BR-02） |
| `bonusWeights.exteriorWindow` | integer \| null | 對外窗權重 | 1–3；`null` = 不計分（BR-06） |
| `bonusWeights.balcony` | integer \| null | 陽台權重 | 1–3；`null` = 不計分（BR-06） |
| `bonusWeights.washingMachine` | integer \| null | 洗衣機權重 | 1–3；`null` = 不計分（BR-06） |
| `createdAt` | string (date-time) | 建立時間 | 唯讀 |
| `updatedAt` | string (date-time) | 最後修改時間 | 唯讀 |

```json
{
  "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "name": "大三下找房",
  "mustHave": {
    "maxMonthlyRent": 7000,
    "maxCommuteMinutes": 20,
    "mustAllowCooking": true
  },
  "bonusWeights": {
    "exteriorWindow": 3,
    "balcony": 1,
    "washingMachine": 2
  },
  "createdAt": "2026-12-15T20:30:00+08:00",
  "updatedAt": "2026-12-15T20:30:00+08:00"
}
```

### 4.2 Listing（房屋）

| 欄位 | 型別 | 說明 | 規則 |
|---|---|---|---|
| `id` | string (uuid) | 房屋編號 | Server 產生、唯讀 |
| `profileId` | string (uuid) | 所屬清單 | 由 Path 決定、唯讀（BR-15） |
| `name` | string | 房屋名稱 | 必填，1–30 字，不可只有空白（BR-12） |
| `monthlyRent` | integer | 月租金（含管理費，不含水電和押金） | 必填，1–100,000（BR-13） |
| `commuteMinutes` | integer | 單程通勤分鐘數（自行估計） | 必填，1–180（BR-13） |
| `allowsCooking` | boolean | 可否開伙 | 必填（BR-12） |
| `features.exteriorWindow` | boolean | 有對外窗 | 必填（BR-12） |
| `features.balcony` | boolean | 有陽台 | 必填（BR-12） |
| `features.washingMachine` | boolean | 有洗衣機 | 必填（BR-12） |
| `location` | string \| null | 地點描述（只到路段或區域） | 選填，最多 50 字；不要輸入門牌和房東資料（BR-14，系統不檢查內容） |
| `viewedOn` | string (date) \| null | 看房日期 | 選填 |
| `note` | string \| null | 備註 | 選填，最多 200 字；不要輸入房東姓名或電話（BR-14，系統不檢查內容） |
| `createdAt` | string (date-time) | 新增時間 | 唯讀；同分排序的最後依據（BR-08） |
| `updatedAt` | string (date-time) | 最後修改時間 | 唯讀 |

```json
{
  "id": "1f6c3a0e-2b4d-4e8f-9a1c-5d7e9b3f000a",
  "profileId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "name": "A 套房",
  "monthlyRent": 6500,
  "commuteMinutes": 15,
  "allowsCooking": true,
  "features": {
    "exteriorWindow": true,
    "balcony": false,
    "washingMachine": true
  },
  "location": "學校後門附近",
  "viewedOn": "2026-12-16",
  "note": "採光好",
  "createdAt": "2026-12-16T19:05:00+08:00",
  "updatedAt": "2026-12-16T19:05:00+08:00"
}
```

### 4.3 Comparison（比較結果）★

| 欄位 | 型別 | 說明 | 規則 |
|---|---|---|---|
| `profileId` | string (uuid) | 清單編號 | |
| `profileName` | string | 清單名稱 | 同 SearchProfile 的 `name`；使用者重開清單連結時用來顯示 |
| `generatedAt` | string (date-time) | 計算時間 | 每次查詢重新計算（BR-10） |
| `mustHave`、`bonusWeights` | object | 這次計算套用的條件 | 同 SearchProfile |
| `eligible[]` | array | 可考慮的房屋 | 依 BR-08 排序 |
| `eligible[].rank` | integer | 名次 | 從 1 開始 |
| `eliminated[]` | array | 淘汰的房屋 | 依 BR-09 排序 |
| `eliminated[].nearMiss` | boolean | 是否「只差一項」 | `failedConditions` 恰好 1 項時為 `true`（BR-05） |
| `eliminated[].failedConditions[]` | array | 未通過的條件 | 至少 1 項（BR-04） |
| `…failedConditions[].condition` | enum | 條件名稱 | `maxMonthlyRent`、`maxCommuteMinutes`、`mustAllowCooking` |
| `…failedConditions[].expected` | integer \| boolean | 設定值 | |
| `…failedConditions[].actual` | integer \| boolean | 房屋實際值 | |
| `…failedConditions[].message` | string | 給使用者看的原因 | 例如「月租金 8,500 超過上限 7,000」 |
| `eligible[]` 和 `eliminated[]` 共同欄位：`listing` | Listing | 房屋完整資料 | 同 4.2 |
| 共同欄位：`score` | integer | 加分 | BR-07；淘汰的房屋也計算 |
| 共同欄位：`matchedBonuses[]` | array | 符合且有設定權重的加分項目 | 每項包含 `feature`（enum）和 `weight` |

範例（[01-requirements.md](01-requirements.md) 第 3 節的情境清單）：

<details>
<summary>展開完整範例</summary>

```json
{
  "profileId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "profileName": "大三下找房",
  "generatedAt": "2026-12-20T21:00:00+08:00",
  "mustHave": { "maxMonthlyRent": 7000, "maxCommuteMinutes": 20, "mustAllowCooking": true },
  "bonusWeights": { "exteriorWindow": 3, "balcony": 1, "washingMachine": 2 },
  "eligible": [
    {
      "rank": 1,
      "score": 5,
      "matchedBonuses": [
        { "feature": "exteriorWindow", "weight": 3 },
        { "feature": "washingMachine", "weight": 2 }
      ],
      "listing": {
        "id": "1f6c3a0e-2b4d-4e8f-9a1c-5d7e9b3f000a",
        "profileId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "name": "A 套房", "monthlyRent": 6500, "commuteMinutes": 15, "allowsCooking": true,
        "features": { "exteriorWindow": true, "balcony": false, "washingMachine": true },
        "location": "學校後門附近", "viewedOn": "2026-12-16", "note": "採光好",
        "createdAt": "2026-12-16T19:05:00+08:00", "updatedAt": "2026-12-16T19:05:00+08:00"
      }
    },
    {
      "rank": 2,
      "score": 4,
      "matchedBonuses": [
        { "feature": "exteriorWindow", "weight": 3 },
        { "feature": "balcony", "weight": 1 }
      ],
      "listing": {
        "id": "1f6c3a0e-2b4d-4e8f-9a1c-5d7e9b3f000d",
        "profileId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "name": "D 套房", "monthlyRent": 6800, "commuteMinutes": 18, "allowsCooking": true,
        "features": { "exteriorWindow": true, "balcony": true, "washingMachine": false },
        "location": null, "viewedOn": "2026-12-18", "note": null,
        "createdAt": "2026-12-18T18:40:00+08:00", "updatedAt": "2026-12-18T18:40:00+08:00"
      }
    },
    {
      "rank": 3,
      "score": 2,
      "matchedBonuses": [
        { "feature": "washingMachine", "weight": 2 }
      ],
      "listing": {
        "id": "1f6c3a0e-2b4d-4e8f-9a1c-5d7e9b3f000e",
        "profileId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "name": "E 分租套房", "monthlyRent": 6000, "commuteMinutes": 12, "allowsCooking": true,
        "features": { "exteriorWindow": false, "balcony": false, "washingMachine": true },
        "location": null, "viewedOn": "2026-12-19", "note": null,
        "createdAt": "2026-12-19T20:10:00+08:00", "updatedAt": "2026-12-19T20:10:00+08:00"
      }
    }
  ],
  "eliminated": [
    {
      "nearMiss": true,
      "failedConditions": [
        { "condition": "mustAllowCooking", "expected": true, "actual": false, "message": "不可開伙" }
      ],
      "score": 6,
      "matchedBonuses": [
        { "feature": "exteriorWindow", "weight": 3 },
        { "feature": "balcony", "weight": 1 },
        { "feature": "washingMachine", "weight": 2 }
      ],
      "listing": {
        "id": "1f6c3a0e-2b4d-4e8f-9a1c-5d7e9b3f000b",
        "profileId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "name": "B 雅房", "monthlyRent": 5200, "commuteMinutes": 10, "allowsCooking": false,
        "features": { "exteriorWindow": true, "balcony": true, "washingMachine": true },
        "location": null, "viewedOn": "2026-12-16", "note": null,
        "createdAt": "2026-12-16T21:20:00+08:00", "updatedAt": "2026-12-16T21:20:00+08:00"
      }
    },
    {
      "nearMiss": false,
      "failedConditions": [
        { "condition": "maxMonthlyRent", "expected": 7000, "actual": 8500, "message": "月租金 8,500 超過上限 7,000" },
        { "condition": "maxCommuteMinutes", "expected": 20, "actual": 25, "message": "通勤 25 分鐘超過上限 20 分鐘" }
      ],
      "score": 3,
      "matchedBonuses": [
        { "feature": "exteriorWindow", "weight": 3 }
      ],
      "listing": {
        "id": "1f6c3a0e-2b4d-4e8f-9a1c-5d7e9b3f000c",
        "profileId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "name": "C 套房", "monthlyRent": 8500, "commuteMinutes": 25, "allowsCooking": true,
        "features": { "exteriorWindow": true, "balcony": false, "washingMachine": false },
        "location": null, "viewedOn": "2026-12-17", "note": null,
        "createdAt": "2026-12-17T19:30:00+08:00", "updatedAt": "2026-12-17T19:30:00+08:00"
      }
    }
  ]
}
```

</details>

### 4.4 Error（錯誤）

所有 4xx、5xx 回應使用同一個格式：

| 欄位 | 型別 | 說明 |
|---|---|---|
| `code` | enum | `VALIDATION_ERROR`、`PROFILE_NOT_FOUND`、`LISTING_NOT_FOUND`、`INTERNAL_ERROR` |
| `message` | string | 給人看的錯誤說明 |
| `details[]` | array | 只有 `VALIDATION_ERROR` 會有；每項包含 `field`（欄位路徑）和 `issue`（問題說明） |

```json
{
  "code": "VALIDATION_ERROR",
  "message": "輸入資料有誤",
  "details": [
    { "field": "bonusWeights.exteriorWindow", "issue": "權重必須是 1–3 的整數" }
  ]
}
```

## 5. 各 API 說明

### API-1　POST `/search-profiles`｜建立比較清單

- **對應**：FR-01；AC-01-1 ～ AC-01-5
- **Request Body**：`name` 必填；`mustHave`、`bonusWeights` 和其中每個欄位都可省略。數值上限和權重省略或填 `null` 代表不限或不計分；`mustAllowCooking` 省略代表 `false`（不限），不可填 `null`；`mustHave`、`bonusWeights` 本身不可為 `null`。

```json
{
  "name": "大三下找房",
  "mustHave": { "maxMonthlyRent": 7000, "maxCommuteMinutes": 20, "mustAllowCooking": true },
  "bonusWeights": { "exteriorWindow": 3, "balcony": 1, "washingMachine": 2 }
}
```

| 狀態碼 | 情況 | 對應 AC |
|---|---|---|
| 201 Created | 建立成功；回傳完整 SearchProfile，`Location` header 為新清單的路徑 | AC-01-1、AC-01-2 |
| 400 Bad Request | `name` 空白、權重不在 1–3、上限超出範圍、型別錯誤 | AC-01-3、AC-01-4、AC-01-5 |

### API-2　PATCH `/search-profiles/{profileId}`｜調整比較條件

- **對應**：FR-02；AC-02-1 ～ AC-02-4
- **Request Body**：只放要改的欄位（D-3）。數值上限或權重要清除時填 `null`；「必須可開伙」要改回不限時填 `false`；`name`、`mustAllowCooking`、`mustHave`、`bonusWeights` 不可為 `null`。
- 範例：放寬開伙條件、清除月租金上限

```json
{
  "mustHave": { "mustAllowCooking": false, "maxMonthlyRent": null }
}
```

| 狀態碼 | 情況 | 對應 AC |
|---|---|---|
| 200 OK | 修改成功；回傳修改後的完整 SearchProfile | AC-02-1、AC-02-2 |
| 400 Bad Request | 欄位值不合規則、不可為 `null` 的欄位填了 `null`、body 沒有任何欄位 | AC-02-4 |
| 404 Not Found | `PROFILE_NOT_FOUND`：清單不存在 | AC-02-3 |

### API-3　POST `/search-profiles/{profileId}/listings`｜新增房屋

- **對應**：FR-03；AC-03-1 ～ AC-03-4
- **Request Body**：`name`、`monthlyRent`、`commuteMinutes`、`allowsCooking`、`features` 三個欄位都必填；`location`、`viewedOn`、`note` 選填。

```json
{
  "name": "A 套房",
  "monthlyRent": 6500,
  "commuteMinutes": 15,
  "allowsCooking": true,
  "features": { "exteriorWindow": true, "balcony": false, "washingMachine": true },
  "location": "學校後門附近",
  "viewedOn": "2026-12-16"
}
```

| 狀態碼 | 情況 | 對應 AC |
|---|---|---|
| 201 Created | 新增成功；回傳完整 Listing，`Location` header 為新房屋的路徑 | AC-03-1 |
| 400 Bad Request | 缺少必填欄位、數值超出範圍、型別錯誤 | AC-03-2、AC-03-3 |
| 404 Not Found | `PROFILE_NOT_FOUND`：清單不存在 | AC-03-4 |

### API-4　PATCH `/search-profiles/{profileId}/listings/{listingId}`｜修改房屋

- **對應**：FR-04；AC-04-1、AC-04-3、AC-04-4
- **Request Body**：只放要改的欄位；必填欄位不可設為 `null`，選填欄位可以設為 `null` 清除。`id`、`profileId`、`createdAt`、`updatedAt` 不可修改。

```json
{ "monthlyRent": 6900 }
```

| 狀態碼 | 情況 | 對應 AC |
|---|---|---|
| 200 OK | 修改成功；回傳修改後的完整 Listing | AC-04-1 |
| 400 Bad Request | 欄位值不合規則、必填欄位為 `null`、body 沒有任何欄位 | AC-03-3（同一組範圍規則） |
| 404 Not Found | `PROFILE_NOT_FOUND`（清單不存在）或 `LISTING_NOT_FOUND`（房屋不存在或不屬於這份清單） | AC-04-3、AC-04-4 |

### API-5　DELETE `/search-profiles/{profileId}/listings/{listingId}`｜刪除房屋

- **對應**：FR-04；AC-04-2、AC-04-3、AC-04-4
- **Request Body**：無

| 狀態碼 | 情況 | 對應 AC |
|---|---|---|
| 204 No Content | 刪除成功（永久刪除，BR-15） | AC-04-2 |
| 404 Not Found | `PROFILE_NOT_FOUND` 或 `LISTING_NOT_FOUND`；重複刪除同一間也回 404 | AC-04-3、AC-04-4 |

### API-6　GET `/search-profiles/{profileId}/comparison`｜取得比較結果 ★

- **對應**：FR-05、FR-06；AC-05-1 ～ AC-05-7、AC-06-1 ～ AC-06-3
- **Request Body**：無
- **計算步驟**（依 Business Rules）：
  1. 讀取清單條件和所有房屋。
  2. 每間房屋逐項檢查已設定的必要條件，數值小於或等於上限算通過（BR-03）；記錄未通過的條件（BR-04）。
  3. 沒有未通過條件的放入 `eligible`，其餘放入 `eliminated`；只有 1 項未通過的標 `nearMiss: true`（BR-05）。
  4. 每間房屋計算 `score` 和 `matchedBonuses`（BR-06、BR-07）。
  5. `eligible` 依 BR-08 排序並給名次；`eliminated` 依 BR-09 排序。

| 狀態碼 | 情況 | 對應 AC |
|---|---|---|
| 200 OK | 回傳 Comparison；清單沒有房屋時兩個陣列皆為空 | AC-05-1 ～ AC-05-6、AC-06-1 ～ AC-06-3 |
| 404 Not Found | `PROFILE_NOT_FOUND`：清單不存在 | AC-05-7 |

### API-7　GET `/search-profiles/{profileId}/listings/{listingId}`｜查詢單一房屋

- **對應**：FR-04；AC-04-3 ～ AC-04-5
- **用途**：修改房屋前，前端先讀取這間房屋目前的完整資料（D-7）。
- **Request Body**：無

| 狀態碼 | 情況 | 對應 AC |
|---|---|---|
| 200 OK | 回傳完整 Listing（同 4.2） | AC-04-5 |
| 404 Not Found | `PROFILE_NOT_FOUND`（清單不存在）或 `LISTING_NOT_FOUND`（房屋不存在或不屬於這份清單） | AC-04-3、AC-04-4 |

## 6. 共用規則

| 規則 | 說明 |
|---|---|
| 未知欄位 | Request 中出現文件沒定義的欄位，回 400（避免把 `maxrent` 這類拼錯的欄位默默忽略） |
| 唯讀欄位 | Request 中出現 `id`、`profileId`、`createdAt`、`updatedAt`，回 400 |
| 巢狀空物件 | `mustHave`、`bonusWeights`、`features` 傳空物件 `{}` 代表這一組不修改；但整個 PATCH body 不可以是 `{}`（回 400） |
| ID 格式錯誤 | `profileId`、`listingId` 不是 UUID 格式，回 404（視同找不到） |
| 伺服器錯誤 | 未預期的錯誤回 500，`code` 為 `INTERNAL_ERROR` |

## 7. Requirement–API Mapping

| FR | API | 成功 | 失敗 | Acceptance Criteria |
|---|---|---|---|---|
| FR-01 建立比較清單 | API-1 `POST /search-profiles` | 201 | 400 | AC-01-1 ～ AC-01-5 |
| FR-02 調整比較條件 | API-2 `PATCH /search-profiles/{profileId}`，再以 API-6 驗證結果 | 200 | 400、404 | AC-02-1 ～ AC-02-4 |
| FR-03 新增房屋 | API-3 `POST /search-profiles/{profileId}/listings` | 201 | 400、404 | AC-03-1 ～ AC-03-4 |
| FR-04 查看、修改與刪除房屋 | API-7 `GET …/listings/{listingId}`、API-4 `PATCH …/listings/{listingId}`、API-5 `DELETE …/listings/{listingId}` | 200、204 | 400、404 | AC-04-1 ～ AC-04-5 |
| FR-05 淘汰判定與原因 ★ | API-6 `GET /search-profiles/{profileId}/comparison` | 200 | 404 | AC-05-1 ～ AC-05-7 |
| FR-06 加權排名 ★ | API-6 `GET /search-profiles/{profileId}/comparison` | 200 | 404 | AC-06-1 ～ AC-06-3 |

每個 FR 都至少有一條 API 對應，每條 API 也都至少對應一個 FR。

## 8. 命名一致性檢查

- [x] Path 都是名詞，資源用複數（`search-profiles`、`listings`）；`comparison` 是每份清單只有一個的計算結果，用單數。
- [x] 動作由 HTTP Method 表達，Path 中沒有 `create`、`update`、`compare` 這類動詞。
- [x] Path 使用 kebab-case，JSON 欄位使用 camelCase。
- [x] 必要條件和房屋欄位成對命名（D-5）；加分權重和房屋設施使用同一組 key（D-4）。
- [x] 中文名詞和英文名稱與 01-requirements.md 第 5 節一致。
