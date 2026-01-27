# 08 - API Routes

## Tổng quan

Flowise cung cấp REST API để quản lý chatflows, credentials, và thực hiện predictions.

**Base URL**: `http://localhost:3000/api/v1`

**Swagger Documentation**: `http://localhost:3000/api-docs`

## Authentication

### API Key Authentication

```bash
# Header
Authorization: Bearer <api-key>

# Hoặc query parameter
?apikey=<api-key>
```

### Basic Auth (nếu enabled)

```bash
# Header
Authorization: Basic <base64(username:password)>
```

## API Endpoints

### Health Check

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/ping` | Health check |
| GET | `/version` | Get version info |

```bash
curl http://localhost:3000/api/v1/ping
# Response: "pong"
```

### Chatflows

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/chatflows` | Lấy tất cả chatflows |
| GET | `/chatflows/:id` | Lấy chatflow theo ID |
| POST | `/chatflows` | Tạo chatflow mới |
| PUT | `/chatflows/:id` | Cập nhật chatflow |
| DELETE | `/chatflows/:id` | Xóa chatflow |

#### Ví dụ

```bash
# Lấy tất cả chatflows
curl http://localhost:3000/api/v1/chatflows

# Lấy chatflow theo ID
curl http://localhost:3000/api/v1/chatflows/<chatflow-id>

# Tạo chatflow mới
curl -X POST http://localhost:3000/api/v1/chatflows \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My Chatflow",
    "flowData": "{\"nodes\":[],\"edges\":[]}"
  }'

# Cập nhật chatflow
curl -X PUT http://localhost:3000/api/v1/chatflows/<chatflow-id> \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Name"
  }'

# Xóa chatflow
curl -X DELETE http://localhost:3000/api/v1/chatflows/<chatflow-id>
```

### Predictions (Chat)

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| POST | `/prediction/:id` | Gửi message và nhận response |
| POST | `/vector/upsert/:id` | Upsert vectors vào chatflow |

#### Prediction Request

```bash
curl -X POST http://localhost:3000/api/v1/prediction/<chatflow-id> \
  -H "Content-Type: application/json" \
  -d '{
    "question": "Hello, how are you?",
    "overrideConfig": {
      "sessionId": "user-123"
    }
  }'
```

#### Prediction Response

```json
{
  "text": "I'm doing well, thank you for asking!",
  "chatId": "abc123",
  "chatMessageId": "msg-456",
  "sourceDocuments": [],
  "usedTools": [],
  "agentReasoning": []
}
```

#### Streaming Response

```bash
curl -X POST http://localhost:3000/api/v1/prediction/<chatflow-id> \
  -H "Content-Type: application/json" \
  -d '{
    "question": "Tell me a story",
    "streaming": true
  }'
```

### Chat Messages

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/chatmessage/:id` | Lấy messages của chatflow |
| DELETE | `/chatmessage/:id` | Xóa messages |
| GET | `/chatmessage-feedback/:id` | Lấy feedback |
| POST | `/chatmessage-feedback/:id` | Tạo feedback |

```bash
# Lấy chat history
curl "http://localhost:3000/api/v1/chatmessage/<chatflow-id>?sessionId=user-123"

# Xóa chat history
curl -X DELETE "http://localhost:3000/api/v1/chatmessage/<chatflow-id>?sessionId=user-123"
```

### Credentials

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/credentials` | Lấy tất cả credentials |
| GET | `/credentials/:id` | Lấy credential theo ID |
| POST | `/credentials` | Tạo credential mới |
| PUT | `/credentials/:id` | Cập nhật credential |
| DELETE | `/credentials/:id` | Xóa credential |

```bash
# Tạo credential
curl -X POST http://localhost:3000/api/v1/credentials \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My OpenAI Key",
    "credentialName": "openAIApi",
    "plainDataObj": {
      "openAIApiKey": "sk-..."
    }
  }'
```

### API Keys

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/apikey` | Lấy tất cả API keys |
| POST | `/apikey` | Tạo API key mới |
| PUT | `/apikey/:id` | Cập nhật API key |
| DELETE | `/apikey/:id` | Xóa API key |

```bash
# Tạo API key
curl -X POST http://localhost:3000/api/v1/apikey \
  -H "Content-Type: application/json" \
  -d '{
    "keyName": "Production Key"
  }'
```

### Tools

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/tools` | Lấy tất cả custom tools |
| GET | `/tools/:id` | Lấy tool theo ID |
| POST | `/tools` | Tạo tool mới |
| PUT | `/tools/:id` | Cập nhật tool |
| DELETE | `/tools/:id` | Xóa tool |

### Assistants

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/assistants` | Lấy tất cả assistants |
| GET | `/assistants/:id` | Lấy assistant theo ID |
| POST | `/assistants` | Tạo assistant mới |
| PUT | `/assistants/:id` | Cập nhật assistant |
| DELETE | `/assistants/:id` | Xóa assistant |

### Document Stores

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/document-store` | Lấy tất cả document stores |
| GET | `/document-store/:id` | Lấy store theo ID |
| POST | `/document-store` | Tạo store mới |
| PUT | `/document-store/:id` | Cập nhật store |
| DELETE | `/document-store/:id` | Xóa store |
| POST | `/document-store/upsert/:id` | Upsert documents |
| POST | `/document-store/query/:id` | Query documents |

### Variables

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/variables` | Lấy tất cả variables |
| POST | `/variables` | Tạo variable mới |
| PUT | `/variables/:id` | Cập nhật variable |
| DELETE | `/variables/:id` | Xóa variable |

### Nodes & Components

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/nodes` | Lấy tất cả available nodes |
| GET | `/nodes/:name` | Lấy node theo name |
| GET | `/node-icon/:name` | Lấy node icon |
| GET | `/components-credentials` | Lấy credential types |
| GET | `/components-credentials/:name` | Lấy credential schema |

### Evaluations

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/datasets` | Lấy tất cả datasets |
| POST | `/datasets` | Tạo dataset mới |
| GET | `/evaluations` | Lấy tất cả evaluations |
| POST | `/evaluations` | Tạo evaluation mới |
| POST | `/evaluations/:id/run` | Chạy evaluation |

### Public Chatflows

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/public-chatflows` | Lấy public chatflows |
| GET | `/public-chatbotConfig/:id` | Lấy chatbot config |

## Request/Response Format

### Standard Response

```json
{
  "data": { ... },
  "message": "Success"
}
```

### Error Response

```json
{
  "error": {
    "message": "Error description",
    "code": "ERROR_CODE"
  }
}
```

### Pagination

```bash
# Query parameters
?page=1&limit=20

# Response
{
  "data": [...],
  "total": 100,
  "page": 1,
  "limit": 20
}
```

## Override Config

Khi gọi prediction, có thể override các config:

```json
{
  "question": "Hello",
  "overrideConfig": {
    "sessionId": "custom-session",
    "temperature": 0.7,
    "maxTokens": 1000,
    "systemMessage": "You are a helpful assistant",
    "vars": {
      "customVar": "value"
    }
  }
}
```

## File Upload

```bash
# Upload file cho document loader
curl -X POST http://localhost:3000/api/v1/prediction/<chatflow-id> \
  -F "question=Summarize this document" \
  -F "files=@/path/to/document.pdf"
```

## WebSocket Events

### Connect

```javascript
const socket = io('http://localhost:3000')

socket.on('connect', () => {
  console.log('Connected')
})
```

### Streaming

```javascript
socket.on('token', (token) => {
  console.log('Token:', token)
})

socket.on('end', () => {
  console.log('Stream ended')
})
```

## Rate Limiting

Nếu enabled trong server config:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99
X-RateLimit-Reset: 1640000000
```

## Tiếp theo

Đọc [09-components-nodes.md](./09-components-nodes.md) để học cách tạo node component mới.
