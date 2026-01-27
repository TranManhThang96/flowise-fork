# 03 - Tech Stack (Công nghệ sử dụng)

## Tổng quan

| Layer | Công nghệ chính |
|-------|-----------------|
| Frontend | React 18, Vite, Material-UI, Redux Toolkit, ReactFlow |
| Backend | Node.js, Express.js, TypeScript, TypeORM |
| AI/ML | LangChain, OpenAI, Anthropic, và nhiều LLM providers |
| Database | SQLite (default), PostgreSQL, MySQL, MariaDB |
| DevOps | Docker, pnpm, Turbo |

## Backend Technologies

### Runtime & Language
| Công nghệ | Version | Mục đích |
|-----------|---------|----------|
| Node.js | >=18.15.0 <19.0.0 hoặc ^20 | JavaScript runtime |
| TypeScript | 5.4.5 | Type-safe JavaScript |

### Framework & Libraries
| Công nghệ | Mục đích |
|-----------|----------|
| **Express.js** | Web framework |
| **TypeORM** | ORM cho database |
| **oclif** | CLI framework |
| **Passport.js** | Authentication |
| **BullMQ** | Job queue (với Redis) |
| **Winston** | Logging |
| **Multer** | File upload |

### Authentication & Security
| Công nghệ | Mục đích |
|-----------|----------|
| **jsonwebtoken** | JWT tokens |
| **bcryptjs** | Password hashing |
| **passport-jwt** | JWT strategy |
| **passport-local** | Local auth strategy |
| **passport-oauth2** | OAuth2 strategy |
| **sanitize-html** | XSS prevention |

### Monitoring & Metrics
| Công nghệ | Mục đích |
|-----------|----------|
| **prom-client** | Prometheus metrics |
| **@opentelemetry** | Distributed tracing |

### File Storage
| Công nghệ | Mục đích |
|-----------|----------|
| **@aws-sdk/client-s3** | AWS S3 storage |
| **@google-cloud/storage** | Google Cloud Storage |
| Local filesystem | Default storage |

## Frontend Technologies

### Core
| Công nghệ | Version | Mục đích |
|-----------|---------|----------|
| **React** | 18.2.0 | UI library |
| **Vite** | 5.0.2 | Build tool & dev server |
| **React Router** | 6.x | Routing |

### UI Framework
| Công nghệ | Mục đích |
|-----------|----------|
| **Material-UI (MUI)** v5 | Component library |
| **@mui/icons-material** | Icons |
| **@emotion/react** | CSS-in-JS |

### State Management
| Công nghệ | Mục đích |
|-----------|----------|
| **Redux Toolkit** | Global state |
| **react-redux** | React bindings |

### Visual Flow Editor
| Công nghệ | Version | Mục đích |
|-----------|---------|----------|
| **ReactFlow** | 11.5.6 | Node-based flow editor |

### Code & Text Editors
| Công nghệ | Mục đích |
|-----------|----------|
| **CodeMirror** | Code editor |
| **@tiptap** | Rich text editor |
| **react-markdown** | Markdown rendering |

### Forms & Validation
| Công nghệ | Mục đích |
|-----------|----------|
| **Formik** | Form handling |
| **Yup** | Schema validation |

### Other UI Libraries
| Công nghệ | Mục đích |
|-----------|----------|
| **notistack** | Snackbar notifications |
| **recharts** | Charts & graphs |
| **react-syntax-highlighter** | Code highlighting |
| **react-dropzone** | File drag & drop |

## AI/ML Technologies

### Core Framework
| Công nghệ | Version | Mục đích |
|-----------|---------|----------|
| **LangChain** | 0.3.x | AI application framework |
| **@langchain/core** | Core abstractions |
| **@langchain/community** | Community integrations |

### LLM Providers
| Provider | Package | Models |
|----------|---------|--------|
| **OpenAI** | @langchain/openai | GPT-4, GPT-3.5, Embeddings |
| **Anthropic** | @langchain/anthropic | Claude 3, Claude 2 |
| **Google** | @langchain/google-genai | Gemini |
| **Google Vertex AI** | @langchain/google-vertexai | PaLM, Gemini |
| **AWS Bedrock** | @langchain/aws | Claude, Titan, Llama |
| **Azure OpenAI** | @langchain/azure-openai | GPT models |
| **Cohere** | @langchain/cohere | Command, Embed |
| **Groq** | @langchain/groq | Llama, Mixtral |
| **Mistral** | @langchain/mistralai | Mistral models |
| **Ollama** | @langchain/ollama | Local models |
| **HuggingFace** | @langchain/huggingface | Open source models |

### Vector Stores
| Vector Store | Mục đích |
|--------------|----------|
| **Pinecone** | Cloud vector DB |
| **Qdrant** | Open source vector DB |
| **Chroma** | Embedded vector DB |
| **Faiss** | Facebook AI similarity search |
| **Milvus** | Scalable vector DB |
| **Weaviate** | Vector search engine |
| **Elasticsearch** | Search & analytics |
| **PostgreSQL (pgvector)** | SQL + vector |
| **MongoDB Atlas** | Document + vector |
| **Redis** | In-memory vector |

### Document Processing
| Công nghệ | Mục đích |
|-----------|----------|
| **pdf-parse** | PDF parsing |
| **mammoth** | DOCX parsing |
| **csv-parse** | CSV parsing |
| **cheerio** | Web scraping |
| **puppeteer** | Browser automation |

## Database Technologies

### Supported Databases
| Database | Use Case |
|----------|----------|
| **SQLite** | Development, small deployments |
| **PostgreSQL** | Production, scalable |
| **MySQL** | Production alternative |
| **MariaDB** | MySQL-compatible |

### ORM
| Công nghệ | Mục đích |
|-----------|----------|
| **TypeORM** | Database abstraction |
| Migrations | Schema versioning |
| Entities | Data models |

## DevOps & Build Tools

### Package Management
| Công nghệ | Mục đích |
|-----------|----------|
| **pnpm** | Fast, disk-efficient package manager |
| **pnpm workspaces** | Monorepo management |

### Build & Development
| Công nghệ | Mục đích |
|-----------|----------|
| **Turbo** | Monorepo build system |
| **Vite** | Frontend build tool |
| **TypeScript** | Type checking |
| **ESLint** | Code linting |
| **Prettier** | Code formatting |

### Containerization
| Công nghệ | Mục đích |
|-----------|----------|
| **Docker** | Container runtime |
| **Docker Compose** | Multi-container orchestration |

## Cần học trước khi bắt đầu

### Bắt buộc
- [ ] JavaScript/TypeScript cơ bản
- [ ] React hooks và functional components
- [ ] Node.js và Express.js
- [ ] REST API concepts
- [ ] Git version control

### Khuyến khích
- [ ] Redux Toolkit
- [ ] TypeORM hoặc ORM tương tự
- [ ] Docker basics
- [ ] LangChain concepts (chains, agents, tools)

### Nâng cao (khi cần)
- [ ] ReactFlow library
- [ ] Material-UI theming
- [ ] WebSocket
- [ ] Queue systems (BullMQ)

## Tiếp theo

Đọc [04-setup-environment.md](./04-setup-environment.md) để cài đặt môi trường phát triển.
