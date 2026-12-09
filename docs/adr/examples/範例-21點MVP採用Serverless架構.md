# ADR 範例：21 點 MVP 採用 Lambda + API Gateway WebSocket + DynamoDB

> 這是一份 **教學用範例**，示範一份完整的 ADR 長什麼樣子。
> 範本請見 [`../0000-template.md`](../0000-template.md)，寫法說明請見 [`../README.md`](../README.md)。

- **狀態**：已採用
- **日期**：2026-12-09
- **決策者**：Cheyu
- **相關 ADR**：無

## 背景

「我的遊戲廳」第一款要上架的遊戲是 21 點，需要支援多位玩家在同一桌連線對戰。

目前的限制條件：

- **預算很低**：平台免費，收入只靠廣告，AWS 費用要盡量壓低，最好沒人玩的時候幾乎不花錢。
- **一個人開發與維運**：沒有時間管理伺服器、打 patch、處理擴展。
- **流量未知**：剛上線可能只有零星玩家，但也可能某天突然被分享而爆量。
- **遊戲特性**：21 點是 **回合制**，玩家每幾秒才有一個動作（要牌、停牌），不需要每秒幾十次的狀態同步。
- **學習目標**：這個專案同時是學習 AWS Serverless 的教材。

## 決策考量

1. 閒置時的成本要接近零
2. 不需要管理伺服器
3. 能支援即時推播（某位玩家出牌後，同桌其他人要立刻看到）
4. 能自動擴展
5. 架構能當成 Serverless 的學習範例

## 考慮過的選項

### 選項 A：Lambda + API Gateway WebSocket API + DynamoDB

- 玩家透過 API Gateway 的 WebSocket API 連線，每個動作（`$connect`、`joinTable`、`hit`、`stand`、`$disconnect`）觸發對應的 Lambda（Go）。
- 遊戲桌狀態與連線 ID 存在 DynamoDB；Lambda 處理完後，透過 API Gateway Management API 推播給同桌玩家。

- 優點：
  - 完全按用量計費，沒人玩時幾乎是 0 元
  - 不用管伺服器，自動擴展
  - 回合制遊戲的請求頻率低，很適合「一個事件觸發一次函式」的模型
- 缺點：
  - Lambda 是無狀態的，每個動作都要從 DynamoDB 讀寫遊戲狀態
  - 需要處理冷啟動（Go 的冷啟動相對快，影響不大）
  - WebSocket 連線有閒置逾時與最長連線時間限制，前端要做斷線重連

### 選項 B：ECS Fargate 長駐伺服器 + ElastiCache（Redis）

- 遊戲伺服器常駐記憶體保存遊戲桌狀態，用 Redis 做跨容器的狀態共享與 pub/sub。

- 優點：
  - 狀態放在記憶體，延遲最低
  - 適合高頻率即時同步的遊戲
- 缺點：
  - 就算沒人玩，Fargate 任務和 ElastiCache 節點也一直在計費
  - 需要自己處理擴展、健康檢查、部署
  - 對回合制的 21 點來說是殺雞用牛刀

### 選項 C：EC2 自架伺服器

- 優點：最便宜的固定費用、完全掌控
- 缺點：要自己管作業系統、安全更新、擴展與可用性，與「一個人維運」的限制衝突，也不符合學習 Cloud Native 的目標

## 決策

選擇 **選項 A：Lambda + API Gateway WebSocket API + DynamoDB**。

細節如下：

- **後端**：Go 撰寫 Lambda，每種 WebSocket route 對應一個 handler。
- **DynamoDB**：
  - 使用 **隨需（On-Demand）計費**，流量未知時不用預估容量。
  - 採用 **單一資料表設計（Single-Table Design）**，遊戲桌、玩家、連線都放在同一張表，用 `PK` / `SK` 區分，例如：
    | PK | SK | 用途 |
    | --- | --- | --- |
    | `TABLE#abc123` | `META` | 遊戲桌狀態（牌堆、目前輪到誰） |
    | `TABLE#abc123` | `PLAYER#u42` | 桌上玩家的手牌與籌碼 |
    | `CONN#xyz789` | `META` | WebSocket 連線 ID 對應的玩家與桌號 |
  - 開啟 **TTL**，讓結束的牌局與斷線的連線資料自動過期刪除，不用另外寫清理程式。
- **前端**：Nuxt 產生靜態網站，部署在 **S3 + CloudFront**。

**刻意延後的決定**：ECS Fargate 與 ElastiCache 等到開發 **坦克車對戰** 這類高頻即時遊戲時再評估，到時候另外寫一份 ADR。

這個選擇滿足了全部五項決策考量：閒置成本接近零、免管伺服器、WebSocket 支援即時推播、自動擴展，而且每個元件都是 Serverless 的經典服務，很適合當教材。

## 影響

### 好處

- 上線初期的 AWS 費用很可能落在免費方案額度內
- 不需要任何伺服器維運
- 架構清楚，每個 Lambda 只做一件事，容易寫成學習文件

### 代價與風險

- 每個動作都要讀寫 DynamoDB，延遲比記憶體狀態高（約數十毫秒），但對回合制遊戲可以接受
- 多位玩家同時操作同一桌時可能發生競爭寫入，需要用 DynamoDB 的 **條件寫入（Condition Expression）** 或版本號做樂觀鎖
- 單一資料表設計需要先想清楚存取模式，之後要改比較麻煩
- 同一套架構 **不適合** 坦克車對戰這類每秒需要大量同步的遊戲

### 後續待辦

- 建立 IaC（CDK 或 SAM）定義 WebSocket API、Lambda 與 DynamoDB
- 前端實作斷線重連
- 寫一份 DynamoDB 存取模式（Access Patterns）文件
- 開發坦克車對戰前，新增一份 ADR 評估 Fargate + ElastiCache

## 參考資料

- [API Gateway WebSocket API 說明](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api.html)
- [DynamoDB 隨需容量模式](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html)
- [DynamoDB TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
- Alex DeBrie，《The DynamoDB Book》（單一資料表設計）
