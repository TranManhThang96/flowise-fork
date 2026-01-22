# 01-OVERVIEW.md - Tổng Quan Dự Án Flowise

## Mục lục

- [Flowise là gì?](#flowise-là-gì)
- [Tại sao Flowise được tạo ra?](#tại-sao-flowise-được-tạo-ra)
- [Các tính năng chính](#các-tính-năng-chính)
- [Kiến trúc tổng quan](#kiến-trúc-tổng-quan)
- [Tech Stack](#tech-stack)
- [Cấu trúc dự án](#cấu-trúc-dự-án)
- [Ai đang sử dụng Flowise?](#ai-đang-sử-dụng-flowise)
- [Lịch sử phát triển](#lịch-sử-phát-triển)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

---

## Flowise là gì?

Flowise là một **nền tảng xây dựng ứng dụng LLM (Large Language Model) bằng giao diện kéo thả (drag-and-drop)**. Nó cho phép các nhà phát triển và doanh nghiệp tạo ra chatbots, AI agents, và các ứng dụng AI phức tạp mà **không cần viết nhiều code**.

### Định nghĩa đơn giản

```
┌─────────────────────────────────────────────────────────────────┐
│                     FLOWISE                                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────┐     ┌─────────┐     ┌─────────┐                 │
│   │  OpenAI │────▶│ Flowise │────▶│ Chatbot │                 │
│   │   LLM   │     │ Builder │     │  User   │                 │
│   └─────────┘     └─────────┘     └─────────┘                 │
│                                                                 │
│   Thay vì viết 1000 dòng code, bạn chỉ cần kéo thả!            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Ví dụ thực tế

**Không có Flowise (viết code thuần):**

```python
# 500-1000 dòng code để tạo một chatbot đơn giản
from langchain import OpenAI, ConversationChain
from langchain.memory import ConversationBufferMemory

llm = OpenAI(temperature=0)
memory = ConversationBufferMemory()
conversation = ConversationChain(
    llm=llm,
    memory=memory,
    verbose=True
)

response = conversation.predict(input="Hello!")
```

**Với Flowise:**

1. Kéo node "OpenAI LLM" vào canvas
2. Kéo node "Memory" vào canvas
3. Kéo node "Chat Endpoint" vào canvas
4. Nối các nodes lại với nhau
5. Bấm "Save" và "Deploy"

→ Không cần viết dòng code nào!

---

## Tại sao Flowise được tạo ra?

### Vấn đề của thị trường trước Flowise

| Vấn đề                       | Giải pháp trước đây               | Hậu quả                  |
| ---------------------------- | --------------------------------- | ------------------------ |
| LLM phức tạp để tích hợp     | Viết code thuần, tài liệu rải rác | Mất 2-4 tuần để tích hợp |
| Không có giao diện trực quan | Sử dụng CLI hoặc API              | Khó debug, khó demo      |
| Khó scale                    | Code riêng cho từng dự án         | Không tái sử dụng được   |
| Bảo mật credentials          | Lưu trong code                    | Rủi ro bảo mật           |

### Giải pháp của Flowise

```
┌────────────────────────────────────────────────────────────┐
│                   TRƯỚC FLOWISE                             │
├────────────────────────────────────────────────────────────┤
│  • Cần biết Python/TypeScript                              │
│  • Cần hiểu LangChain API phức tạp                         │
│  • Cần tự xử lý authentication                             │
│  • Cần tự build UI                                         │
│  • Mất 2-4 tuần cho một chatbot đơn giản                   │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│                   SAU KHI CÓ FLOWISE                        │
├────────────────────────────────────────────────────────────┤
│  • Kéo thả nodes                                           │
│  • Cấu hình qua UI                                         │
│  • Tự động xử lý authentication                            │
│  • UI có sẵn                                               │
│  • Mất 30 phút cho một chatbot đơn giản                    │
└────────────────────────────────────────────────────────────┘
```

---

## Các tính năng chính

### 1. 🎨 Visual Flow Builder

```
┌─────────────────────────────────────────┐
│  ┌─────┐    ┌─────┐    ┌─────┐         │
│  │ LLM │───▶│Tool │───▶│Chat │         │
│  └─────┘    └─────┘    └─────┘         │
│      │                           │      │
│      └──────────┬────────────────┘      │
│                 ▼                       │
│            ┌─────┐                      │
│            │Memory│                     │
│            └─────┘                      │
└─────────────────────────────────────────┘
```

- **Drag & Drop**: Kéo thả nodes trực tiếp trên canvas
- **Real-time Preview**: Xem trước kết quả ngay lập tức
- **Auto-save**: Tự động lưu tiến trình
- **Version Control**: Lưu lại các phiên bản

### 2. 🤖 100+ Pre-built Nodes

| Loại          | Số lượng | Ví dụ                                   |
| ------------- | -------- | --------------------------------------- |
| LLMs          | 30+      | OpenAI, Anthropic, Claude, Ollama, Groq |
| Tools         | 30+      | Google Search, Calculator, Wikipedia    |
| Chains        | 15+      | Sequential, Router, RetrievalQA         |
| Memory        | 10+      | Buffer, Redis, Conversation             |
| Vector Stores | 20+      | Pinecone, Qdrant, Weaviate              |
| Embeddings    | 15+      | OpenAI, Cohere, HuggingFace             |

### 3. 🔐 Bảo mật Enterprise

- **Encrypted Credentials**: API keys được mã hóa
- **Role-based Access**: Phân quyền người dùng
- **Audit Logs**: Log mọi hoạt động
- **SSO Integration**: Hỗ trợ Single Sign-On

### 4. 🚀 Deployment Options

```
┌─────────────────────────────────────────────┐
│         DEPLOYMENT OPTIONS                  │
├─────────────────────────────────────────────┤
│                                             │
│   ☁️ Cloud                                   │
│      • Flowise Cloud (managed)              │
│      • AWS, GCP, Azure                      │
│                                             │
│   🐳 Docker                                  │
│      • docker-compose.yml                   │
│      • Kubernetes                           │
│                                             │
│   💻 On-premise                              │
│      • Local installation                   │
│      • Private cloud                        │
│                                             │
└─────────────────────────────────────────────┘
```

### 5. 📊 Monitoring \*\*Real-time Metrics & Analytics

-\*\*: Số lượng requests, latency

- **Cost Tracking**: Theo dõi chi phí API
- **Error Monitoring**: Báo lỗi ngay lập tức
- **Custom Dashboards**: Dashboard tùy chỉnh

---

## Kiến trúc tổng quan

### Sơ đồ kiến trúc 3 tầng

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT TIER                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Frontend (React)                      │   │
│  │  • Canvas Builder    • Chat Interface    • Settings     │   │
│  └─────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┬────┘
                                                             │ HTTP/WebSocket
                                                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                       APPLICATION TIER                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Backend (Node.js)                      │   │
│  │                                                         │   │
│  │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │   │
│  │   │ REST API     │  │  WebSocket   │  │   Queue      │ │   │
│  │   │ (Express)    │  │  (Socket.io) │  │  (BullMQ)    │ │   │
│  │   └──────────────┘  └──────────────┘  └──────────────┘ │   │
│  │                                                         │   │
│  │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │   │
│  │   │  Services    │  │ Controllers  │  │  Middleware  │ │   │
│  │   └──────────────┘  └──────────────┘  └──────────────┘ │   │
│  └─────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┬────┘
                                                             │
                                                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                         DATA TIER                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Database    │  │  Cache       │  │  External    │          │
│  │  (SQLite/    │  │  (Redis)     │  │  APIs        │          │
│  │   MySQL/PG)  │  │              │  │  (OpenAI)    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

### Luồng dữ liệu (Data Flow)

```
1. User tương tác với Frontend (kéo thả nodes, chat)
   │
   ▼
2. Frontend gửi request đến Backend API
   │
   ▼
3. Backend xử lý:
   a. Validate request
   b. Load chatflow configuration
   c. Execute nodes theo thứ tự
   d. Gọi external APIs (nếu cần)
   │
   ▼
4. Backend trả kết quả về Frontend
   │
   ▼
5. User nhận được response
```

---

## Tech Stack

### Backend

| Công nghệ   | Phiên bản    | Mục đích                |
| ----------- | ------------ | ----------------------- |
| Node.js     | 18.15+ / 20+ | Runtime environment     |
| TypeScript  | 5.x          | Type-safe development   |
| Express.js  | 4.x          | Web framework           |
| TypeORM     | 0.3.x        | Database ORM            |
| BullMQ      | 5.x          | Job queue               |
| Winston     | 3.x          | Logging                 |
| Socket.io   | 4.x          | Real-time communication |
| Passport.js | 0.x          | Authentication          |

### Frontend

| Công nghệ         | Phiên bản | Mục đích              |
| ----------------- | --------- | --------------------- |
| React             | 18.x      | UI framework          |
| TypeScript        | 5.x       | Type-safe development |
| Material-UI (MUI) | 5.x       | Component library     |
| Redux Toolkit     | 2.x       | State management      |
| React Flow        | 11.x      | Flow canvas           |
| React Router      | 6.x       | Routing               |
| Axios             | 1.x       | HTTP client           |
| Vite              | 5.x       | Build tool            |

### Components (Custom Nodes)

| Công nghệ      | Phiên bản | Mục đích                |
| -------------- | --------- | ----------------------- |
| TypeScript     | 5.x       | Type-safe development   |
| LangChain.js   | 0.3.x     | LLM framework           |
| LangChain Core | 0.3.x     | Core utilities          |
| VECTOR_DB_SDKs | Latest    | Vector database clients |

### Database

| Database   | Loại        | Mục đích          |
| ---------- | ----------- | ----------------- |
| SQLite     | Development | Local development |
| MySQL      | Production  | Primary database  |
| PostgreSQL | Production  | Primary database  |
| Redis      | Caching     | Session & cache   |

### DevOps

| Công nghệ | Mục đích            |
| --------- | ------------------- |
| Docker    | Containerization    |
| pnpm      | Package management  |
| Turbo     | Build orchestration |
| Husky     | Git hooks           |
| Jest      | Testing             |

---

## Cấu trúc dự án

### Monorepo Structure

```
Flowise/                              # Root directory
│
├── packages/                         # Monorepo packages
│   ├── server/                      # Backend application
│   │   ├── src/                     # Source code
│   │   │   ├── controllers/         # Request handlers
│   │   │   ├── routes/              # API routes
│   │   │   ├── services/            # Business logic
│   │   │   ├── database/            # TypeORM entities
│   │   │   ├── utils/               # Utility functions
│   │   │   └── ...
│   │   └── package.json
│   │
│   ├── ui/                          # Frontend application
│   │   ├── src/                     # Source code
│   │   │   ├── views/               # Page components
│   │   │   ├── components/          # UI components
│   │   │   ├── store/               # Redux store
│   │   │   └── ...
│   │   └── package.json
│   │
│   ├── components/                  # Custom nodes
│   │   ├── nodes/                   # Node implementations
│   │   │   ├── llms/                # LLM nodes
│   │   │   ├── tools/               # Tool nodes
│   │   │   ├── chains/              # Chain nodes
│   │   │   └── ...
│   │   ├── src/                     # Core types & utilities
│   │   └── package.json
│   │
│   └── api-documentation/           # API docs
│
├── docker/                          # Docker configurations
├── metrics/                         # Monitoring
├── ai-docs2s/                      # 📚 Tài liệu này!
├── package.json                     # Root package.json
├── pnpm-workspace.yaml              # pnpm workspace config
├── turbo.json                       # Turbo build config
└── README.md                        # Project README
```

---

## Ai đang sử dụng Flowise?

### Đối tượng người dùng

```
┌─────────────────────────────────────────────────────────────┐
│                    FLOWISE USERS                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   👨‍💻 Developers          🏢 Enterprises        🧑‍🔬 Data Scientists   │
│   ─────────────         ───────────        ──────────────   │
│   • Build AI apps       • Internal tools    • Experiment    │
│   • Prototype fast      • Customer bots     • R&D           │
│   • Learn LangChain     • Knowledge base    • Prototyping   │
│                                                             │
│   🎓 Students            🚀 Startups          🏛️ Government    │
│   ─────────             ────────             ──────────     │
│   • Learn AI            • MVP building      • Internal tools│
│   • Course projects     • Go-to-market      • Public       │
│   • Research            • Scale fast        • services     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Use cases phổ biến

1. **Customer Support Chatbot**
    - Trả lời câu hỏi thường gặp
    - Hỗ trợ 24/7
    - Escalate khi cần

2. **Internal Knowledge Base**
    - Tìm kiếm tài liệu
    - Q&A với tài liệu nội bộ
    - Training materials

3. **AI Agent Workflows**
    - Multi-step automation
    - Research agents
    - Data extraction

---

## Lịch sử phát triển

### Timeline

```
2023
├── Q1: Flowise 1.0 released
│   • Basic LLM support
│   • Simple chat interface
│   • 10+ nodes
│
├── Q3: Flowise 2.0
│   • Visual flow builder
│   • React Flow integration
│   • Custom nodes support
│   • 50+ nodes
│
└── Q4: Flowise 2.5
    • Enterprise features
    • Multi-user support
    • 100+ nodes

2024
├── Q1: Flowise 3.0
│   • AgentFlow
    • Multi-agent support
    • Advanced evaluation
    • 150+ nodes

2025
└── Q1: Flowise 3.x (Current)
    • Enhanced AI capabilities
    • Improved performance
    • Community growth
```

### Milestones

| Phiên bản | Ngày phát hành | Điểm nhấn              |
| --------- | -------------- | ---------------------- |
| 1.0       | Mar 2023       | First release          |
| 2.0       | Aug 2023       | Visual builder         |
| 2.5       | Nov 2023       | Enterprise features    |
| 3.0       | Jan 2024       | AgentFlow, Multi-agent |
| 3.x       | Current        | Ongoing development    |

---

## Tài liệu liên quan

### Tài liệu trong ai-docs2s

| File                                           | Mô tả              |
| ---------------------------------------------- | ------------------ |
| [02-INSTALLATION.md](./02-INSTALLATION.md)     | Cài đặt môi trường |
| [03-BACKEND-SETUP.md](./03-BACKEND-SETUP.md)   | Chạy Backend       |
| [04-FRONTEND-SETUP.md](./04-FRONTEND-SETUP.md) | Chạy Frontend      |
| [05-ARCHITECTURE.md](./05-ARCHITECTURE.md)     | Kiến trúc chi tiết |
| [06-FIRST-TASK.md](./06-FIRST-TASK.md)         | Task đầu tiên      |

### Tài liệu bên ngoài

- [Official Documentation](https://docs.flowiseai.com)
- [GitHub Repository](https://github.com/FlowiseAI/Flowise)
- [LangChain.js Documentation](https://js.langchain.com/)
- [React Flow Documentation](https://reactflow.dev/)
- [Discord Community](https://discord.gg/jbaHfsRVBW)

---

## ✅ Tóm tắt

Sau khi đọc tài liệu này, bạn nên hiểu:

- [x] Flowise là gì và nó giải quyết vấn đề gì
- [x] Các tính năng chính của Flowise
- [x] Kiến trúc tổng quan của hệ thống
- [x] Tech stack được sử dụng
- [x] Cấu trúc dự án (monorepo)
- [x] Đối tượng người dùng và use cases

---

## 🔜 Bước tiếp theo

Tiếp tục với tài liệu tiếp theo:

**[02-INSTALLATION.md](./02-INSTALLATION.md)** → Hướng dẫn cài đặt môi trường

---

**Cập nhật lần cuối:** 2025-01-22
**Phiên bản:** 2.0
