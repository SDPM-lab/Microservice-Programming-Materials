# Microservice-Programming-Materials

微服務程式設計課程的範例程式碼。請照對應章節與資料夾的 README 進行操作。

> **狀態：** 2023 年秋季課程教材，最後一次提交為 2023-12-08，之後未再維護。

## 內容

| 資料夾 | 說明 |
| --- | --- |
| [`Ch3/`](Ch3/README.md) | 從 PHP 呼叫其他服務的 HTTP API：分別用 Guzzle 7 與 Anser-Action 呼叫同一個公開資料 API |
| [`Demo_Service/`](Demo_Service/) | 以 CodeIgniter 4 + [Anser](https://github.com/SDPM-lab/Anser) 撰寫的「建立訂單」示範服務，示範逐一呼叫 Action、Orchestrator 編排，以及 Saga 補償 |

## Ch3：Request to service

需要 PHP 與 Composer。

```bash
cd Ch3/Action
composer install

# 以 Guzzle 7 發送請求
php Guzzle.php

# 以 Anser-Action 發送同樣的請求
php Anser-Action.php
```

兩支程式都會向台中市政府資料開放平台的一個 OpenData API 取得 1 筆資料並印出結果，方便比較兩種寫法（`Ch3/Action/composer.json` 需要 `guzzlehttp/guzzle` 與 `sdpmlab/anser-action`）。

## Demo_Service：建立訂單的服務編排

### 前置條件

- Docker 與 Docker Compose
- 已建立 `anser_project_network` 網路：
  ```bash
  docker network create anser_project_network
  ```
- 同一個網路上需有三個後端服務，名稱與位址設定在 `Demo_Service/app/app/Anser/Config/ServiceList.php`：
  - `user-service:8080`（登入、使用者資訊、錢包扣款）
  - `production-service:8080`（商品資訊、扣庫存）
  - `order-service:8080`（建立訂單，例如 [SDPM-lab/Order_service](https://github.com/SDPM-lab/Order_service)）

### 啟動

```bash
cd Demo_Service
docker compose up -d
```

容器 `demo-service`（`webdevops/php:8.1`）會執行 `app/start_service.sh`：安裝 Composer 套件、初始化並以 CodeIgniter4-Burner 的 RoadRunner 啟動服務，對外連接埠為 `8084`。

`docker-compose.yml` 目前啟用的是 **Windows** 版的 `command`（會先移除 `start_service.sh` 的 `\r` 換行字元）；在 Mac / Linux 上可改用檔案中註解的 Mac 版 `command`。

### API

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| `GET` | `/api/v1/createOrderByAction` | 依序呼叫 5 個 Action：登入 → 取得商品 → 扣庫存 → 建立訂單 → 錢包扣款 |
| `GET` | `/api/v1/createOrderByAnser` | 以 `UserLoginOrchestrator` 與 `CreateOrderOrchestrator` 編排同樣的流程，扣庫存、建立訂單、扣款三步驟在 `CreateOrderSaga` 交易中執行 |
| `GET` | `/api/v1/createOrderSaga` | 與上一個相同，但購買數量極大，用來觸發失敗並示範補償（回補庫存、刪除訂單、退回扣款） |

`Demo_Service/Demo Service.postman_collection.json` 收錄了 `createOrderByAction` 的請求。

### 程式位置

```
Demo_Service/app/app/
├── Controllers/CreateOrder.php           # 三個 API 的進入點
└── Anser/
    ├── Config/ServiceList.php            # 後端服務位址
    ├── Services/                         # UserService、ProductionService、OrderService
    ├── Orchestrators/                    # UserLoginOrchestrator、CreateOrderOrchestrator
    │   └── Sagas/CreateOrderSaga.php     # 補償方法
    ├── Filters/                          # Action 的成功／失敗處理
    └── Logs/                             # Action 錯誤紀錄
```

`Demo_Service/README.md` 是 CodeIgniter 4 App Starter 原本附帶的說明。
