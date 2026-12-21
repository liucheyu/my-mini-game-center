# 我的遊戲廳

我的遊戲廳是一個免費的Web遊戲平台，遊戲平台中將匯集輕量又有趣線上連線對戰遊戲，像是21點、比大小等撲克牌遊戲，以及坦克車對戰等小遊戲。

此專案除了讓大家免費完遊戲外，會搭配學習文件，讓我自己以及想學習AWS Serverless等Cloud Native的朋友們，以起學習，精進實力。

此專案上線時，會搭配廣告欄位，畢竟是免費遊戲，至少靠點廣告費打平AWS的使用費用。
會盡量不影響遊玩體驗的情況下放置廣告。

再來是遊戲會每隔一段時間一款一款上架，未來會開設留言板，讓廣大喜愛網頁小遊戲的玩家們，留言希望上架的遊戲。


## 目前狀態: 
剛開專案，文件整理中

## 技術線
server端: Go（AWS Lambda）
client端: Typescript, Vuejs, Nuxt.js, 

## 部屬環境

### server端:
AWS Lambda + API Gateway（HTTP API、WebSocket API），見 [ADR-0003](docs/adr/0003-部署環境的選擇.md)

### 資料庫
DynamoDB

### client端
    - S3 + CloudFront, Route 53, ACM

### 部屬
- github actions
- docker
- 









