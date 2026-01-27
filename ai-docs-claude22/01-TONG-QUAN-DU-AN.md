# 01. Tổng Quan Dự Án Flowise

## Flowise Là Gì?

**Flowise** là một nền tảng xây dựng AI Agent và Chatflow bằng giao diện kéo-thả (drag-and-drop). Dự án cho phép người dùng tạo các ứng dụng AI phức tạp mà không cần viết nhiều code.

### Tính Năng Chính

- **Visual Flow Builder**: Xây dựng AI workflow bằng giao diện trực quan
- **LangChain Integration**: Tích hợp sâu với LangChain ecosystem
- **Multi-Model Support**: Hỗ trợ nhiều AI providers (OpenAI, Anthropic, Google AI, Mistral...)
- **Vector Database**: Tích hợp nhiều vector stores (Pinecone, Qdrant, Chroma...)
- **Document Processing**: Xử lý nhiều loại tài liệu (PDF, Word, CSV, Web...)
- **API & Embedding**: Expose chatflow thành API hoặc embed vào website

## Tech Stack Tổng Quan

### Backend
| Công nghệ | Mục đích | Phiên bản |
|-----------|----------|-----------|
| Node.js | Runtime | >=18.15.0 hoặc ^20 |
| Express.js | Web framework | ^4.17.3 |
| TypeORM | ORM | ^0.3.6 |
| BullMQ | Queue system | 5.45.2 |
| Passport.js | Authentication | ^0.7.0 |

### Frontend
| Công nghệ | Mục đích | Phiên bản |
|-----------|----------|-----------|
| React | UI framework | ^18.2.0 |
| Vite | Build tool | ^5.0.2 |
| Material-UI | Component library | 5.15.0 |
| ReactFlow | Flow editor | ^11.5.6 |
| Redux Toolkit | State management | ^2.2.7 |

### AI/ML
| Công nghệ | Mục đích |
|-----------|----------|
| LangChain | AI orchestration |
| OpenAI SDK | GPT models |
| Anthropic SDK | Claude models |
| Google AI | Gemini models |

### Database Hỗ Trợ
- SQLite (mặc định, dùng cho development)
- PostgreSQL (khuyến nghị cho production)
- MySQL
- MariaDB

## Kiến Trúc Monorepo

Flowise sử dụng **monorepo** với **PNPM workspaces** và **Turbo** để quản lý build.

```
flowise/
├── packages/
│   ├── server/          # Backend API (Express + TypeORM)
│   ├── ui/              # Frontend (React + Vite)
│   ├── components/      # AI nodes & integrations
│   └── api-documentation/  # Swagger docs
├── docker/              # Docker configs
├── package.json         # Root config
├── pnpm-workspace.yaml  # Workspace config
└── turbo.json           # Build orchestration
```

## Yêu Cầu Hệ Thống

### Bắt Buộc
- **Node.js**: >= 18.15.0 < 19.0.0 hoặc >= 20
- **PNPM**: >= 9
- **Git**: Phiên bản mới nhất

### Khuyến Nghị
- **RAM**: >= 8GB
- **Disk**: >= 10GB trống
- **OS**: macOS, Linux, hoặc Windows với WSL2

## Links Quan Trọng

- **GitHub**: https://github.com/FlowiseAI/Flowise
- **Documentation**: https://docs.flowiseai.com
- **Discord Community**: https://discord.gg/flowise

## Tiếp Theo

Đọc [02-KIEN-TRUC-HE-THONG.md](./02-KIEN-TRUC-HE-THONG.md) để hiểu chi tiết kiến trúc hệ thống.
