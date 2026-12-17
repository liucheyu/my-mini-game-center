# 專案設計、文件維護與 GitHub 開發工作流指南

本文件定義專案從「產品構想、系統架構設計、技術決策」到「日常功能開發與 GitHub 協作」的標準流程，確保程式碼、文件與架構決策維持一致且可追溯。

整體順序：

```text
PR/FAQ 或 PRD → Architecture Overview → decision Issue → ADR → Design Doc → API／Schema First
      → Backlog 規劃（Epic → sub-issue）→ 開發基礎建設 → Sprint 迭代開發
```

---

## 1. 專案文件架構與職責分工

專案採用 **Docs-as-Code（文件即程式碼）** 原則，所有設計與決策文件皆納入 Git 版控，與程式碼同步演進。

```text
project-root/
├── README.md                  # 專案入口：簡介、目前狀態、文件導覽、快速啟動
├── CONTRIBUTING.md            # 協作規範：分支命名、Commit 規則、PR 檢查清單（或併入本檔）
├── api/
│   └── openapi.yaml           # 【介面契約】API 規格定義（前後端對接基準）
└── docs/
    ├── prfaq.md               # 【產品願景】Why & What：目標客群、解決痛點、核心價值
    ├── prd.md                 # 【產品需求】What：功能需求、優先順序、驗收條件（與 PR/FAQ 二擇一為主）
    ├── roadmap.md             # 【版本規劃】Now / Next / Later，定期檢視
    ├── tech-stack.md          # 【技術總表】目前採用的技術棧、版本基準與對應 ADR 索引
    ├── development.md         # 【開發環境】本機環境建置、依賴啟動、環境變數與常用指令
    ├── workflow.md            # 【工作流程】本文件：設計與 GitHub 開發協作規範
    ├── architecture/
    │   ├── overview.md        # 【系統藍圖】整體架構、模組邊界、資料流與未決議題（持續更新）
    │   ├── data-flow.md       # 【資料規格】核心資料流轉、狀態機、錯誤處理與冪等設計
    │   └── 001-xxx-design.md  # 【設計文件】Design Doc：資料模型、流程、替代方案與取捨
    └── adr/                   # 【決策紀錄】Architecture Decision Records（只增不改）
        ├── 0000-template.md
        └── 0001-....md
```

### 各類文件的定位與維護原則

> **PR/FAQ 與 PRD 可二擇一**：兩者都是產品文件，負責撰寫的人通常是 PM。PR/FAQ 是 Amazon 的做法，從「產品上市的新聞稿」倒推，著重 **Why**，用來決定要不要做；PRD 是多數科技公司的做法，著重 **What**，把功能、優先順序與驗收條件寫清楚。專案選一種作為主要產品文件即可；若兩者並存，PR/FAQ 用於立項決策，PRD 在立項通過後展開細節。本專案以 PR/FAQ 為主，`prd.md` 為依 PR/FAQ 改寫的參考範例。

| 文件類型 | 回答的核心問題 | 更新頻率與規則 |
| --- | --- | --- |
| **PR/FAQ** | 我們為誰解決什麼問題？產品長什麼樣子？這版不做什麼？ | **極少變動**。除非產品方向重大轉向，否則維持不變。 |
| **PRD** | 要做哪些功能？優先順序和驗收條件是什麼？有哪些非功能需求？ | **隨範圍調整更新**。範圍或優先順序變動時更新，並在版本欄註明。 |
| **Roadmap** | 先做什麼、再做什麼？ | **定期檢視**。每個 Sprint 結束或每月檢視一次，項目移動時在 commit 訊息寫明原因。 |
| **Architecture Overview** | 系統「目前」由哪些元件組成？資料如何流動？還有哪些議題未決？ | **持續演進（Living Doc）**。永遠反映系統當下最新的架構全貌（使用 Mermaid 繪圖）。 |
| **ADR** | 當初「為什麼」選方案 A 而不選方案 B？犧牲了什麼？ | **只增不改（Append-only）**。合併後不修改歷史內容；若未來推翻舊決策，新增一篇新 ADR 並將舊篇狀態標記為 `Superseded`。 |
| **Design Doc** | 已決定的技術要「怎麼組起來」？資料模型和主要流程是什麼？ | **定案後少量修訂**。狀態依序為 Draft → In Review → Approved；實作中發現重大偏差時更新並註明日期。 |
| **Tech Stack & Development** | 專案「現在」用了哪些技術？新環境怎麼跑起來？ | **隨基礎設施變動更新**。每當 ADR 拍板新工具或環境依賴變更時同步更新。 |
| **API / Schema** | 介面參數、回應格式與資料表結構為何？ | **隨功能開發同步更新**。作為開發與測試的具體契約。 |

---

## 2. 階段一：設計與技術決策流程（從 0 到 1）

在新專案啟動或進行重大架構調整時，依循以下順序收斂設計。

### 步驟 1：確立願景與需求

選擇 PR/FAQ 或 PRD 其中一種作為主要產品文件（見第 1 節說明）：

* **PR/FAQ**（`docs/prfaq.md`）：適合產品構想階段、需要說服決策者「為什麼要做」時。
  * 新聞稿：標題、摘要、問題、解決方案、使用者心聲
  * 對外 FAQ：使用者會問的問題
  * 對內 FAQ：技術難點、風險、這版不做什麼、成功指標
* **PRD**（`docs/prd.md`）：適合方向已確定、需要把範圍交代給工程與設計時。建議章節：

  ```markdown
  # [產品名稱] PRD
  - 作者 / 狀態 / 版本 / 最後更新 / 相關文件

  ## 1. 背景與問題
  ## 2. 目標與成功指標          ← 指標要可量測
  ## 3. 目標使用者（角色、Persona、非目標使用者）
  ## 4. 範圍（範圍內／範圍外）   ← 範圍外要寫原因與規劃版本
  ## 5. 功能需求（User Stories）
     - 依功能分組，每條含 ID、優先順序（P0／P1／P2）、User Story、驗收條件
  ## 6. 非功能需求（可用性、效能、安全、隱私、易用性、相容性）
  ## 7. 主要使用者流程
  ## 8. 商業模式
  ## 9. 依賴與限制
  ## 10. 假設與風險
  ## 11. 發布計畫
  ## 12. 未決問題
  ```

  * User Story 格式：「身為 <角色>，我想 <做什麼>，以便 <得到什麼價值>」
  * 優先順序：P0 = 沒有就不能上線；P1 = 應該有，可延到上線後第一版；P2 = 之後的版本
* 不論選哪一種，都要明確寫出**目標使用者、成功指標與「這版不做什麼」**。
* 建立 `docs/roadmap.md`，把「這版不做」的項目放到 Next / Later。

### 步驟 2：撰寫 Architecture Overview v0.1

* 建立 `docs/architecture/overview.md`，內容包含：
  * 系統邊界圖（Mermaid `flowchart`）
  * 主要元件與職責表
  * 核心資料流（Mermaid `sequenceDiagram`）
  * **未決議題表**（議題／狀態／追蹤 Issue）
* 尚未拍板的技術元件標記為 `TBD（#Issue編號）`。
* **先在文件中整理，再開 Issue**：畫圖、走過資料流的過程中冒出的議題，一律先寫進未決議題表，再判斷是否要開 Issue。

### 步驟 3：針對關鍵決策開立 decision Issue

* 未決議題中，凡涉及**高改動成本、跨模組影響或多種可行方案取捨**的項目（如資料庫選型、認證機制、即時推送方式），開立 decision Issue：
  * 標題：`[Decision] <決策主題>`
  * 標籤：`decision`；Milestone：對應版本（如 `v1-mvp`）
  * 內文：背景（引用 PR/FAQ 段落）、要決定的問題、候選方案、評估重點、完成條件
* 把 Issue 編號填回 Overview 的未決議題表與 `TBD`。
* 只是實作細節、不需要跨模組取捨的議題，在表中標註「待 Design Doc 決定」，不開 Issue。

### 步驟 4：開分支撰寫 ADR 並更新藍圖

* **依相依關係排序**：先寫會影響其他決策的項目（如技術棧、雲端平台），再寫依賴它們的項目。
* 每篇 ADR 一個分支、一個 PR，從最新 `main` 切出（如 `docs/6-adr-database`）。
* 新增 `docs/adr/NNNN-<決策主題>.md`，寫明：背景（Context）、考慮選項（Options）、最終決定（Decision）與影響／取捨（Consequences）。
* 需要實驗驗證時，可在 `spike/` 分支寫實驗程式；結論寫進 ADR，實驗程式不合併進 `main`。
* **在同一個 PR 中同步更新**：
  * `docs/architecture/overview.md`：把對應的 `TBD（#編號）` 換成實際技術與 ADR 編號，並更新未決議題表狀態
  * `docs/tech-stack.md`、`docs/development.md`（若已確定環境需求）
* PR 描述欄寫 `Closes #<Issue編號>`，合併後 Issue 自動結案，決策正式生效。

### 步驟 5：撰寫 Design Doc

* **前提**：Overview 中的 decision Issue 都已完成（未決議題表只剩「待 Design Doc 決定」的項目）。
* ADR 回答「用什麼」，Design Doc 回答「怎麼組起來」。
* 範圍建議：
  * 一份整體 MVP Design Doc（如 `docs/architecture/001-mvp-design.md`）
  * 技術難點或跨多個 Epic 的功能，另外寫一份（如訂單合併與冪等）
* 建議章節：

  ```markdown
  # [標題] Design Doc
  - 作者 / 狀態（Draft → In Review → Approved）/ 最後更新日

  ## 1. 背景（Context）
  ## 2. 目標（Goals）
  ## 3. 非目標（Non-goals）
  ## 4. 提案設計（Proposed Design）
     - 資料模型、主要流程、狀態機（Mermaid）
     - API 概要
  ## 5. 替代方案（Alternatives Considered）
  ## 6. 跨領域考量（安全性、隱私、擴展性、成本、監控）
  ## 7. 里程碑（Milestones）
  ## 8. 未解決問題（Open Questions）
  ```

* 第 7 章「里程碑」依 PR/FAQ 的範圍或 PRD 的優先順序（P0／P1）整理交付階段，作為之後開立 Epic 的依據。
* 處理 Overview 中「待 Design Doc 決定」的項目，定案後更新未決議題表。
* 撰寫中若冒出新的重大取捨，回到步驟 2～4：先寫進未決議題表，需要時開 decision Issue。
* Review：寫完放 24 小時後，以 Reviewer 的角度重讀，再合併。

### 步驟 6：API／Schema First

* 依 Design Doc 撰寫 `api/openapi.yaml`，作為前後端的契約，並用來產生 API 文件與型別。
* 撰寫第一版資料庫 migration，Schema 本身就是資料表定義。
* 完成後更新 `docs/architecture/data-flow.md`（狀態機、冪等設計）。

### 進入開發前的檢查

- [ ] Overview 未決議題表中沒有「評估中」的項目
- [ ] Design Doc 狀態為 Approved
- [ ] `api/openapi.yaml` 與第一版 migration 已合併進 `main`

---

## 3. 階段二：Backlog 規劃與開發準備

### Issue 類型與分工

| 類型 | 標籤 | 做什麼 | 產出 | 是否開分支 | 何時關閉 |
| --- | --- | --- | --- | --- | --- |
| decision Issue | `decision` | 技術與方向的決策 | ADR、更新後的架構文件 | 是（`docs/`） | ADR 的 PR 合併後 |
| Epic | `epic` | 定義功能大項的目標與驗收條件，追蹤進度 | 不直接產出 | 否 | 所有 sub-issue 完成、驗收條件全部勾選 |
| sub-issue | 依類型 | 實作 Epic 的一小塊 | 程式碼、測試、順手更新的文件 | 是（`feat/`、`fix/` 等） | 對應 PR 合併後 |
| 基礎建設 | `chore` 或歸入基礎建設 Epic | 專案骨架、CI、部署 | 設定檔、腳本、`development.md` | 是（`chore/`） | 對應 PR 合併後 |

* PR 一律關聯 sub-issue（`Closes #<sub-issue編號>`），不直接關閉 Epic。

### 步驟 1：在 Epic 中撰寫 Backlog 草稿

* 先畫出使用者的操作流程（User Story Mapping），再依流程切成**垂直切片**：每一項都能從頭跑到尾、可示範，而不是「建資料表」「寫 API」這種只做其中一層的工作。
* 在 Epic 內文加入 `## Backlog 草稿`，依「刀」分組：
  * 第一刀：最小可用路徑（Walking Skeleton）
  * 第二刀：補齊 MVP 驗收條件
  * 第三刀：體驗改善
* 每一項約 1～3 天可完成，超過就再切小。

### 步驟 2：排序

依以下三點排序，跨 Epic 時優先打通一條完整路徑，而不是一次做完某個 Epic：

1. **相依關係**：被其他功能依賴的先做。
2. **風險**：最不確定的先做，及早驗證。
3. **價值**：讓產品能「勉強可用」的項目先做。

### 步驟 3：開立 sub-issue（Definition of Ready）

只把接下來 1～2 週要做的項目開成 sub-issue（在 Epic 下方點 **Create sub-issue**）。開立前確認：

- [ ] 驗收條件寫得出來，而且可以測試
- [ ] 相依的決策已定案
- [ ] 大小在 1～3 天內
- [ ] 知道要更新哪些文件（如 `api/openapi.yaml`）

開立後，把 Epic 草稿中對應的那一行改成 sub-issue 連結或刪除，避免兩邊各寫一份。

### 步驟 4：開發基礎建設

開始寫功能前，先完成以下項目（開立 `[Epic] 開發基礎建設` 或數張 `chore` Issue）：

- [ ] 建立前後端專案骨架、確定目錄結構
- [ ] 撰寫 `docs/development.md` 與 `.env.example`
- [ ] 設定 GitHub Actions CI（lint、型別檢查、測試）
- [ ] 建立部署流程，先部署一個最小可運作版本到雲端
- [ ] 更新 `README.md` 的技術棧摘要、目錄結構與快速啟動

部署流程要在開發第一天就打通，不要等功能寫完才第一次部署。

### 看板與 Sprint 節奏

* 使用 GitHub Projects 看板：Backlog → Ready → In Progress → Done，自訂欄位 `Size`（S／M／L）與 `Priority`。
* 以 1 週為一個 Sprint：
  * Sprint 開始：從 Ready 選出本週要做的 sub-issue
  * 每週一次 Backlog Refinement（約 15 分鐘）：補齊 Ready 欄位 1～2 週的工作量，調整 Epic 草稿
  * Sprint 結束：檢視 Roadmap 是否需要調整

---

## 4. 階段三：日常功能開發流程

所有功能開發、Bug 修復與重構皆遵循 **Issue → Branch → Commit → PR → Merge** 循環。

### 步驟 1：建立或認領 GitHub Issue

* 每個獨立任務對應一張 Issue，寫清楚**目標背景、實作範圍與驗收條件（Acceptance Criteria）**。
* 功能開發的 Issue 應為某個 Epic 的 sub-issue，並歸入對應的 Milestone（如 `v1-mvp`）。
* *例外*：極小的文字錯字或數分鐘可完成的微調，可直接開分支處理，不強制先建 Issue。

### 步驟 2：建立開發分支（Branching）

永遠從最新的 `main` 分支切出工作分支，並帶上對應的 Issue 編號：

```bash
git checkout main
git pull origin main
git checkout -b feat/12-user-authentication
```

#### 分支命名慣例

* `feat/<issue編號>-<簡短描述>`：新功能開發（例：`feat/12-user-authentication`）
* `fix/<issue編號>-<簡短描述>`：Bug 修復（例：`fix/18-token-expiry-error`）
* `docs/<issue編號>-<簡短描述>`：純文件、ADR 或 Design Doc 更新（例：`docs/5-adr-cache-strategy`）
* `refactor/<issue編號>-<簡短描述>`：程式碼重構（不改變外部行為）
* `chore/<issue編號>-<簡短描述>`：建置腳本、CI/CD、套件升級或專案設定
* `spike/<issue編號>-<簡短描述>`：為了做決策的實驗程式，不合併進 `main`

### 步驟 3：小步提交與 Commit 訊息規範

開發過程中保持小粒度、語意清楚的 Commit，方便 Review 與未來回溯。建議採用 **Conventional Commits** 格式：

```text
<type>(<scope>): <簡短說明>

[選填：詳細說明修改原因與影響]
```

* 常用 `type`：`feat`（新功能）、`fix`（修錯）、`docs`（文件）、`refactor`（重構）、`test`（測試）、`chore`（雜項／建置）。
* 範例：`feat(auth): implement JWT access and refresh token flow`

### 步驟 4：同步更新相關文件（Definition of Done）

在發出 PR 前，確認本次程式碼異動是否影響既有文件，**務必在同一個分支與 PR 中順手更新**，不另開「以後補文件」的工單：

* 新增或修改 API → 更新 `api/openapi.yaml`
* 新增或修改資料表 → 新增 migration
* 新增環境變數、套件或啟動指令 → 更新 `docs/development.md` 與 `.env.example`
* 調整跨模組架構或資料流 → 更新 `docs/architecture/overview.md` 或 `data-flow.md`
* 實作與 Design Doc 有重大偏差 → 更新 Design Doc 並註明日期
* 推翻既有重大技術決策 → 新增 `docs/adr/XXXX-*.md` 並更新舊 ADR 狀態

### 步驟 5：發起 Pull Request（PR）與合併

1. 推送分支至 GitHub 並建立 Pull Request（未完成時可先發 **Draft PR**）：

   ```bash
   git push -u origin feat/12-user-authentication
   ```

2. **PR 描述欄必填要素**：
   * **關聯 Issue**：使用 `Closes #<編號>`（或 `Fixes #<編號>`），讓 PR 合併時自動關閉對應 Issue。
   * **變更摘要**：簡述本次改動內容、驗證方式與注意事項。

3. **合併前檢查清單（PR Checklist）**：
   - [ ] 本地與 GitHub Actions CI（編譯、Linter、單元／整合測試）全數通過。
   - [ ] 沒有誤提交機密資訊（API Key、`.env`、密碼）或暫存雜檔。
   - [ ] 對應的 API 規格、環境說明或架構文件已同步更新。

4. **Merge 與清理**：
   * 確認無誤後合併回 `main`（建議使用 `Squash and merge` 保持主線歷史整潔，或依團隊設定使用 `Merge commit`）。
   * 合併完成後刪除遠端與本地已合併的功能分支。

---

## 5. 決策判斷速查表（什麼時候該寫什麼？）

| 遇到的情境 | 是否開 Issue | 分支前綴 | 需更新的文件 |
| --- | --- | --- | --- |
| 畫架構圖或寫設計時冒出新的議題 | 先不開 | — | 寫進 `architecture/overview.md` 的未決議題表，再判斷是否開 decision Issue |
| 決定核心架構、資料庫、通訊協定等重大選型 | **是**（`decision`） | `docs/` | 新增 `adr/` + 更新 `architecture/overview.md`、`tech-stack.md` |
| 為了做決策需要寫實驗程式 | 沿用 decision Issue | `spike/` | 結論寫進 ADR，程式不合併 |
| ADR 都完成，開始設計整體或複雜功能 | 是 | `docs/` | 新增 `architecture/NNN-*-design.md`，更新未決議題表 |
| 規劃一個功能大項 | **是**（`epic`） | 不開分支 | 在 Epic 內文撰寫 Backlog 草稿 |
| 開發新業務功能（如登入、匯出報表） | **是**（Epic 的 sub-issue） | `feat/` | 視需要更新 `api/`、migration、`development.md` |
| 專案骨架、CI、部署設定 | **是**（`chore`） | `chore/` | `development.md`、`README.md` |
| 修復系統錯誤或異常行為 | **是** | `fix/` | 若涉及行為規格變更則更新對應文件 |
| 開發途中發現原選型踩雷，決定更換技術方案 | **是**（`decision`） | `docs/` 或 `refactor/` | 新增 `adr/`（標記舊 ADR 為 `Superseded`）+ 更新 `tech-stack.md`、`development.md` |
| 調整函式命名、區域變數或單一檔案內部重構 | 視規模而定 | `refactor/` | 無需更新架構文件 |