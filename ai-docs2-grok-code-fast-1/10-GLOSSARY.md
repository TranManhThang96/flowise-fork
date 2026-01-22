# 10-GLOSSARY - TỪ ĐIỂN THUẬT NGỮ

## 🎯 MỤC TIÊU

Sau khi hoàn thành phần này, bạn sẽ hiểu các thuật ngữ chuyên ngành trong Flowise.

**Thời gian ước tính: 5 phút**

---

## 🤖 AI/ML TERMS

### LLM (Large Language Model)

**Định nghĩa:** Mô hình ngôn ngữ lớn được train trên lượng dữ liệu khổng lồ
**Ví dụ:** GPT-4, Claude, LLaMA
**Trong Flowise:** Các node OpenAI, Anthropic, Ollama

### RAG (Retrieval-Augmented Generation)

**Định nghĩa:** Kỹ thuật kết hợp tìm kiếm tài liệu với tạo văn bản
**Cách hoạt động:** Query → Tìm docs liên quan → Tạo câu trả lời
**Trong Flowise:** Vector Store + RetrievalQA chains

### Token

**Định nghĩa:** Đơn vị nhỏ nhất của text mà LLM xử lý
**Ví dụ:** "Hello world" = 2 tokens
**Quan trọng:** Giới hạn context window

### Embedding

**Định nghĩa:** Biểu diễn vector của text để máy tính hiểu ngữ nghĩa
**Ví dụ:** "King" - "Man" + "Woman" ≈ "Queen"
**Trong Flowise:** OpenAI Embeddings, Cohere Embeddings

### Vector Store

**Định nghĩa:** Database chuyên lưu trữ và tìm kiếm vectors
**Ví dụ:** Pinecone, Qdrant, Weaviate
**Trong Flowise:** Nodes để lưu trữ document embeddings

---

## 🏗️ FLOWISE TERMS

### Chatflow

**Định nghĩa:** Quy trình chat được tạo bằng drag & drop
**Cấu trúc:** Nodes + Edges + Configuration
**Ví dụ:** OpenAI → Chat Endpoint

### Node

**Định nghĩa:** Component trong chatflow
**Types:** LLMs, Tools, Chains, Memory, Vector Stores
**Ví dụ:** OpenAI node, Calculator tool

### Canvas

**Định nghĩa:** Khu vực UI để build chatflows
**Công nghệ:** React Flow library
**Tính năng:** Drag & drop, zoom, pan

### Edge

**Định nghĩa:** Kết nối giữa các nodes
**Mục đích:** Xác định flow của data
**Ví dụ:** Output của LLM node → Input của Chat node

### Component

**Định nghĩa:** Custom node implementation
**Vị trí:** `packages/components/nodes/`
**Ví dụ:** OpenAI.ts, Calculator.ts

### Credential

**Định nghĩa:** Thông tin xác thực được mã hóa
**Lưu trữ:** Database (encrypted)
**Ví dụ:** OpenAI API key, database password

### Workspace

**Định nghĩa:** Không gian làm việc chứa chatflows
**Mục đích:** Multi-tenancy, organization
**Trong Flowise:** User có thể có nhiều workspaces

---

## 💻 TECHNICAL TERMS

### API (Application Programming Interface)

**Định nghĩa:** Giao diện cho phép ứng dụng giao tiếp
**Trong Flowise:** REST API endpoints
**Ví dụ:** `/api/v1/chatflows`, `/api/v1/prediction`

### REST API

**Định nghĩa:** API sử dụng HTTP methods
**Methods:** GET, POST, PUT, DELETE
**Trong Flowise:** Tất cả backend APIs

### Middleware

**Định nghĩa:** Code chạy giữa request và response
**Ví dụ:** Authentication, CORS, logging
**Trong Flowise:** Express middlewares

### ORM (Object-Relational Mapping)

**Định nghĩa:** Mapping objects sang database tables
**Trong Flowise:** TypeORM
**Ví dụ:** `ChatFlow` entity → `chatflows` table

### Queue

**Định nghĩa:** Hàng đợi xử lý tasks bất đồng bộ
**Trong Flowise:** BullMQ cho prediction jobs
**Ví dụ:** Long-running AI predictions

### SSE (Server-Sent Events)

**Định nghĩa:** Server push data đến client qua HTTP
**Trong Flowise:** Streaming chat responses
**Ví dụ:** Real-time AI responses

---

## 💾 DATABASE TERMS

### Entity

**Định nghĩa:** Database table được represent bằng class
**Trong Flowise:** TypeORM entities
**Ví dụ:** `ChatFlow` entity

### Migration

**Định nghĩa:** Scripts thay đổi database schema
**Trong Flowise:** TypeORM migrations
**Ví dụ:** Thêm cột mới vào table

### Index

**Định nghĩa:** Cấu trúc tăng tốc database queries
**Trong Flowise:** Auto-created bởi TypeORM
**Ví dụ:** Index trên `chatflow.id`

### Query

**Định nghĩa:** Lệnh lấy data từ database
**Trong Flowise:** TypeORM query builders
**Ví dụ:** `repository.findOne({ where: { id } })`

### Schema

**Định nghĩa:** Cấu trúc của database
**Trong Flowise:** SQLite/MySQL/PostgreSQL schemas

---

## 🚀 DEVOPS TERMS

### Monorepo

**Định nghĩa:** Một repository chứa nhiều packages
**Trong Flowise:** pnpm workspaces
**Ví dụ:** `packages/server`, `packages/ui`, `packages/components`

### Build

**Định nghĩa:** Process compile code thành executable
**Trong Flowise:** `pnpm build`
**Output:** `dist/` folders

### Hot Reload

**Định nghĩa:** Tự động reload khi code thay đổi
**Trong Flowise:** Development mode
**Công cụ:** nodemon, Vite

### CI/CD

**Định nghĩa:** Continuous Integration/Deployment
**Trong Flowise:** GitHub Actions
**Ví dụ:** Auto-build, test, deploy

### Docker

**Định nghĩa:** Containerization platform
**Trong Flowise:** `docker-compose.yml`
**Mục đích:** Easy deployment

---

## 📝 DEVELOPMENT TERMS

### TypeScript

**Định nghĩa:** Superset của JavaScript với static typing
**Trong Flowise:** Toàn bộ codebase
**Ví dụ:** `interface IUser`, `type ChatFlow`

### React

**Định nghĩa:** UI library cho web applications
**Trong Flowise:** Frontend framework
**Ví dụ:** Components, hooks, JSX

### Redux

**Định nghĩa:** State management library
**Trong Flowise:** `packages/ui/src/store/`
**Ví dụ:** Canvas state, user authentication

### Express.js

**Định nghĩa:** Web framework cho Node.js
**Trong Flowise:** Backend server
**Ví dụ:** Routes, middlewares, controllers

### Jest

**Định nghĩa:** Testing framework
**Trong Flowise:** Unit tests, integration tests
**Ví dụ:** `packages/server/test/`

### ESLint

**Định nghĩa:** Code linting tool
**Trong Flowise:** Code quality
**Config:** `.eslintrc.js`

### Prettier

**Định nghĩa:** Code formatting tool
**Trong Flowise:** Consistent formatting
**Config:** `package.json`

---

## 🔐 SECURITY TERMS

### Encryption

**Định nghĩa:** Mã hóa data để bảo mật
**Trong Flowise:** API keys trong database
**Công cụ:** AES encryption

### JWT (JSON Web Token)

**Định nghĩa:** Token cho authentication
**Trong Flowise:** User sessions
**Format:** Header.Payload.Signature

### CORS (Cross-Origin Resource Sharing)

**Định nghĩa:** Cho phép web apps request resources từ domain khác
**Trong Flowise:** Frontend ↔ Backend communication

### RBAC (Role-Based Access Control)

**Định nghĩa:** Phân quyền dựa trên roles
**Trong Flowise:** Admin, User permissions

---

## 🔄 WORKFLOW TERMS

### Fork

**Định nghĩa:** Tạo copy của repository trên GitHub
**Trong Flowise:** Để contribute code
**Ví dụ:** Fork FlowiseAI/Flowise

### Branch

**Định nghĩa:** Parallel version của code
**Trong Flowise:** `feature/`, `bugfix/`, `main`
**Ví dụ:** `feature/add-ollama-support`

### Pull Request (PR)

**Định nghĩa:** Request merge code vào main branch
**Trong Flowise:** Code review process
**Ví dụ:** "Add Ollama LLM support"

### Commit

**Định nghĩa:** Save changes với message
**Trong Flowise:** Conventional commits
**Ví dụ:** `feat: add ollama support`

### Merge

**Định nghĩa:** Combine branches
**Trong Flowise:** Merge PR vào main
**Tools:** GitHub, command line

---

## 📊 PERFORMANCE TERMS

### Latency

**Định nghĩa:** Thời gian response
**Trong Flowise:** AI response time
**Goal:** < 2 seconds

### Throughput

**Định nghĩa:** Số requests per second
**Trong Flowise:** API rate limits
**Ví dụ:** 100 requests/minute

### Caching

**Định nghĩa:** Lưu trữ data để tăng tốc
**Trong Flowise:** Redis, in-memory cache
**Ví dụ:** LLM responses, user sessions

### Scalability

**Định nghĩa:** Khả năng handle tăng load
**Trong Flowise:** Horizontal scaling
**Ví dụ:** Multiple server instances

---

## 🧪 TESTING TERMS

### Unit Test

**Định nghĩa:** Test individual functions
**Trong Flowise:** Jest tests
**Ví dụ:** Test `validateEmail()` function

### Integration Test

**Định nghĩa:** Test component interactions
**Trong Flowise:** API endpoint tests
**Ví dụ:** Test full chatflow execution

### E2E Test

**Định nghĩa:** Test từ user perspective
**Trong Flowise:** Cypress tests
**Ví dụ:** Create chatflow → Send message → Get response

### Mock

**Định nghĩa:** Fake implementation cho testing
**Trong Flowise:** Mock external APIs
**Ví dụ:** Mock OpenAI API calls

---

## 🎯 NEXT STEPS

1. **Review terms** you don't understand
2. **Use terms correctly** in communication
3. **Contribute** to improve this glossary
4. **Ask questions** about unfamiliar terms

---

## ❓ DON'T KNOW A TERM?

**How to find out:**

1. **Google it** - "What is [term] in software development"
2. **Ask team** - Ping on Slack/Discord
3. **Check code** - Look for usage in Flowise codebase
4. **Add to glossary** - Contribute if term is missing

**Remember:** Everyone starts as a beginner. Asking good questions shows you're learning! 🤔➡️🧠

---

**🎉 Glossary mastered! You're now speaking Flowise fluently!**

---

_Tài liệu này được cập nhật liên tục. Last updated: 2025-01-22_
