# 我的遊戲廳 — Architecture Overview

- **作者**：Cheyu Liu
- **狀態**：Draft v0.1
- **最後更新**：2026-12-31（加入 21 點規則 Design Doc 草稿）
- **相關需求**：[`docs/prd.md`](../prd.md)、[`docs/roadmap.md`](../roadmap.md)
- **工作流程**：[`docs/workflow.md`](../workflow.md)

## 1. 系統目標與邊界

本文件描述首版 MVP 的目前架構藍圖：玩家透過瀏覽器瀏覽遊戲廳、註冊或登入、進入 21 點、選擇賭桌加入，並完成一局遊戲。

首版的系統邊界包含：

- 靜態前端
- 遊戲
- API
- Websocket（Realtime）即時通訊
- 帳號與身分識別
- 遊戲對局狀態
- 戰績
- 遊戲目錄資料
- 廣告版位
- AWS 部署
- CI/CD 
- 可觀測性
- CDN

尚未納入首版:

- 社群、好友
- 公頻
- 付費與虛擬貨幣

由 Roadmap 的 Later 事項追蹤。

## 2. 技術方向

目前方向參考專案現況與 README：

| 層級 | 目前方向 | 決策狀態 |
| --- | --- | --- |
| Web 前端 | TypeScript、Vue.js、Nuxt.js | 方向已列出；正式決策以 ADR 確認 |
| 靜態部署 | S3、CloudFront、Route 53、ACM | 方向已列出；正式決策以 ADR 確認 |
| API／遊戲服務 | Go、AWS Lambda（arm64）、API Gateway HTTP API | 提議中（[ADR-0003](../adr/0003-部署環境的選擇.md)、#4）；首版不使用 Gin |
| 資料儲存 | DynamoDB | 方向已列出；正式決策以 ADR 確認 |
| 即時通訊 | API Gateway WebSocket API + Lambda | 提議中（[ADR-0005](../adr/0005-WebSocket方案的選擇.md)、#5）；單人與多人對局共用；訊息格式待 Design Doc 決定 |
| 回合計時 | SQS 延遲訊息 + Lambda | 提議中（[ADR-0006](../adr/0006-對局狀態保存與斷線恢復.md)、#6）；用於回合逾時，以及機器人與莊家的逐步動作 |
| 帳號 | Email／密碼與 Google 登入 | MVP 候選方案；身分提供方式待決策 |
| 部署／交付 | GitHub Actions、Docker | 方向已列出；正式流程待設計 |

> 上表是目前技術方向，不代表已完成正式 ADR 決策。正式決策完成後，應更新此表與對應 ADR 編號。

## 3. 系統邊界圖

```mermaid
flowchart LR
    Player[桌面／手機瀏覽器]
    Admin[開發者／管理者]

    subgraph Client[前端]
        Nuxt[Nuxt Web App]
    end

    subgraph Edge[Web 與 CDN]
        CF[CloudFront]
        S3[S3 靜態資產]
        DNS[Route 53]
    end

    subgraph AWS[AWS 應用環境]
        API[Go Lambda API 服務<br/>API Gateway HTTP API]
        Realtime[即時對戰連線<br/>API Gateway WebSocket API]
        Game[21點遊戲引擎與對局狀態]
        Auth[認證服務／身分整合]
        Dynamo[(DynamoDB)]
    end

    Ad[廣告服務]

    Player --> DNS
    DNS --> CF
    CF --> S3
    CF --> Nuxt
    Nuxt -->|HTTPS REST| API
    Nuxt -->|WebSocket| Realtime
    Nuxt -->|登入流程| Auth
    Nuxt --> Ad

    API --> Auth
    API --> Dynamo
    API --> Game
    Realtime --> Game
    Game --> Dynamo
    Admin -->|部署／遊戲狀態管理 TBD| API

```

## 4. 主要元件與職責

| 元件 | 首版職責 | 不負責的範圍 |
| --- | --- | --- |
| Nuxt Web App | 遊戲廳瀏覽、登入狀態、21 點操作介面、廣告版位呈現 | 權威遊戲規則與帳號密碼儲存 |
| S3／CloudFront | 提供前端資產、路由與 CDN 快取 | 動態 API、對局運算 |
| Go Lambda API | 遊戲目錄、帳號與戰績 API、賭桌列表、管理操作 | 不直接處理所有即時協定細節；實作依 ADR 確認 |
| 認證元件 | Email／密碼與 Google 登入流程、登入狀態、受保護資源驗證 | 帳號刪除及進階帳號治理；首版仍待決策 |
| 遊戲引擎／對局服務 | 維護 21 點對局生命週期、玩家動作、結果與斷線／離開規則入口 | 玩家社交、公頻與遊戲規則以外的平台功能 |
| 即時連線元件 | 接收玩家動作，並透過 API Gateway WebSocket API 逐一推播對局狀態給同桌玩家 | 多款遊戲共用協定細節仍待 Design Doc 確認 |
| DynamoDB | 儲存遊戲目錄、帳號／玩家關聯、戰績及必要對局狀態 | 不承諾複雜交易或分析工作負載 |
| 廣告服務 | 提供桌機、手機與場景切換廣告版位 | 廣告不可用時不得阻擋遊戲流程 |
| 部署與 CI／CD | 建置、測試、發布前後端並部署到公開環境 | 暫不包含藍綠部署或多區域容災 |

## 5. 核心資料流

### 5.1 遊戲廳與開始遊戲

```mermaid
sequenceDiagram
    actor Player as 玩家
    participant Web as Nuxt Web App
    participant CDN as S3 / CloudFront
    participant API as Go Lambda API
    participant Store as DynamoDB

    Player->>CDN: 開啟遊戲廳
    CDN-->>Player: 回傳前端資產
    Player->>API: 載入遊戲目錄與可用狀態
    API->>Store: 讀取遊戲與遊玩人數資訊
    Store-->>API: 回傳遊戲資料
    API-->>Player: 回傳遊戲清單

    Player->>API: 選擇可玩的遊戲
    API->>Store: 查詢登入／戰績需求
    Store-->>API: 回傳必要資料
    API-->>Web: 回傳遊戲進入結果

    alt 未登入且需要提示
        Web-->>Player: 提示登入可保留戰績
    else 已登入
        Web-->>Player: 顯示可進入遊戲狀態
    end

    Player->>Web: 從賭桌列表選擇賭桌
```

### 5.2 21 點多人對戰

```mermaid
sequenceDiagram
    actor PlayerA as 玩家 A
    actor PlayerB as 玩家 B
    participant Web as Nuxt Web App
    participant WS as 即時連線元件
    participant Engine as 21點遊戲引擎
    participant Store as DynamoDB

    PlayerA->>Web: 選擇空桌坐下
    Web->>WS: 連線並入座
    WS->>Engine: 建立牌桌並開始下注階段
    Engine->>Store: 儲存對局必要狀態

    PlayerB->>Web: 從列表選擇同一張賭桌
    Web->>WS: 入座
    WS->>Engine: 檢查空位並加入玩家
    Engine-->>WS: 廣播目前對局狀態
    WS-->>Web: 更新玩家畫面

    loop 玩家操作
        PlayerA->>Web: 提出遊戲動作
        Web->>WS: 傳送動作
        WS->>Engine: 驗證並套用動作
        Engine->>Store: 更新必要對局／戰績狀態
        Engine-->>WS: 廣播新狀態
    end

    Engine->>Store: 儲存對局結果與戰績
    Engine-->>WS: 廣播對局結果
    WS-->>Web: 顯示結果
```

### 5.3 帳號與戰績

```mermaid
sequenceDiagram
    actor Player as 玩家
    participant Web as Nuxt Web App
    participant Auth as 身分驗證元件
    participant API as Go Lambda API
    participant Store as DynamoDB

    Player->>Web: 選擇註冊或登入
    Web->>Auth: Email／密碼或 Google 登入流程
    Auth-->>Web: 回傳身分驗證結果
    Web->>API: 傳送驗證後的身分識別資訊
    API->>Store: 建立／查詢玩家與戰績關聯
    Store-->>API: 回傳玩家資料
    API-->>Web: 回傳登入後狀態

    alt 登出
        Player->>Web: 登出
        Web->>Auth: 結束登入狀態
        Auth-->>Web: 登出完成
    end
```

## 6. 身分、資料與操作邊界

### 6.1 權限

首版至少區分：

- **訪客**：瀏覽遊戲廳、查看可玩／尚未開放狀態。
- **玩家**：註冊／登入、進入遊戲、選擇賭桌加入、查閱戰績。
- **開發者／管理者**：上架遊戲、更新遊戲狀態及維護部署與廣告設定。

### 6.2 資料分類

| 資料類型 | 初步儲存位置 | 首版注意事項 |
| --- | --- | --- |
| 玩家身分識別 | 認證服務／資料儲存 | Email 與玩家 ID；密碼不得由遊戲業務服務直接管理或記錄 |
| 玩家戰績 | DynamoDB | 草稿：勝負統計長期保留，牌局明細保留 30 天（[21 點規則 Design Doc](001-blackjack-rules-design.md)）；資料模型待 #7，帳號刪除流程未定 |
| 遊戲目錄與狀態 | DynamoDB | 需區分可玩、尚未開放及遊戲內容 |
| 進行中對局 | DynamoDB（提議中，[ADR-0006](../adr/0006-對局狀態保存與斷線恢復.md)、#6） | 以 `version` 條件寫入避免覆蓋；重連時回傳目前牌局，並移除牌堆與莊家暗牌 |
| 遊戲規則設定 | 於遊戲引擎／設定存放 TBD | 21 點細則見 [21 點規則 Design Doc](001-blackjack-rules-design.md)（草稿） |
| 廣告設定 | 廣告服務／環境設定 TBD | 不得遮住操作且支援不可載入降級 |

## 7. 可靠性與錯誤處理

- 前端與 API 應有明確的載入、錯誤與離線提示。
- 廣告載入失敗不得阻擋遊戲廳或遊戲進入。
- 異常斷線時，玩家應依 21 點規則繼續、判定結束或無法重新進入；詳細規則見 [21 點規則 Design Doc](001-blackjack-rules-design.md)（草稿）。
- 對局操作應由伺服端驗證，避免瀏覽器單方面修改對局結果。
- API 與遊戲狀態更新需考慮重試與冪等性；具體實作在 Design Doc 與 data-flow 文件定案。
- 首版優先建立可觀測性與錯誤紀錄，不承諾多區域高可用或完整 SLA。

## 8. 跨領域考量

- **安全性**：使用 HTTPS、身分驗證、伺服端權限驗證、密鑰與環境變數管理。
- **隱私**：僅收集首版必要的 Email、玩家 ID 與戰績；帳號刪除與資料保留機制仍待決策。
- **效能**：PRD 預期等待最多 10 秒（指系統回應，不含等待下一局開始的時間）；首版同時遊玩人數為平均 20 人、尖峰 50 人（21 點固定 10 桌）；架構容量仍以 ADR-0004 的尖峰 100 人、突發 300 人估算，每位玩家每秒約 0.8 則訊息（見 [ADR-0004](../adr/0004-首版流量基準與即時通訊費用評估.md)）。
- **成本**：月費目標約 20 美元；首版採用 Lambda + API Gateway，可接受平均同時在線約 6 人以內，超過時依 [ADR-0003](../adr/0003-部署環境的選擇.md) 重新評估 EC2（最多開到 t4g.small）。需對 Lambda、API Gateway、資料庫、流量、廣告與日誌費用進行預算監控。
- **部署**：前端與後端需有可重現的發布流程，並於開發第一天先部署 Walking Skeleton。
- **監控**：至少記錄 API 錯誤、對戰失敗、部署版本與 AWS 費用；告警閾值待定。

## 9. 未決議題

在正式開立 decision Issue 前，議題先記錄於本表。涉及高改動成本、跨模組影響或多方案取捨者，應依工作流程開立 `decision` Issue。

| 議題 | 目前狀態 | 決策影響 | 追蹤 Issue |
| --- | --- | --- | --- |
| 採用 EC2 + Go/Gin、Serverless 或其他部署模式 | 提議中（[ADR-0003](../adr/0003-部署環境的選擇.md)：Go + Lambda + API Gateway） | 服務部署、成本、擴展與維運方式 | [#4](https://github.com/liucheyu/my-mini-game-center/issues/4) |
| DynamoDB 資料模型與分區鍵設計 | 評估中 | 玩家、對局、戰績的讀寫與一致性 | [#7](https://github.com/liucheyu/my-mini-game-center/issues/7) |
| Email／密碼與 Google 登入的正式整合方案 | 評估中 | 帳號流程、密碼處理與第三方身分驗證 | [#10](https://github.com/liucheyu/my-mini-game-center/issues/10) |
| WebSocket 部署方式與連線容量 | 提議中（[ADR-0005](../adr/0005-WebSocket方案的選擇.md)：API Gateway WebSocket API + Lambda） | 即時對戰、斷線重連與 API Gateway WebSocket 配置 | [#5](https://github.com/liucheyu/my-mini-game-center/issues/5) |
| 進行中對局與斷線恢復的保存策略 | 提議中（[ADR-0006](../adr/0006-對局狀態保存與斷線恢復.md)：DynamoDB + `version` 條件寫入 + SQS 延遲訊息） | 重啟、重連、資料一致性與使用者體驗 | [#6](https://github.com/liucheyu/my-mini-game-center/issues/6) |
| 21 點完整規則與結果判定 | 草稿待確認（[21 點規則 Design Doc](001-blackjack-rules-design.md)） | 遊戲引擎、狀態機與自動化測試 | — |
| 廣告服務、版位與政策設定 | 評估中 | 前端版位、載入失敗降級與營運合規 | [#12](https://github.com/liucheyu/my-mini-game-center/issues/12) |
| 戰績保存範圍、帳號刪除與資料保留 | 保存範圍與期限：草稿待確認（[21 點規則 Design Doc](001-blackjack-rules-design.md)）；帳號刪除流程：待 Design Doc 決定 | 儲存欄位、API、隱私與成本 | — |
| 同時線上人數與效能基準 | 提議中（[ADR-0004](../adr/0004-首版流量基準與即時通訊費用評估.md)） | 部署規格、負載測試與成本 | [#3](https://github.com/liucheyu/my-mini-game-center/issues/3) |
| 管理者上架／更新遊戲狀態的正式流程 | 待 Design Doc 決定 | 權限、審核與管理介面範圍 | — |
| 前端渲染模式（Nuxt SSG／SSR）與 S3 靜態部署的相容性 | 評估中 | 前端部署方式、SEO、廣告審核 | [#8](https://github.com/liucheyu/my-mini-game-center/issues/8) |
| IaC 工具（CDK／SAM／Terraform）與 CI/CD 部署流程 | 評估中 | Walking Skeleton、部署可重現性 | [#9](https://github.com/liucheyu/my-mini-game-center/issues/9) |
| 可觀測性與 AWS 費用監控 | 評估中 | 錯誤追蹤、告警閾值、預算控管 | [#11](https://github.com/liucheyu/my-mini-game-center/issues/11) |

## 10. 首版交付範圍

- 產品需求：`LOBBY-01`、`GAME-01`、`AUTH-01`、`ADS-01`
- 必要交付：遊戲廳、21 點單人／多人流程、帳號登入、公開部署
- 先決條件：技術架構決策、21 點規則、API／Schema、資料模型與部署流程
- MVP 完成判準：玩家可透過公開網址完成一場遊戲並看到結果；多人可在同一張賭桌完成對戰；廣告不可用時不影響遊戲使用

## 11. Architecture Overview 維護規則

- 隨 ADR、Design Doc 或實作變更同步更新。
- 技術元件拍板後，以 `ADR 編號 + Issue 編號` 取代對應 TBD。
- 未決議題不得直接留在 Overview 並持續停留在「評估中」；需開立 decision Issue 或改標為待 Design Doc 決定。
- 實作與本文件重大偏差時，更新本文件並註明版本與日期。
