# MCP Web Search

一個為 Model Context Protocol (MCP) 設計的網路搜尋伺服器，使用 Brave Search API 提供高品質的網路搜尋服務。專為 LLM 優化，提供簡潔而強大的搜尋功能。

## 功能特色

- 🔍 **Brave Search API**: 高品質的網路搜尋服務，支援免費額度
- 🎯 **專注核心功能**: 專為 LLM 設計的 `web_search` 工具
- 🛡️ **完整參數驗證**: 使用 Zod 進行嚴格的參數驗證
- ⚙️ **靈活設定**: 支援環境變數設定各種搜尋參數
- 🌍 **國際化支援**: 支援不同地區和語言設定

## 安裝與設定

### 1. 安裝依賴
```bash
npm install
```

### 2. 設定環境變數
複製 `.env.example` 到 `.env` 並填入您的 API 金鑰：

```bash
cp .env.example .env
```

編輯 `.env` 檔案：
```env
# Brave Search API 金鑰 (必須)
BRAVE_API_KEY=your_brave_api_key_here

# 可選設定
DEFAULT_COUNT=10
DEFAULT_SAFE_SEARCH=moderate
DEFAULT_REGION=US
```

### 3. 建置專案
```bash
npm run build
```

## 使用方式

### 開發模式
```bash
npm run dev
```

### 生產模式
```bash
npm start
```

### 在 MCP 客戶端中使用

#### Claude Desktop
在您的 MCP 客戶端設定中添加此伺服器：

```json
{
  "name": "web-search",
  "command": "node",
  "args": ["/path/to/mcp-web-search/dist/index.js"]
}
```

#### Open WebUI 整合

使用 `mcpo` 將 MCP Server 轉換為 HTTP API 供 Open WebUI 使用：

##### 1. 安裝 mcpo
```bash
pip install mcpo
# 或使用 uv 安裝（推薦）
uv add mcpo
```

##### 2. 啟動 HTTP API 服務
```bash
# 在專案目錄下執行
# --api-key: 設定 API 認證金鑰，用於保護 HTTP 端點安全性
mcpo --port 8000 --api-key "your-secret-key" -- node dist/index.js
```

**API Key 說明:**
- 用於保護您的搜尋 API 免於未授權訪問
- Open WebUI 需要提供此金鑰才能使用搜尋功能
- 建議使用強金鑰，例如: `openssl rand -base64 32`

##### 3. API 地址
- **基本 URL**: `http://localhost:8000`
- **文檔**: `http://localhost:8000/docs`
- **OpenAPI 規格**: `http://localhost:8000/openapi.json`

##### 4. Open WebUI 配置
在 Open WebUI 中添加外部 API：

```json
{
  "name": "Web Search",
  "url": "http://localhost:8000",
  "headers": {
    "Authorization": "Bearer your-secret-key"
  }
}
```

##### 5. 使用記憶顯示檔案配置
建立 `mcpo-config.json` 來管理多個 MCP 服務：

```json
{
  "servers": {
    "web-search": {
      "command": "node",
      "args": ["dist/index.js"],
      "description": "Brave Search API for web searches"
    }
  },
  "api_key": "your-secret-key",
  "port": 8000
}
```

使用配置檔啟動：
```bash
mcpo --config mcpo-config.json
```

## API 參考

### web_search
執行一般網路搜尋

**參數:**
- `query` (string, 必須): 搜尋查詢字串
- `count` (number, 可選): 結果數量 (1-50，預設：10)
- `offset` (number, 可選): 結果偏移量 (預設：0)
- `safeSearch` (string, 可選): 安全搜尋等級 ('strict' | 'moderate' | 'off')
- `country` (string, 可選): 搜尋國家 (ISO 3166-1 alpha-2，如：'us', 'tw', 'jp')
- `searchLang` (string, 可選): 搜尋語言 (如：'en', 'zh-hant', 'zh-hans', 'ja')
- `freshness` (string, 可選): 結果時效性 ('day' | 'week' | 'month')


## 環境變數設定

| 變數名稱 | 描述 | 預設值 |
|---------|------|--------|
| `BRAVE_API_KEY` | Brave Search API 金鑰 (必須) | - |
| `DEFAULT_COUNT` | 預設搜尋結果數量 | 5 |
| `DEFAULT_SAFE_SEARCH` | 預設安全搜尋等級 | 'moderate' |
| `DEFAULT_REGION` | 預設搜尋地區 | 'US' |
| `REQUEST_TIMEOUT` | API 請求逾時 (毫秒) | 10000 |

## 部署架構

### MCP 原生模式 (Claude Desktop)
```
┌─────────────────────┐
│    Claude Desktop   │
│    (MCP Client)     │
└─────────┬───────────┘
          │ stdio
┌─────────┼─────────────┐
│ MCP Web Search Server │
└───────────────────────┘
```

### Open WebUI 模式 (mcpo 轉換)
```
 ┌─────────────────┐    HTTP    ┌───────────────────┐ 
 │   Open WebUI    │◄──────────►│        mcpo       │ 
 │                 │  Port 8000 │(MCP→HTTP convert) │ 
 └─────────────────┘            └─────────┬─────────┘ 
                                          │             
                                        stdio          
                                          │            
                                ┌─────────▼─────────┐ 
                                │   MCP Web Search  │ 
                                │    (MCP Server)   │ 
                                └───────────────────┘
```

## 故障排除

### MCP Server 問題

**程式不啟動**
```bash
# 確認節點版本
node --version  # 需要 >= 14.0.0

# 重新編譯
npm run build

# 檢查環境變數
cat .env
```

**API 金鑰問題**
```bash
# 確認 API 金鑰是否設定
echo $BRAVE_API_KEY

# 測試基本搜尋
echo '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"web_search","arguments":{"query":"test"}}}' | node dist/index.js
```

### mcpo 問題

**HTTP 轉換失敗**
```bash
# 確認 mcpo 安裝
mcpo --version

# 檢查 port 是否被佔用
lsof -i :8000

# 使用不同 port
mcpo --port 8001 --api-key "test" -- node dist/index.js
```

**Open WebUI 連線失敗**
- 確認 API 地址正確: `http://localhost:8000`
- 確認 API Key 匹配
- 檢查防火牆設定

## 取得 API 金鑰

### Brave Search API
1. 前往 [Brave Search API](https://brave.com/search/api/)
2. 註冊帳號並申請 API 金鑰
3. 免費額度：每月 2000 次查詢

## Docker 部署

為了方便部署和隔離環境，提供了完整的 Docker 部署方案。所有 Docker 相關檔案位於 `docker/` 資料夾中。

### 快速啟動

1. **準備環境變數**
   ```bash
   cp docker/.env.docker .env
   ```
   
   編輯 `.env` 檔案並填入您的 Brave API 金鑰：
   ```env
   BRAVE_API_KEY=your_brave_api_key_here
   MCPO_API_KEY=your_secure_mcpo_key_here
   ```

2. **啟動服務**
   ```bash
   cd docker
   docker-compose up -d
   ```

3. **驗證服務**
   ```bash
   # 檢查服務狀態
   docker-compose ps
   
   # 檢查健康狀態
   curl http://localhost:8000/health
   
   # 查看 API 文檔
   open http://localhost:8000/docs
   ```

### Docker 檔案說明

- **`docker/Dockerfile`**: 容器映像建置檔案
  - 使用 Node.js 18 Alpine 基底映像
  - 預裝 mcpo 用於 HTTP API 轉換
  - 包含安全性強化設定
  
- **`docker/docker-compose.yml`**: 容器編排設定
  - 自動端口對應 (8000:8000)
  - 環境變數管理
  - 健康檢查和自動重啟
  
- **`docker/.dockerignore`**: 建置排除清單
  - 排除開發環境檔案
  - 減少映像檔大小
  
- **`docker/.env.docker`**: 環境變數範本
  - 包含所有必要的設定項目
  - 預設值已針對 Docker 環境優化

### 生產環境部署建議

1. **環境變數管理**
   ```bash
   # 使用 Docker Secrets 管理敏感資訊
   echo "your_brave_api_key" | docker secret create brave_api_key -
   ```

2. **反向代理設定** (nginx 範例)
   ```nginx
   location /api/search {
       proxy_pass http://localhost:8000;
       proxy_set_header Host $host;
       proxy_set_header X-Real-IP $remote_addr;
   }
   ```

3. **監控和日誌**
   ```bash
   # 查看服務日誌
   docker-compose logs -f mcp-web-search
   
   # 監控資源使用情況
   docker stats mcp-web-search
   ```

### 疑難排解

**容器啟動失敗**
```bash
# 檢查錯誤日誌
docker-compose logs mcp-web-search

# 重建映像
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

**健康檢查失敗**
```bash
# 手動測試健康端點
curl -f http://localhost:8000/health

# 進入容器診斷
docker exec -it mcp-web-search sh
```

## 責任聲明

本專案僅作為示範和學習用途。用於生產環境時請考慮：
- API 金鑰安全性
- 速率限制管理
- 錯誤處理和日誌記錄
- 效能優化和網路安全

## 授權

MIT License