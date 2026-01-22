# Flowise - Hướng Dẫn Bắt Đầu

Chào mừng bạn đến với dự án Flowise! Đây là tài liệu chính thức dành cho thành viên mới tham gia dự án.

## 📋 Mục Lục

- [Flowise là gì?](#flowise-là-gì)
- [Cấu trúc dự án](#cấu-trúc-dự-án)
- [Môi trường phát triển](#môi trường-phát triển)
- [Lộ trình onboarding](#lộ-trình-onboarding)
- [Tài liệu chi tiết](#tài-liệu-chi-tiết)
- [Liên hệ & hỗ trợ](#liên-hệ--hỗ-trợ)

---

## Flowise là gì?

Flowise là một nền tảng **Drag & Drop LLM Apps Builder** (Xây dựng ứng dụng AI bằng cách kéo thả) cho phép người dùng tạo chatbot, agent và ứng dụng AI một cách trực quan mà không cần viết code.

### ✨ Tính năng chính

- **Visual Builder**: Tạo chatflow bằng cách kéo thả các node trên giao diện
- **Hỗ trợ 100+ LLM Models**: OpenAI, Anthropic, Claude, Google Gemini, Ollama, Groq, v.v.
- **Custom Nodes**: Tự tạo node tùy chỉnh cho nhu cầu đặc biệt
- **Vector Stores**: Hỗ trợ nhiều vector stores (Pinecone, Qdrant, Weaviate, v.v.)
- **Document Loaders**: Upload và xử lý nhiều loại tài liệu
- **Memory Management**: Quản lý lịch sử hội thoại
- **Multi-Agent**: Xây dựng hệ thống multi-agent phức tạp
- **Evaluation**: Đánh giá và test chatflow tự động

### 🏗️ Kiến trúc kỹ thuật

```
Flowise = Backend (Node.js) + Frontend (React) + Components (TypeScript)
```

---

## Cấu trúc dự án

Dự án Flowise là một **Monorepo** quản lý bằng pnpm workspace:

```
Flowise/
├── packages/
│   ├── server/         # Backend API (Node.js, Express, TypeORM)
│   ├── ui/             # Frontend (React, Material-UI)
│   ├── components/     # Custom Nodes (TypeScript, LangChain)
│   └── api-documentation/ # Swagger API Docs
├── docker/             # Docker config cho deployment
├── metrics/            # Monitoring & metrics
└── ai-docs/            # 📚 Tài liệu nội bộ (folder này)
```

---

## Môi trường phát triển

### Yêu cầu hệ thống

| Công nghệ | Version tối thiểu          |
| --------- | -------------------------- |
| Node.js   | >=18.15.0 <19.0.0 hoặc ^20 |
| pnpm      | >=9                        |
| Git       | bất kỳ                     |

### Các công cụ cần thiết

```bash
# Cài đặt Node.js (nếu chưa có)
# Tải từ: https://nodejs.org

# Cài đặt pnpm
npm install -g pnpm

# Kiểm tra phiên bản
node --version
pnpm --version
```

---

## Lộ trình Onboarding

### Tuần 1: Thiết lập môi trường & Hiểu kiến trúc cơ bản

- [ ] Day 1-2: Setup môi trường phát triển
- [ ] Day 3: Chạy thành công cả backend và frontend
- [ ] Day 4: Tìm hiểu về Flowise interface và core concepts
- [ ] Day 5: Xây dựng một chatflow đơn giản trên UI

### Tuần 2: Deep dive vào codebase

- [ ] Backend: Tìm hiểu về routes, controllers, services
- [ ] Frontend: Tìm hiểu về React components, store, API calls
- [ ] Components: Tìm hiểu về Node architecture, LangChain integration
- [ ] Database: Tìm hiểu về TypeORM entities, migrations

### Tuần 3: Đóng góp đầu tiên

- [ ] Fix một bug nhỏ (check [Issues](https://github.com/FlowiseAI/Flowise/issues))
- [ ] Tạo một custom node đơn giản
- [ ] Submit Pull Request đầu tiên

---

## Tài liệu chi tiết

Dưới đây là các tài liệu chi tiết để bạn bắt đầu:

### 🚀 Bắt đầu nhanh

| Tài liệu                                     | Mô tả                                  | Độ ưu tiên |
| -------------------------------------------- | -------------------------------------- | ---------- |
| [KIEN-TRUC.md](./KIEN-TRUC.md)               | Kiến trúc tổng quan của dự án          | ⭐⭐⭐     |
| [CAU-TRUC-THU-MUC.md](./CAU-TRUC-THU-MUC.md) | Chi tiết cấu trúc thư mục từng package | ⭐⭐⭐     |
| [CHAY-BACKEND.md](./CHAY-BACKEND.md)         | Hướng dẫn chi tiết chạy backend        | ⭐⭐⭐     |
| [CHAY-FRONTEND.md](./CHAY-FRONTEND.md)       | Hướng dẫn chi tiết chạy frontend       | ⭐⭐⭐     |

### 📖 Tài liệu chuyên sâu

| Tài liệu                                         | Mô tả                                  | Độ ưu tiên |
| ------------------------------------------------ | -------------------------------------- | ---------- |
| [BACKEND-DEEP-DIVE.md](./BACKEND-DEEP-DIVE.md)   | Tìm hiểu sâu về backend architecture   | ⭐⭐       |
| [FRONTEND-DEEP-DIVE.md](./FRONTEND-DEEP-DIVE.md) | Tìm hiểu sâu về frontend architecture  | ⭐⭐       |
| [COMPONENTS-GUIDE.md](./COMPONENTS-GUIDE.md)     | Hướng dẫn tạo custom nodes             | ⭐⭐⭐     |
| [DATABASE-GUIDE.md](./DATABASE-GUIDE.md)         | Hướng dẫn làm việc với database        | ⭐         |
| [QUY-TRINH-DEV.md](./QUY-TRINH-DEV.md)           | Quy trình development & best practices | ⭐⭐⭐     |

### 📖 Tài liệu tham khảo

| Tài liệu                                                 | Mô tả                                   |
| -------------------------------------------------------- | --------------------------------------- |
| [THUAT-NGU-CHUYEN-NGANH.md](./THUAT-NGU-CHUYEN-NGANH.md) | Thuật ngữ chuyên ngành AI/LLM           |
| [TRO-GIUP-THUONG GAP.md](./TRO-GIUP-THUONG-GAP.md)       | Các vấn đề thường gặp & cách giải quyết |

---

## Quy tắc đặt câu hỏi

Khi gặp vấn đề, hãy làm theo thứ tự sau:

1. **Tìm kiếm trước**: Check tài liệu trong folder `ai-docs`, check [GitHub Discussions](https://github.com/FlowiseAI/Flowise/discussions)
2. **Tự debug**: Sử dụng `console.log`, debugger, check logs
3. **Hỏi teammates**: Ping trên Slack/Discord với context đầy đủ
4. **Mở issue**: Nếu là bug, tạo issue trên GitHub với template

### Template câu hỏi hiệu quả

```
🙋 Tôi đang gặp vấn đề về [chủ đề]

❌ Vấn đề: [Mô tả ngắn gọn vấn đề]

✅ Tôi đã thử:
- [ ] Option 1
- [ ] Option 2

📸 Screenshot/logs: [Đính kèm nếu có]

🎯 Mục tiêu: Tôi muốn đạt được [kết quả mong muốn]
```

---

## Link hữu ích

- **Official Website**: https://flowiseai.com
- **GitHub Repository**: https://github.com/FlowiseAI/Flowise
- **Documentation**: https://docs.flowiseai.com
- **Discord Community**: https://discord.gg/jbaHfsRVBW
- **Contributing Guide**: [CONTRIBUTING.md](../CONTRIBUTING.md)

---

## Quick Start Checklist

Dành cho bạn muốn bắt đầu ngay lập tức:

- [ ] Fork repository
- [ ] Clone repo về máy: `git clone <your-fork-url>`
- [ ] Install dependencies: `pnpm install`
- [ ] Build project: `pnpm build`
- [ ] Chạy dev mode: `pnpm dev`
- [ ] Mở http://localhost:8080
- [ ] Đọc [CHAY-BACKEND.md](./CHAY-BACKEND.md) và [CHAY-FRONTEND.md](./CHAY-FRONTEND.md)

---

## 🎉 Chào mừng bạn!

Chúc bạn có một trải nghiệm làm việc tuyệt vời với Flowise! Đừng ngần ngại hỏi nếu có bất kỳ câu hỏi nào.

---

_Bài viết cập nhật lần cuối: 2025-01-22_
