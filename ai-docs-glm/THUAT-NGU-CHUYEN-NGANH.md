# Thuật Ngữ Chuyên Ngành AI/LLM - Flowise

Tài liệu này giải thích các thuật ngữ chuyên ngành AI, LLM và kỹ thuật liên quan được sử dụng trong dự án Flowise.

## 📋 Mục Lục

- [AI & Machine Learning](#ai--machine-learning)
- [Large Language Models (LLM)](#large-language-models-llm)
- [LangChain Concepts](#langchain-concepts)
- [Flowise Specific Terms](#flowise-specific-terms)
- [Database & Storage](#database--storage)
- [Development Terms](#development-terms)
- [Infrastructure & DevOps](#infrastructure--devops)

---

## AI & Machine Learning

### AI (Artificial Intelligence)

Trí tuệ nhân tạo - lĩnh vực khoa học máy tính nghiên cứu về việc tạo ra các hệ thống có thể thực hiện các nhiệm vụ thông minh.

### ML (Machine Learning)

Học máy - một nhánh của AI, nơi máy tính học từ dữ liệu để cải thiện hiệu suất mà không cần lập trình rõ ràng.

### NLP (Natural Language Processing)

Xử lý ngôn ngữ tự nhiên - lĩnh vực AI tập trung vào việc máy tính hiểu, diễn giải và tạo ra ngôn ngữ của con người.

### Transformer

Một kiến trúc neural network được giới thiệu năm 2017, là nền tảng cho các LLM hiện đại như GPT, BERT.

### Attention Mechanism

Cơ chế chú ý - cho phép mô hình tập trung vào các phần quan trọng của input sequence khi xử lý.

### Tokenization

Quá trình chia nhỏ văn bản thành các đơn vị nhỏ hơn gọi là tokens.

**Ví dụ**:

```
Input: "Hello, world!"
Tokens: ["Hello", ",", "world", "!"]
```

### Embeddings

Biểu diễn vector của text, cho phép máy tính hiểu ngữ nghĩa và mối quan hệ giữa các từ.

**Ví dụ**:

```
"King" - "Man" + "Woman" ≈ "Queen"
```

---

## Large Language Models (LLM)

### LLM (Large Language Model)

Mô hình ngôn ngữ lớn - mô hình AI được train trên lượng lớn văn bản để hiểu và tạo ra ngôn ngữ tự nhiên.

**Ví dụ phổ biến**:

- GPT-4, GPT-3.5 (OpenAI)
- Claude 3 (Anthropic)
- Gemini (Google)
- LLaMA (Meta)

### Generative AI

AI generative - AI có thể tạo ra nội dung mới (text, images, audio, v.v.) chứ không chỉ phân tích.

### Zero-shot Learning

Học không ví dụ - mô hình có thể thực hiện nhiệm vụ mà không cần training examples.

**Ví dụ**:

```
User: "Write a poem about AI"
LLM: [Sinh ra bài thơ về AI]
```

### Few-shot Learning

Học ít ví dụ - cung cấp một vài examples để hướng dẫn mô hình.

**Ví dụ**:

```
User: "Translate to French:
'Hello' -> 'Bonjour'
'Goodbye' -> 'Au revoir'
'Thank you' -> ?"
LLM: "Merci"
```

### Fine-tuning

Fine-tuning - huấn luyện tiếp mô hình đã có sẵn trên dataset cụ thể để cải thiện performance cho task đó.

### RAG (Retrieval-Augmented Generation)

Generation được hỗ trợ bởi retrieval - kết hợp thông tin từ external documents để tạo ra response chính xác hơn.

```
Query -> Retrieval -> Context Augmentation -> LLM -> Answer
```

### Context Window

Số lượng tokens tối đa mà mô hình có thể xử lý trong một lần.

**Ví dụ**:

- GPT-4: ~128k tokens
- Claude 3: ~200k tokens
- LLaMA 2: ~4k tokens

### Temperature

Parameter điều khiển độ "sáng tạo" của response.

- **Low (0.1-0.3)**: Response ổn định, ít sáng tạo
- **Medium (0.5-0.7)**: Balanced
- **High (0.8-1.0)**: Creative, diverse

### Top P (Nucleus Sampling)

Parameter điều khiển sampling từ tập hợp tokens có xác suất cao nhất.

### Top K

Giới hạn sampling chỉ từ K tokens có xác suất cao nhất.

---

## LangChain Concepts

### LangChain

Framework open-source để xây dựng ứng dụng với LLMs. Flowise sử dụng LangChain làm core.

### Chain

Chuỗi - kết hợp nhiều LLM calls và tools để thực hiện task phức tạp.

**Ví dụ**:

```
LLM Chain -> Retriever Chain -> Response Synthesizer
```

### Agent

Agent - LLM được cấp khả năng sử dụng tools để thực hiện tasks.

**Ví dụ**:

```
User: "What's the weather in Tokyo?"
Agent: [Uses Weather Tool] -> "The weather in Tokyo is..."
```

### Tool

Công cụ - các functions mà agents có thể sử dụng (search, calculator, API calls, v.v.).

**Ví dụ**:

- Google Search
- Calculator
- Wikipedia Search
- Python REPL

### Prompt Template

Template cho prompt - reusable prompts với placeholders.

**Ví dụ**:

```
"Answer the following question: {question}

Context: {context}"
```

### Memory

Bộ nhớ - lưu trữ và truy xuất lịch sử hội thoại để duy trì context.

**Types**:

- **Buffer Memory**: Lưu toàn bộ conversation
- **Summary Memory**: Tóm tắt conversation
- **Redis Memory**: External memory storage

### Vector Store

Kho lưu trữ vector - database chuyên dụng cho embeddings và semantic search.

**Ví dụ**:

- Pinecone
- Qdrant
- Weaviate
- Chroma

### Retriever

Retriever - component để tìm và truy xuất relevant documents từ vector store.

### Document Loader

Loader tài liệu - tools để load và process các loại documents.

**Ví dụ**:

- PDF Loader
- Text Loader
- Web Loader
- Notion Loader

### Text Splitter

Splitter text - chia nhỏ documents thành các chunks nhỏ hơn để xử lý.

**Types**:

- **Character Splitter**: Theo số ký tự
- **Recursive Splitter**: Theo structure của văn bản
- **Token Splitter**: Theo số tokens

### Output Parser

Parser output - parse và structure output từ LLM.

**Ví dụ**:

- JSON Output Parser
- Structured Output Parser
- Comma Separated List Parser

---

## Flowise Specific Terms

### Chatflow

Quy trình chat - một graph of nodes được nối với nhau để thực hiện task AI.

### Canvas

Canvas - khu vực UI nơi người dùng xây dựng chatflow bằng cách kéo thả nodes.

### Node

Node - một component trong chatflow, đại diện cho một functionality cụ thể.

### Edge

Edge - kết nối giữa nodes, đại diện cho flow của data/execution.

### Component

Component - trong Flowise, "component" thường được dùng để chỉ custom nodes.

### Credential

Credential - thông tin xác thực (API keys, tokens) được lưu encrypted.

### Workspace

Workspace - không gian làm việc, có thể chứa nhiều chatflows.

### Deployment

Deployment - quá trình deploy chatflow thành một API endpoint hoặc widget có thể sử dụng.

### API Key

API Key - key để authenticate API requests.

### Variable

Variable - các biến có thể dùng trong chatflow.

### Evaluation

Evaluation - quá trình đánh giá và test chatflow performance.

### AgentFlow

AgentFlow - chatflow đặc biệt được design cho multi-agent systems.

### Multi-Agent

Multi-Agent - hệ thống với nhiều agents làm việc cùng nhau.

---

## Database & Storage

### SQLite

Database file-based, mặc định cho Flowise local development.

### MySQL

Database relational, dùng cho production deployment.

### PostgreSQL

Database relational, dùng cho production deployment.

### ORM (Object-Relational Mapping)

Mapping giữa objects và relational databases. Flowise sử dụng TypeORM.

### Migration

Migration - scripts để thay đổi database schema theo thời gian.

### Entity

Entity - một table trong database, được model bằng class/objects.

### Repository

Repository - pattern để thao tác với database entities.

### Upsert

Upsert - combination của "insert or update" - insert nếu chưa tồn tại, update nếu đã có.

### Vector Database

Database chuyên dụng cho vector search và similarity.

### Index

Index - cấu trúc data để tăng tốc độ queries.

---

## Development Terms

### TypeScript

Superset của JavaScript với static typing. Flowise backend và components sử dụng TypeScript.

### JSX/TSX

JavaScript/TypeScript with XML syntax cho React components.

### React

UI library cho building user interfaces. Flowise frontend sử dụng React.

### Redux

State management library cho React. Flowise sử dụng Redux Toolkit.

### ReactFlow

Library để xây dựng flow charts với nodes và edges.

### Express

Web framework cho Node.js. Flowise backend sử dụng Express.

### TypeORM

ORM cho TypeScript và JavaScript. Flowise sử dụng TypeORM.

### BullMQ

Job queue library cho Node.js. Flowise sử dụng BullMQ để manage background jobs.

### Winston

Logging library cho Node.js. Flowise sử dụng Winston.

### Vite

Build tool cho frontend. Flowise frontend sử dụng Vite.

### pnpm

Package manager, nhanh hơn npm/yarn. Flowise sử dụng pnpm workspace.

### Turbo

Build system cho monorepo. Flowise sử dụng Turbo để orchestrate builds.

---

## Infrastructure & DevOps

### Monorepo

Repository chứa nhiều projects/packages. Flowise là monorepo với server, ui, components.

### Workspace

Workspace - trong pnpm, một workspace là một package trong monorepo.

### Docker

Platform để build, ship và run applications trong containers.

### Docker Compose

Tool để define và run multi-container Docker applications.

### Environment Variable

Biến môi trường - configuration values được set ở environment level.

### CORS (Cross-Origin Resource Sharing)

Mechanism cho phép web pages từ one domain access resources từ another domain.

### API Endpoint

Endpoint - một URL nơi API service có thể be accessed.

### REST API

API sử dụng HTTP methods (GET, POST, PUT, DELETE) để manipulate resources.

### SSE (Server-Sent Events)

Technology cho server để push data đến client over HTTP connection.

### Webhook

Callback URL - một endpoint mà external services có thể gửi data đến khi có events.

### Load Balancer

Load balancer - phân phối traffic đến multiple servers.

### CI/CD (Continuous Integration/Continuous Deployment)

Process tự động hóa integration và deployment của code.

---

## Monitoring & Metrics

### Telemetry

Telemetry - collecting data về performance và usage của system.

### OpenTelemetry

Framework cho collecting and exporting telemetry data.

### Prometheus

System cho monitoring và alerting.

### Grafana

Platform để visualize và analyze metrics.

### Log

Log - records of events happening trong system.

### Trace

Trace - tracking một request xuyên qua distributed system.

### Span

Span - một unit of work trong trace.

### Metric

Metric - numeric measurement về system performance.

---

## Security Terms

### Encryption

Encryption - việc mã hóa data để bảo vệ khỏi unauthorized access.

### Decryption

Decryption - việc giải mã encrypted data về original form.

### API Key Authentication

Authentication bằng API key.

### JWT (JSON Web Token)

Token được dùng để authenticate và authorize requests.

### OAuth

Protocol cho authorization.

### RBAC (Role-Based Access Control)

Phân quyền dựa trên roles của users.

### Rate Limiting

Giới hạn số requests có thể make trong một thời gian.

---

## Performance Terms

### Latency

Latency - thời gian để process một request.

### Throughput

Throughput - số requests có thể process trong một thời gian.

### Scalability

Scalability - khả năng của system để handle tăng load.

### Horizontal Scaling

Horizontal scaling - adding more servers để tăng capacity.

### Vertical Scaling

Vertical scaling - increasing resources của một server.

### Caching

Caching - storing data tạm để tránh expensive operations.

### Connection Pooling

Connection pooling - reusing database connections để tăng performance.

---

## Testing Terms

### Unit Test

Unit test - test individual units/functions.

### Integration Test

Integration test - test cách các components interact với nhau.

### E2E Test (End-to-End Test)

E2E test - test toàn bộ flow from user perspective.

### Mocking

Mocking - tạo fake objects/functions để test isolation.

### Stubbing

Stubbing - tạo fake implementations cho dependencies.

### Coverage

Coverage - percentage of code được test.

---

## Additional Resources

- [LangChain Documentation](https://js.langchain.com/)
- [OpenAI Documentation](https://platform.openai.com/docs)
- [Anthropic Documentation](https://docs.anthropic.com/)
- [React Documentation](https://react.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)

---

## Questions?

Nếu bạn có câu hỏi về bất kỳ thuật ngữ nào:

1. Search online cho documentation
2. Ask trong team channel
3. Mở issue hoặc discussion trên GitHub

---

_Bài viết cập nhật lần cuối: 2025-01-22_
