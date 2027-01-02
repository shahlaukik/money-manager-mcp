# Realbyte Money Manager API Documentation

## Overview

This document describes the API endpoints used by the Money Manager MCP server to communicate with the Realbyte Money Manager application.

The application uses **ExtJS** framework with **Ext.Ajax.request** for AJAX calls. The base URI for all API endpoints is `/moneyBook`.

> **Response formats:** most endpoints respond in **JavaScript object-literal syntax** (single quotes, unquoted keys), not strict JSON. Examples below are shown as JSON for readability; the MCP server's HTTP client normalizes the literal syntax before handlers see the data. Transaction lists respond in **XML**.

---

## API Discovery Methodology

The API endpoints documented here were discovered through reverse engineering the Money Manager web interface:

### Discovery Process

1. **Web Interface Analysis**: Fetched the HTML structure of the Money Manager web interface to understand the application layout and identify JavaScript file references.

2. **JavaScript Analysis**: Downloaded and analyzed the frontend JavaScript files to understand:
   - How API calls are made (using ExtJS's `Ext.Ajax.request`)
   - What endpoints exist and their parameters
   - Expected request/response formats
   - Data models and their structures

3. **Network Traffic Analysis**: Observed actual API calls to verify:
   - Request parameter formats
   - Response data structures
   - Session handling mechanisms

4. **Documentation Synthesis**: Combined findings into this comprehensive API reference.

### Key Files Analyzed

| File                 | Purpose                               |
| -------------------- | ------------------------------------- |
| `initVar.js`         | Configuration variables and base URI  |
| `init.js`            | Store initialization and data loading |
| `moneybook.js`       | Transaction CRUD operations           |
| `moneybookLeft.js`   | Summary panel and charts              |
| `asset.js`           | Asset and credit card management      |
| `assetDashBoard.js`  | Dashboard charts and analytics        |
| `assetDetailList.js` | Individual asset details              |
| `setting.js`         | Backup/restore functionality          |
| `layout.js`          | Main application layout               |

### Techniques Used

- **Pattern Recognition**: Identified `Ext.Ajax.request` calls to discover endpoints
- **Store Configuration**: Analyzed ExtJS data stores to understand response formats
- **Form Submission**: Traced form handling to identify POST parameters
- **Error Handling**: Examined error handlers to understand failure modes

---

## Base URL

```text
{MONEY_MANAGER_BASE_URL}/moneyBook
```

Where `MONEY_MANAGER_BASE_URL` is your Money Manager server address (e.g., `http://192.168.1.1:8888`).

---

## Authentication

- Uses session-based authentication via cookies
- Session cookie name: `sessionid`
- Session is maintained across requests automatically

---

## Date and Time Handling

All date parameters (`mbDate`, `moveDate`, `startDate`, `endDate`) are
`YYYY-MM-DD`. The API also accepts `YYYY-MM-DDTHH:mm:ss` values without
error, but the time is never persisted: the app records the transaction at
12:00 AM and reads it back as a plain date (verified against a live server).
This is an upstream limitation — this MCP server uses date-only values
everywhere.

---

## API Endpoints Summary

> **Note:** This documents the upstream Money Manager API. Endpoints #1–18 are
> exposed by this MCP server as tools; #19–20 (backup/restore) intentionally are
> **not** exposed — they operate on the raw SQLite database and are too dangerous
> to invoke via an LLM.

| #   | Endpoint                  | Method   | Category       | Description                           | Exposed |
| --- | ------------------------- | -------- | -------------- | ------------------------------------- | ------- |
| 1   | `/getInitData`            | GET/POST | Initialization | Get initial application data          | ✅      |
| 2   | `/getDataByPeriod`        | GET      | Transactions   | Get transaction data by date range    | ✅      |
| 3   | `/create`                 | POST     | Transactions   | Create a new transaction              | ✅      |
| 4   | `/update`                 | POST     | Transactions   | Update an existing transaction        | ✅      |
| 5   | `/delete`                 | POST     | Transactions   | Delete transactions                   | ✅      |
| 6   | `/getSummaryDataByPeriod` | GET      | Summary        | Get financial summary by period       | ✅      |
| 7   | `/getExcelFile`           | POST     | Export         | Export data to Excel file             | ✅      |
| 8   | `/getAssetData`           | GET      | Assets         | Get asset list data (tree structure)  | ✅      |
| 9   | `/getCardData`            | GET      | Assets         | Get credit card data (tree structure) | ✅      |
| 10  | `/assetAdd`               | POST     | Assets         | Add a new asset                       | ✅      |
| 11  | `/assetModify`            | POST     | Assets         | Modify an existing asset              | ✅      |
| 12  | `/removeAsset`            | POST     | Assets         | Remove an asset                       | ✅      |
| 13  | `/addAssetCard`           | POST     | Credit Cards   | Add a new credit card                 | ✅      |
| 14  | `/modifyCard`             | POST     | Credit Cards   | Modify a credit card                  | ✅      |
| 15  | `/moveAsset`              | POST     | Transfers      | Transfer money between assets         | ✅      |
| 16  | `/modifyMoveAsset`        | POST     | Transfers      | Modify an asset transfer              | ✅      |
| 17  | `/getDashBoardData`       | GET      | Dashboard      | Get dashboard chart data              | ✅      |
| 18  | `/getEachAssetChartData`  | POST     | Dashboard      | Get individual asset chart data       | ✅      |
| 19  | `/uploadSqlFile`          | POST     | Backup/Restore | Upload SQLite backup file             | ❌      |
| 20  | `/money.sqlite`           | GET      | Backup/Restore | Download SQLite database file         | ❌      |

---

## Detailed API Documentation

### 1. Get Initial Data

**Endpoint:** `GET/POST /moneyBook/getInitData`

**Description:** Retrieves initial application data including categories, payment types, asset groups, and multi-book configuration.

**Request Parameters:**

| Parameter | Type   | Required | Description   |
| --------- | ------ | -------- | ------------- |
| `mbid`    | string | No       | Money book ID |

**Response Format:** JSON

```json
{
  "initData": {
    "mbid": "string",
    "initStartDate": "YYYY-MM-DD",
    "initEndDate": "YYYY-MM-DD"
  },
  "category_0": [
    {
      "mcid": "string",
      "mcname": "string",
      "mcsc": [
        {
          "mcscid": "string",
          "mcscname": "string"
        }
      ]
    }
  ],
  "category_1": [...],
  "payType": [
    {
      "ptid": "string",
      "ptname": "string"
    }
  ],
  "multiBooks": [
    {
      "mbid": "string",
      "mbname": "string"
    }
  ],
  "assetGroups": [
    {
      "assetGroupId": "string",
      "assetType": "string",
      "assetName": "string"
    }
  ],
  "assetNames": [
    {
      "assetId": "string",
      "assetType": "string",
      "assetName": "string"
    }
  ],
  "inOutText": [...]
}
```

---

### 2. Get Data By Period

**Endpoint:** `GET /moneyBook/getDataByPeriod`

**Description:** Retrieves transaction records for a specified date range.

**Request Parameters:**

| Parameter   | Type   | Required | Description                 |
| ----------- | ------ | -------- | --------------------------- |
| `startDate` | string | Yes      | Start date (YYYY-MM-DD)     |
| `endDate`   | string | Yes      | End date (YYYY-MM-DD)       |
| `mbid`      | string | Yes      | Money book ID               |
| `assetId`   | string | No       | Filter by specific asset ID |

**Response Format:** XML

```xml
<dataset>
  <results>count</results>
  <row>
    <id>string</id>
    <mbDate>YYYY-MM-DD</mbDate>
    <assetId>string</assetId>
    <toAssetId>string</toAssetId>
    <targetAssetId>string</targetAssetId>
    <payType>string</payType>
    <mcid>string</mcid>
    <mbCategory>string</mbCategory>
    <mcscid>string</mcscid>
    <subCategory>string</subCategory>
    <mbContent>string</mbContent>
    <mbCash>float</mbCash>
    <inOutCode>string</inOutCode>
    <inOutType>string</inOutType>
    <mbDetailContent>string</mbDetailContent>
  </row>
</dataset>
```

**inOutCode Values:**

- `0` = Income
- `1` = Expense
- `2` = Unknown
- `3` = Transfer Out
- `4` = Transfer In
- `7` = Card Payment Out
- `8` = Card Payment In

---

### 3. Create Transaction

**Endpoint:** `POST /moneyBook/create`

**Description:** Creates a new transaction record.

**Request Parameters:**

| Parameter         | Type   | Required | Description                     |
| ----------------- | ------ | -------- | ------------------------------- |
| `mbDate`          | date   | Yes      | Transaction date (YYYY-MM-DD)   |
| `assetId`         | string | Yes      | Asset/Account ID                |
| `toAssetId`       | string | No       | Target asset ID (for transfers) |
| `targetAssetId`   | string | No       | Target asset ID                 |
| `payType`         | string | Yes      | Payment type name               |
| `mcid`            | string | Yes      | Category ID                     |
| `mbCategory`      | string | Yes      | Category name                   |
| `mcscid`          | string | No       | Subcategory ID                  |
| `subCategory`     | string | No       | Subcategory name                |
| `mbContent`       | string | No       | Transaction description         |
| `mbCash`          | float  | Yes      | Amount                          |
| `inOutCode`       | string | Yes      | Transaction type code           |
| `inOutType`       | string | Yes      | Transaction type name           |
| `mbDetailContent` | string | No       | Detailed notes                  |

**Response Format:** JSON (success/failure indicator; does **not** include the created transaction's ID — discover it via the transaction list)

---

### 4. Update Transaction

**Endpoint:** `POST /moneyBook/update`

**Description:** Updates an existing transaction record.

**Request Parameters:** Same as Create Transaction, plus:

| Parameter | Type   | Required | Description    |
| --------- | ------ | -------- | -------------- |
| `id`      | string | Yes      | Transaction ID |

**Response Format:** JSON (success/failure indicator)

---

### 5. Delete Transactions

**Endpoint:** `POST /moneyBook/delete`

**Description:** Deletes one or more transactions.

**Request Parameters:**

| Parameter | Type   | Required | Description                                                    |
| --------- | ------ | -------- | -------------------------------------------------------------- |
| `ids`     | string | Yes      | Colon-separated list of transaction IDs (e.g., ":id1:id2:id3") |

**Response Format:** JSON (success/failure indicator)

---

### 6. Get Summary Data By Period

**Endpoint:** `GET /moneyBook/getSummaryDataByPeriod`

**Description:** Retrieves financial summary statistics for a date range.

**Request Parameters:**

| Parameter   | Type   | Required | Description             |
| ----------- | ------ | -------- | ----------------------- |
| `startDate` | string | Yes      | Start date (YYYY-MM-DD) |
| `endDate`   | string | Yes      | End date (YYYY-MM-DD)   |

**Response Format:** JSON

```json
{
  "summary": {
    "startDate": "YYYY-MM-DD",
    "endDate": "YYYY-MM-DD",
    "income": "number",
    "outcome": "number",
    "cash": "number",
    "card": "number",
    "etcExpense": "number",
    "etcExpenseOpt": "boolean",
    "sum": "number"
  },
  "income": [
    {
      "mcname": "string",
      "mcSum": "number"
    }
  ],
  "outcome": [
    {
      "mcname": "string",
      "mcSum": "number",
      "budget": "number"
    }
  ]
}
```

---

### 7. Export to Excel

**Endpoint:** `POST /moneyBook/getExcelFile`

**Description:** Exports transaction data to Excel file format.

**Request Parameters:** (Form submission)

| Parameter   | Type   | Required | Description                   |
| ----------- | ------ | -------- | ----------------------------- |
| `startDate` | string | Yes      | Start date (YYYY-MM-DD)       |
| `endDate`   | string | Yes      | End date (YYYY-MM-DD)         |
| `mbid`      | string | Yes      | Money book ID                 |
| `assetId`   | string | No       | Filter by asset ID            |
| `inOutType` | string | No       | Filter by income/expense type |

**Response Format:** Excel file download (HTML-based .xls format)

---

### 8. Get Asset Data

**Endpoint:** `GET /moneyBook/getAssetData`

**Description:** Retrieves asset list in tree structure format.

**Response Format:** JSON (Tree structure for ExtJS TreeGrid)

```json
[
  {
    "assetGroupId": "string",
    "assetType": "group",
    "assetName": "string",
    "assetMoney": "number",
    "color": "string",
    "children": [
      {
        "assetId": "string",
        "assetType": "item",
        "assetName": "string",
        "assetMoney": "number",
        "color": "string",
        "linkAssetId": "string"
      }
    ]
  }
]
```

---

### 9. Get Card Data

**Endpoint:** `GET /moneyBook/getCardData`

**Description:** Retrieves credit card list in tree structure format.

**Response Format:** JSON (Tree structure for ExtJS TreeGrid)

```json
[
  {
    "assetGroupId": "string",
    "assetType": "group",
    "assetName": "string",
    "assetMoney": "number",
    "notPayMoney": "number",
    "color": "string",
    "children": [
      {
        "assetId": "string",
        "assetType": "item",
        "assetName": "string",
        "assetMoney": "number",
        "notPayMoney": "number",
        "color": "string",
        "linkAssetId": "string",
        "jungsanDay": "number",
        "paymentDay": "number"
      }
    ]
  }
]
```

---

### 10. Add Asset

**Endpoint:** `POST /moneyBook/assetAdd`

**Description:** Creates a new asset/account.

**Request Parameters:**

| Parameter        | Type   | Required | Description                               |
| ---------------- | ------ | -------- | ----------------------------------------- |
| `assetGroupId`   | string | Yes      | Asset group ID                            |
| `assetGroupName` | string | Yes      | Asset group name                          |
| `assetName`      | string | Yes      | Asset name                                |
| `assetMoney`     | number | Yes      | Initial balance                           |
| `linkAssetId`    | string | No       | Linked asset ID (for certain asset types) |
| `linkAssetName`  | string | No       | Linked asset name                         |

**Response Format:** JSON (success/failure indicator; does **not** include the new asset's ID — discover it via the asset list)

---

### 11. Modify Asset

**Endpoint:** `POST /moneyBook/assetModify`

**Description:** Modifies an existing asset/account.

**Request Parameters:**

| Parameter        | Type   | Required | Description       |
| ---------------- | ------ | -------- | ----------------- |
| `assetId`        | string | Yes      | Asset ID          |
| `assetGroupId`   | string | Yes      | Asset group ID    |
| `assetGroupName` | string | Yes      | Asset group name  |
| `assetName`      | string | Yes      | Asset name        |
| `assetMoney`     | number | Yes      | Current balance   |
| `linkAssetId`    | string | No       | Linked asset ID   |
| `linkAssetName`  | string | No       | Linked asset name |

**Response Format:** JSON (success/failure indicator)

---

### 12. Remove Asset

**Endpoint:** `POST /moneyBook/removeAsset`

**Description:** Removes an asset/account.

**Request Parameters:**

| Parameter | Type   | Required | Description        |
| --------- | ------ | -------- | ------------------ |
| `assetId` | string | Yes      | Asset ID to remove |

**Response Format:** JSON (success/failure indicator)

---

### 13. Add Credit Card

**Endpoint:** `POST /moneyBook/addAssetCard`

**Description:** Creates a new credit card.

**Request Parameters:**

| Parameter       | Type   | Required                  | Description                     |
| --------------- | ------ | ------------------------- | ------------------------------- |
| `cardName`      | string | Yes                       | Credit card name                |
| `linkAssetId`   | string | Yes                       | Linked payment asset ID         |
| `linkAssetName` | string | Yes                       | Linked payment asset name       |
| `notPayMoney`   | number | Yes                       | Unpaid balance (negative value) |
| `jungsanDay`    | number | Yes (in practice)         | Balance calculation day (1-31)  |
| `paymentDay`    | number | Yes (in practice)         | Payment due day (1-31)          |

> ⚠️ **Verified against a live server:** the request **hangs indefinitely** (no response, no card created) when either `jungsanDay` or `paymentDay` is omitted. Always send both fields. The MCP server's `card_create` tool defaults them to `1`.

**Response Format:** JSON (success/failure indicator; does **not** include the new card's ID — discover it via the card list)

---

### 14. Modify Credit Card

**Endpoint:** `POST /moneyBook/modifyCard`

**Description:** Modifies an existing credit card.

**Request Parameters:**

| Parameter       | Type   | Required | Description                    |
| --------------- | ------ | -------- | ------------------------------ |
| `assetId`       | string | Yes      | Card asset ID                  |
| `cardName`      | string | Yes      | Credit card name               |
| `linkAssetId`   | string | Yes      | Linked payment asset ID        |
| `linkAssetName` | string | Yes      | Linked payment asset name      |
| `jungsanDay`    | number | No       | Balance calculation day (1-31) |
| `paymentDay`    | number | No       | Payment due day (1-31)         |

> ⚠️ **Verified against a live server:** this endpoint **resets fields that are not re-sent** rather than preserving them. Omitting `linkAssetId`/`linkAssetName` clears the link (`"0"`), omitting `paymentDay` empties it (`"null"`), and omitting `jungsanDay` resets it to `1`. Unlike `addAssetCard`, it responds quickly regardless. Always send the complete field set; the MCP server's `card_update` tool fills omitted days from the card's current state.

**Response Format:** JSON (success/failure indicator)

---

### 15. Transfer Between Assets

**Endpoint:** `POST /moneyBook/moveAsset`

**Description:** Transfers money between two assets.

**Request Parameters:**

| Parameter         | Type   | Required | Description                |
| ----------------- | ------ | -------- | -------------------------- |
| `moveDate`        | date   | Yes      | Transfer date (YYYY-MM-DD) |
| `fromAssetId`     | string | Yes      | Source asset ID            |
| `fromAssetName`   | string | Yes      | Source asset name          |
| `toAssetId`       | string | Yes      | Destination asset ID       |
| `toAssetName`     | string | Yes      | Destination asset name     |
| `moveMoney`       | number | Yes      | Transfer amount            |
| `moneyContent`    | string | No       | Transfer description       |
| `mbDetailContent` | string | No       | Detailed notes             |

**Response Format:** JSON (success/failure indicator; does **not** include the new transfer's ID — discover it via the transaction list, looking for the Transfer-Out row on the source asset)

---

### 16. Modify Asset Transfer

**Endpoint:** `POST /moneyBook/modifyMoveAsset`

**Description:** Modifies an existing asset transfer.

> ⚠️ Does **not** update in place: the server creates a **new** transfer with a **new** ID and the old ID becomes invalid. Verify the new ID via the transaction list afterward.

**Request Parameters:** Same as Transfer Between Assets, plus:

| Parameter | Type   | Required | Description             |
| --------- | ------ | -------- | ----------------------- |
| `id`      | string | Yes      | Transfer transaction ID |

**Response Format:** JSON (success/failure indicator)

---

### 17. Get Dashboard Data

**Endpoint:** `GET /moneyBook/getDashBoardData`

**Description:** Retrieves dashboard chart data including asset trends and portfolio breakdown.

**Response Format:** JSON

```json
{
  "assetSummary": {
    "totalAsset": "number",
    "asset": "number",
    "debt": "number"
  },
  "assetLine": [
    {
      "month": "string",
      "total": "number",
      "asset": "number",
      "debt": "number"
    }
  ],
  "assetRatio": [
    {
      "assetName": "string",
      "assetMoney": "number"
    }
  ],
  "debtRatio": [
    {
      "assetName": "string",
      "assetMoney": "number"
    }
  ]
}
```

---

### 18. Get Individual Asset Chart Data

**Endpoint:** `POST /moneyBook/getEachAssetChartData`

**Description:** Retrieves historical chart data for a specific asset.

**Request Parameters:**

| Parameter | Type   | Required | Description |
| --------- | ------ | -------- | ----------- |
| `assetId` | string | Yes      | Asset ID    |

**Response Format:** JSON

```json
{
  "assetChartData": [
    {
      "month": "string",
      "assetMoney": "number"
    }
  ]
}
```

---

### 19. Upload SQLite Backup File

**Endpoint:** `POST /moneyBook/uploadSqlFile`

**Description:** Uploads a SQLite database file for data restoration.

**Request Parameters:** (Multipart form data)

| Parameter | Type | Required | Description                         |
| --------- | ---- | -------- | ----------------------------------- |
| `file`    | file | Yes      | SQLite database file (money.sqlite) |

**Response Format:** JSON (success/failure indicator)

---

### 20. Download SQLite Database

**Endpoint:** `GET /moneyBook/money.sqlite`

**Description:** Downloads the SQLite database file for backup purposes.

**Response Format:** SQLite database file

---

## Data Models

### Transaction Record (MoneyBookElem)

```javascript
{
  id: string,           // Transaction ID
  mbDate: date,         // Transaction date (YYYY-MM-DD)
  assetId: string,      // Asset/Account ID
  toAssetId: string,    // Target asset ID (for transfers)
  targetAssetId: string,// Alternative target asset ID
  payType: string,      // Payment type name
  mcid: string,         // Category ID
  mbCategory: string,   // Category name
  mcscid: string,       // Subcategory ID
  subCategory: string,  // Subcategory name
  mbContent: string,    // Transaction description
  mbCash: float,        // Amount
  inOutCode: string,    // Transaction type code (0-8)
  inOutType: string,    // Transaction type name
  mbDetailContent: string // Detailed notes
}
```

### Asset Record

```javascript
{
  assetId: string,      // Asset ID
  assetGroupId: string, // Asset group ID
  assetType: string,    // "group" or "item"
  assetName: string,    // Asset name
  assetMoney: number,   // Current balance
  linkAssetId: string,  // Linked asset ID (for credit cards)
  color: string         // Display color
}
```

### Credit Card Record

```javascript
{
  assetId: string,      // Card asset ID
  assetName: string,    // Card name
  assetMoney: number,   // Previous month balance
  notPayMoney: number,  // Unpaid balance
  linkAssetId: string,  // Linked payment asset ID
  jungsanDay: number,   // Balance calculation day
  paymentDay: number    // Payment due day
}
```

---

## Error Handling

The API uses standard HTTP status codes:

| Status Code | Description                        |
| ----------- | ---------------------------------- |
| 200         | Success                            |
| 400         | Bad Request - Invalid parameters   |
| 401         | Unauthorized - Session expired     |
| 404         | Not Found - Resource doesn't exist |
| 500         | Server Error                       |

---

## Notes

1. **Date Format:** All dates use the format `YYYY-MM-DD`. Time components are silently dropped — the app records the transaction at 12:00 AM
2. **Number Format:** Currency values are typically formatted with two decimal places
3. **Session Management:** Session cookies are automatically managed by the HTTP client
4. **Response Parsing:** The transaction list returns XML; every other endpoint returns JavaScript object-literal syntax (not strict JSON), which the MCP server's HTTP client normalizes
5. **Unknown Endpoints:** The server is a catch-all — requesting a nonexistent path returns `HTTP 200` with an empty `text/plain` body, indistinguishable from real endpoints by status code alone. Endpoint existence must be judged by the presence of a response body (existing endpoints always return one)
6. **Tags (not exposed):** The Android app gained transaction tags in v2.15.0 (Oct 2026), but as of PC Manager web UI v330 (verified live on 2026-11-16) the server exposes no tag endpoints and no tag fields in `getInitData` or the transaction XML — tags exist only in the app's local UI. Recheck when the PC Manager root page references a UI version newer than v330
7. **Request Encoding:** POST bodies are `application/x-www-form-urlencoded` with spaces encoded as `%20`, not `+` (literal `+` values are `%2B`). The iOS PC Manager decodes percent escapes but does not treat `+` as a space, so spaces sent as `+` are stored literally (e.g. `sample note` becomes `sample+note`)
8. **Currency (not exposed):** The app supports sub-currencies, but PC Manager web UI v330 (verified live on 2027-01-02) exposes no currency in either direction: the UI's transaction record (`MoneyBookElem`) has 15 fields and no currency field, `/create` and `/update` are posted with exactly that record, no currency token appears anywhere in the UI JavaScript, there is no currency endpoint, `getInitData` returns no currency keys, and the transaction XML has no currency element and no attributes at all. Foreign-currency transactions are returned only as amounts already converted to the book's main currency — a USD 2.00 expense recorded in the app against an INR book reads back as `mbCash` 187.13, with no currency, original amount or rate. The app itself keeps the original currency on the record (reopening the transaction in the app still shows it); only the web server hides it. The UI assets are versioned on Realbyte's CDN (`https://realbyteapps.net/dev_pcmanager/v330/…`), so recheck when the PC Manager root page references a version newer than v330
9. **Backup download (not served):** `/moneyBook/money.sqlite` — the URL the web UI's backup button loads — answered `HTTP 200` with an empty `text/plain` body on the tested build (verified live on 2027-01-02; GET and HEAD, with and without browser headers). By note 5 that means the path is not served there, so this endpoint is documented from the UI code rather than confirmed live. `/uploadSqlFile` was not retested
