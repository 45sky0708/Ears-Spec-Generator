# 需求規格生成平台（從 Figma／UI 截圖 → 功能切分 → EARS 規格 Markdown）

> 目標：
> 1) 輸入 Figma 檔或 UI 截圖，
> 2) 自動切分可操作的「功能」(function)，
> 3) 為每個功能生成 **EARS** 規格文件（Markdown），文件包含 **API 上下行、呼叫 sample、Logic（商規）、循序圖**。

---

## 一、整體架構（High-level Architecture）

```
[來源層]           [解析層]                    [功能判定層]                         [規格生成層]                             [輸出層]
Figma API  ─▶  Figma Parser         ─▶  UI Element → 功能聚類           ─▶  EARS 生成器 (LLM + 模板引擎)   ─▶  Markdown/Repo/ZIP
UI 截圖   ─▶  Vision OCR/Detector  ─▶  互動元件抽取(按鈕/表單/表格)  ─▶  API 合成器+規格校驗(JSON Schema) ─▶  README/索引 + 各功能檔
```

**核心模組**
- **Ingestor**：支援 `Figma File Key + Token`、或多張 `PNG/JPG` 截圖。
- **Parser**：
  - *FigmaParser*: 取回 document tree、components、instances、text styles、auto-layout；抽取 `interactive hints`（命名含 action、variants：default/hover/pressed）。
  - *VisionParser*: 以 OCR + UI 元件偵測（button/input/checkbox/table/tab/pagination/icon）+ 版面分群（視覺階層 + 距離 + 對齊）建立 Screen Graph。
- **Function Miner**：
  - 互動元件→功能候選（按鈕=action、表單=submit、列表=查詢/分頁/排序、tab=篩選/切換…）。
  - 規則/LLM 雙通道：Heuristics 先分類（CRUD、Navigation、Search、Filter、Import/Export、Auth、Batch…），LLM 命名與補完缺漏。
- **Spec Generator**：
  - EARS 模板 + Prompt 工程（支援繁中/英文）。
  - API 上下行推斷：依 UI 字段推測 request/response，對應欄位型別、必填、枚舉、錯誤碼。
  - Sequence Diagram 以 **Mermaid** 產生。
- **Validator**：
  - JSON Schema 校驗（request/response）。
  - Lint：EARS 語法、命名一致性、狀態/事件邊界。
- **Exporter**：
  - 產出專案型目錄：`/specs/<screen>/<function>.md`、`/specs/_index.md`。
  - 可選打包 ZIP、或推送至 Git Repo。

---

## 二、處理流程（Pipeline）

1. **輸入**：使用者提供 `Figma file key` 或 `screenshots/` 目錄。
2. **畫面解析**：
   - Figma：呼叫 `files/:key`，走訪 nodes，蒐集 `buttons, inputs, lists, tabs, dialogs`。
   - 截圖：OCR + 物件偵測（如：Button 文字、輸入框 Label、表頭、icon）。
3. **功能切分**：
   - 每個畫面建立 `ScreenGraph`（節點 = UI 元件；邊 = 邏輯關聯/鄰近/群組）。
   - 規則：
     - 有 **Submit** 類按鈕 + 多輸入欄位 ⇒ `Create/Update` 功能。
     - 列表 + 分頁/排序/篩選 ⇒ `Search/List` 功能（子功能：`paginate/sort/filter`）。
     - 列表 + 行內「Edit/Delete」⇒ `Update/Delete` 功能。
     - 「Import/Export」文字或 icon ⇒ 匯入/匯出功能。
     - 「Login/Sign in/2FA」字樣 ⇒ 認證類功能。
4. **功能命名與分類**：
   - `Verb-Noun` 命名（e.g., `Create User`, `Search Orders`）。
   - 類型：`Auth, CRUD, Search, Filter, Navigation, Batch, Settings, Reporting`。
5. **資料模型推斷**：
   - 以欄位 Label/Placeholder 推測欄位名稱/型別/必填/格式（Email、Phone、Date…）。
6. **EARS + API 生成**：
   - 使用模板（見下）+ LLM 完成句式、商規與例外條件。
   - 構建 **Request/Response JSON**，生成 **cURL/HTTPie** 範例、錯誤碼。
   - 以 Mermaid 產生循序圖。
7. **校驗與輸出**：
   - JSON Schema 驗證。
   - 命名/一致性 lint。
   - 產出 Markdown 及索引。

---

## 三、EARS 模板（Markdown）

> **EARS（Easy Approach to Requirements Syntax）句式類型**
> - **Ubiquitous**：`The <system> shall <response>.`
> - **Event-driven**：`When <trigger>, the <system> shall <response>.`
> - **State-driven**：`While <state>, the <system> shall <response>.`
> - **Unwanted**：`If <undesired condition>, the <system> shall <response>.`

**檔名**：`/specs/<screen>/<function>.md`

```markdown
# <Function Name> — EARS 規格

## Context
- Screen: <Screen Name>
- Category: <Auth|CRUD|Search|Filter|Navigation|Batch|Settings|Reporting>
- Stakeholders: <PO, RD, QA, Designer, Sec>
- Preconditions: <已登入/具備角色/頁面已載入>
- Postconditions: <成功導向/狀態更新/快取刷新>

## EARS Requirements
- Ubiquitous: The system shall <…>.
- Event-driven: When <trigger>, the system shall <…>.
- State-driven: While <state>, the system shall <…>.
- Unwanted: If <undesired condition>, the system shall <…>.

## API 定義（上下行）
### Request
```json
{
  "method": "POST",
  "path": "/api/v1/<resource>",
  "headers": {"Authorization": "Bearer <token>"},
  "body": {
    "<fieldA>": "<type>",
    "<fieldB>": "<type>"
  }
}
```

### Response (200)
```json
{
  "data": {"id": "<uuid>", "...": "..."},
  "message": "<success message>",
  "requestId": "<uuid>"
}
```

### Errors
- 400_<code>: <desc>
- 401_UNAUTHORIZED: Token invalid or expired.
- 422_VALIDATION: <field> <rule>.
- 500_INTERNAL: Unexpected.

### Sample Call
```bash
curl -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  https://api.example.com/api/v1/<resource> \
  -d '{
    "<fieldA>": "value",
    "<fieldB>": 123
  }'
```

## Logic（商業規則）
- Rule-1: <必填/唯一性/跨欄位檢查>
- Rule-2: <角色權限/資料可見性>
- Rule-3: <限制/配額/節流>
- Edge Cases: <空清單/極長字串/多語系/時區>

## 循序圖（Mermaid）
```mermaid
sequenceDiagram
  actor User
  participant UI
  participant API as Backend API
  participant DB
  User->>UI: Trigger <action>
  UI->>API: POST /api/v1/<resource>
  API->>DB: Validate & Persist
  DB-->>API: OK / Error
  API-->>UI: 200/4xx with payload
  UI-->>User: Show success/error
```
```

---

## 四、索引檔（自動產生） `/specs/_index.md`

```markdown
# 功能規格索引

- <Screen A>
  - [Create X](./Screen%20A/Create%20X.md)
  - [Search X](./Screen%20A/Search%20X.md)
- <Screen B>
  - [Update Y](./Screen%20B/Update%20Y.md)
  - [Delete Y](./Screen%20B/Delete%20Y.md)
```

---

## 五、功能切分：演算法重點

1. **互動元件抽取**
   - Button-like：文字含 `新增/儲存/送出/登入/刪除/搜尋` 或 Figma variant `hover/pressed`。
   - 表單群集：Label+Input/Select/DatePicker；距離與對齊相近者同群。
   - 列表：表頭（多個字串平均對齊）+ 多列；發現排序 icon → `sort`，右上角下拉 → `filter`。
2. **語義命名**
   - UI 文字→功能動詞；鄰近名詞→功能名詞（e.g., `新增 使用者` → `Create User`).
3. **子功能發現**
   - 分頁器 → `paginate`；表格列操作區 → `edit/delete`；批次勾選 → `bulk update/delete/export`。
4. **跨畫面關聯**
   - 導航按鈕（Back/Next/Details）建立 Function 間先後順序與依賴。

---

## 六、LLM Prompt（範例，繁中）

**(A) 功能判定 / 命名**
```
系統輸入：
- 畫面元素清單（JSON）：包含每個 UI 元件的類型、文字、群組層級、位置、互動狀態（hover/pressed/disabled）。
任務：
1) 判定可操作功能，依 Verb-Noun 命名；
2) 分類（Auth/CRUD/Search/Filter/Navigation/Batch/Settings/Reporting）；
3) 列出功能的輸入欄位與預期輸出欄位；
4) 指出前置/後置條件。
輸出：
- functions[]: {name, category, inputs[], outputs[], preconditions[], postconditions[]}
```

**(B) EARS + API 生成**
```
系統輸入：
- 已命名的功能物件（含 inputs/outputs/條件）
- 畫面語彙（欄位標籤/placeholder/提示訊息）
任務：
1) 依 EARS 句式寫出 4 類需求（Ubiquitous/Event/State/Unwanted）；
2) 產生 API 上下行（method/path/headers/body schema/response schema/errors）；
3) 產生 cURL 範例；
4) 以 Mermaid 輸出循序圖。
輸出：Markdown 片段。
限制：
- JSON 欄位以 lower_snake_case；
- 錯誤碼需含 400/401/403/404/422/429/500；
- 商業規則需列 5 條以上，含至少 2 條邊界案例。
```

---

## 七、JSON 結構（內部中介模型）

```json
{
  "screen": {
    "id": "login",
    "name": "Login",
    "elements": [
      {"type": "input", "label": "Email", "required": true, "format": "email"},
      {"type": "input", "label": "Password", "required": true, "format": "password"},
      {"type": "checkbox", "label": "Remember me"},
      {"type": "button", "text": "Sign in"}
    ]
  },
  "functions": [
    {
      "name": "Sign in",
      "category": "Auth",
      "inputs": [
        {"name": "email", "type": "string", "format": "email", "required": true},
        {"name": "password", "type": "string", "format": "password", "required": true}
      ],
      "outputs": [
        {"name": "access_token", "type": "string"},
        {"name": "user_id", "type": "string"}
      ],
      "preconditions": ["User is on Login screen"],
      "postconditions": ["User is redirected to Dashboard"]
    }
  ]
}
```

---

## 八、範例輸出（示意 — Login: Sign in）

```markdown
# Sign in — EARS 規格

## Context
- Screen: Login
- Category: Auth
- Stakeholders: PO, RD, QA, Designer, Sec
- Preconditions: 使用者瀏覽到 Login 畫面
- Postconditions: 成功後導向 Dashboard，設定存取權杖

## EARS Requirements
- Ubiquitous: The system shall authenticate a user using email and password.
- Event-driven: When the user clicks **Sign in**, the system shall validate inputs and request authentication.
- State-driven: While the account is locked, the system shall reject sign-in attempts and display remaining lockout time.
- Unwanted: If the credentials are invalid or the account is disabled, the system shall deny access and log the event.

## API 定義（上下行）
### Request
```json
{
  "method": "POST",
  "path": "/api/v1/auth/login",
  "headers": {"Content-Type": "application/json"},
  "body": {
    "email": "string(email)",
    "password": "string(password)",
    "remember_me": "boolean(optional)"
  }
}
```

### Response (200)
```json
{
  "data": {
    "access_token": "jwt",
    "refresh_token": "jwt",
    "user": {"id": "uuid", "name": "string"}
  },
  "message": "signed in",
  "requestId": "uuid"
}
```

### Errors
- 400_BAD_REQUEST: 缺少必要欄位
- 401_UNAUTHORIZED: 帳密不正確
- 403_FORBIDDEN: 帳號停用或未啟用
- 404_NOT_FOUND: 使用者不存在
- 422_VALIDATION: email 格式錯誤、密碼太短
- 429_TOO_MANY_REQUESTS: 嘗試次數過多，暫時鎖定
- 500_INTERNAL: 伺服器錯誤

### Sample Call
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  https://api.example.com/api/v1/auth/login \
  -d '{
    "email": "user@example.com",
    "password": "P@ssw0rd!",
    "remember_me": true
  }'
```

## Logic（商業規則）
- email 必填且符合格式，password 必填且長度 ≥ 8。
- 連續失敗 5 次觸發 10 分鐘鎖定；展示剩餘時間。
- 設定 SameSite=Lax 的 httpOnly cookie（若瀏覽器流程適用）。
- 成功登入記錄 IP、UA，並更新 last_login_at。
- 多因子啟用時，登入後需 2FA 驗證（見 `Verify MFA` 功能）。
- 邊界：空白字串、前後空白去除；國際化 email；時區影響 token 過期提示。

## 循序圖
```mermaid
sequenceDiagram
  actor User
  participant UI
  participant Auth as Auth API
  participant IAM as Identity Store
  User->>UI: Click "Sign in"
  UI->>Auth: POST /api/v1/auth/login {email, password}
  Auth->>IAM: Validate credentials
  IAM-->>Auth: OK / Failure
  Auth-->>UI: 200 {tokens}/401/403
  UI-->>User: Redirect or show error
```
```

---

## 九、驗證與治理（Quality Gates）
- **Schema 驗證**：所有 Request/Response 以 JSON Schema 驗證。
- **EARS Lint**：句式關鍵字（When/While/If/The system shall …）必備。
- **一致性**：欄位命名規範（lower_snake_case）、錯誤碼全集覆蓋。
- **安全**：避免在範例輸出敏感資料；加入權限矩陣（角色×動作）。

---

## 十、輸出與整合
- 產出結構：
```
/specs/
  _index.md
  Login/
    Sign in.md
  Users/
    Create User.md
    Search Users.md
    Update User.md
```
- CI 產物：ZIP 或 推送至 Git（PR 供審閱）。
- 可選：將 Mermaid 轉為 PNG/SVG 供報告使用。

---

## 十一、最小可行原型（MVP）計畫

**Week 1-2**：Figma Parser（讀 tree、抽按鈕/表單/列表）+ 規則版功能切分。

**Week 3**：EARS 模板 + LLM 生成器（Login、Search、Create 三種樣板）。

**Week 4**：JSON Schema 驗證、Exporter，產出索引與多檔 Markdown。

**Week 5**：Vision 版（OCR+UI Detector）支援截圖；Mermaid 自動化。

**Week 6**：治理與審閱（Lint、命名規則、權限矩陣）。

---

## 十二、實作提示（技術選型建議）
- **語言**：Python（Figma API、OCR、JSON Schema、Markdown 生成簡潔）。
- **函式庫**：
  - Figma：`requests` 直呼 REST；或 `pyfigma` 類封裝。
  - OCR/UI：`pytesseract`、`opencv-python`、`layoutparser`。
  - 結構化：`pydantic`/`dataclasses`；`jsonschema` 驗證。
  - Markdown：`jinja2` 模板引擎；Mermaid 文字輸出。
- **LLM 介面**：以系統 Prompt + few-shot 樣例固化 EARS 與 API 格式；加上 schema 約束（JSON mode）。

---

## 十三、延伸功能
- 權限矩陣自動生成（角色×資源×動作）。
- NFR 區段（性能、可用性、i18n、可存取性）自動草稿。
- 需求-測試追蹤（從 EARS 轉 Gherkin/pytest cases）。
- 與設計稿雙向鏈結（反向推送連結到 Figma 節點）。

---

> 想要我把這套模板套用到你手邊某個 Figma 檔或截圖嗎？把檔案/連結給我，我就能直接生成第一批 Markdown 規格（含循序圖）。

