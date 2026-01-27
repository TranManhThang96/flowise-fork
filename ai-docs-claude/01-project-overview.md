# 01 - Tổng quan dự án Flowise

## Flowise là gì?

**Flowise** là một nền tảng xây dựng AI Agent và Chatflow bằng giao diện kéo-thả trực quan (drag-and-drop). Dự án cho phép người dùng tạo các ứng dụng AI phức tạp mà không cần viết nhiều code.

## Mục đích của dự án

- Cung cấp giao diện trực quan để xây dựng các luồng AI (chatflows)
- Tích hợp nhiều LLM providers (OpenAI, Anthropic, Google, AWS Bedrock, v.v.)
- Hỗ trợ RAG (Retrieval-Augmented Generation) với nhiều vector stores
- Cho phép tạo AI agents có khả năng sử dụng tools
- Cung cấp API để tích hợp vào các ứng dụng khác

## Các tính năng chính

### 1. Visual Flow Builder
- Kéo-thả các node để tạo chatflow
- Kết nối các node bằng edges
- Preview và test trực tiếp trên giao diện

### 2. Hỗ trợ nhiều LLM Providers
- **OpenAI**: GPT-4, GPT-3.5, Embeddings
- **Anthropic**: Claude 3, Claude 2
- **Google**: Gemini, Vertex AI
- **AWS Bedrock**: Claude, Titan, Llama
- **Azure OpenAI**
- **Ollama**: Chạy local models
- Và nhiều providers khác...

### 3. Vector Stores & RAG
- Pinecone, Qdrant, Chroma, Faiss
- Milvus, Weaviate, Elasticsearch
- PostgreSQL (pgvector), MongoDB Atlas
- Hỗ trợ nhiều document loaders (PDF, DOCX, CSV, Web)

### 4. AI Agents
- ReAct Agent
- Conversational Agent
- OpenAI Function Agent
- Multi-Agent Systems
- Sequential Agents

### 5. Tools & Integrations
- Web Search (Google, Bing, SerpAPI)
- Calculator, Code Interpreter
- API calls, Database queries
- Custom tools

### 6. Enterprise Features
- Authentication (JWT, OAuth2, SSO)
- Multi-tenancy (Organizations, Workspaces)
- API Key management
- Rate limiting
- Audit logs

## Cấu trúc thư mục gốc

```
Flowise/
├── packages/           # Monorepo packages
│   ├── server/        # Backend API (Express.js)
│   ├── ui/            # Frontend (React + Vite)
│   ├── components/    # AI nodes & integrations
│   └── api-documentation/  # Swagger docs
├── docker/            # Docker configurations
├── .github/           # GitHub Actions workflows
├── package.json       # Root package.json
├── pnpm-workspace.yaml # PNPM workspace config
└── turbo.json         # Turbo build config
```

## Thông tin phiên bản

| Thông tin | Giá trị |
|-----------|---------|
| Version | 3.0.12 |
| License | Apache License 2.0 |
| Node.js | >=18.15.0 <19.0.0 hoặc ^20 |
| Package Manager | pnpm |
| Build Tool | Turbo |

## Links hữu ích

- **GitHub**: https://github.com/FlowiseAI/Flowise
- **Documentation**: https://docs.flowiseai.com
- **Discord Community**: https://discord.gg/flowiseai

## Tiếp theo

Đọc [02-architecture.md](./02-architecture.md) để hiểu kiến trúc hệ thống.
