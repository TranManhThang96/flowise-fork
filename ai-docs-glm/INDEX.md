# AI-Docs - Tài Liệu Nội Bộ Flowise

Chào mừng đến với bộ tài liệu nội bộ của Flowise! Đây là tài liệu dành cho thành viên mới tham gia dự án.

## 📚 Cấu trúc tài liệu

```
ai-docs/
├── README.md                      # Bắt đầu từ đây!
├── KIEN-TRUC.md                  # Kiến trúc tổng quan
├── CAU-TRUC-THU-MUC.md          # Cấu trúc thư mục chi tiết
├── CHAY-BACKEND.md               # Hướng dẫn chạy backend
├── CHAY-FRONTEND.md              # Hướng dẫn chạy frontend
├── COMPONENTS-GUIDE.md            # Hướng dẫn tạo custom nodes
├── QUY-TRINH-DEV.md             # Quy trình development & best practices
├── TRO-GIUP-THUONG-GAP.md       # Các vấn đề thường gặp
└── THUAT-NGU-CHUYEN-NGANH.md    # Thuật ngữ chuyên ngành
```

---

## 🚀 Lộ trình đọc tài liệu (cho người mới)

### Phase 1: Khởi động (2-4 hours)

| Thứ tự | Tài liệu                                     | Thời gian | Mục tiêu                 |
| ------ | -------------------------------------------- | --------- | ------------------------ |
| 1      | [README.md](./README.md)                     | 30 min    | Hiểu tổng quan dự án     |
| 2      | [KIEN-TRUC.md](./KIEN-TRUC.md)               | 45 min    | Hiểu kiến trúc tổng quan |
| 3      | [CAU-TRUC-THU-MUC.md](./CAU-TRUC-THU-MUC.md) | 30 min    | Biết cấu trúc thư mục    |

### Phase 2: Setup môi trường (2-3 hours)

| Thứ tự | Tài liệu                               | Thời gian | Mục tiêu              |
| ------ | -------------------------------------- | --------- | --------------------- |
| 4      | [CHAY-BACKEND.md](./CHAY-BACKEND.md)   | 60 min    | Chạy được backend     |
| 5      | [CHAY-FRONTEND.md](./CHAY-FRONTEND.md) | 60 min    | Chạy được frontend    |
| 6      | Practice                               | 30 min    | Tạo chatflow đầu tiên |

### Phase 3: Deep dive (4-6 hours)

| Thứ tự | Tài liệu                                                 | Thời gian | Mục tiêu                   |
| ------ | -------------------------------------------------------- | --------- | -------------------------- |
| 7      | [QUY-TRINH-DEV.md](./QUY-TRINH-DEV.md)                   | 60 min    | Hiểu quy trình dev         |
| 8      | [COMPONENTS-GUIDE.md](./COMPONENTS-GUIDE.md)             | 90 min    | Tạo custom node đầu tiên   |
| 9      | [THUAT-NGU-CHUYEN-NGANH.md](./THUAT-NGU-CHUYEN-NGANH.md) | 60 min    | Nắm thuật ngữ chuyên ngành |

### Phase 4: Troubleshooting (1-2 hours)

| Thứ tự | Tài liệu                                           | Thời gian | Mục tiêu                       |
| ------ | -------------------------------------------------- | --------- | ------------------------------ |
| 10     | [TRO-GIUP-THUONG-GAP.md](./TRO-GIUP-THUONG-GAP.md) | 60 min    | Biết cách xử lý lỗi thường gặp |

---

## 📖 Mô tả chi tiết từng tài liệu

### 1. [README.md](./README.md)

**Chủ đề**: Tổng quan dự án & Onboarding guide

**Nội dung**:

- Flowise là gì?
- Tính năng chính
- Kiến trúc ở mức cao
- Yêu cầu hệ thống
- Lộ trình onboarding

**Độ ưu tiên**: ⭐⭐⭐ (Bắt buộc đọc)

---

### 2. [KIEN-TRUC.md](./KIEN-TRUC.md)

**Chủ đề**: Kiến trúc tổng quan

**Nội dung**:

- Sơ đồ kiến trúc Backend, Frontend, Components
- Các thành phần chính
- Data flow (tạo chatflow, execute chatflow)
- Công nghệ stack
- Principles & Patterns

**Độ ưu tiên**: ⭐⭐⭐ (Bắt buộc đọc)

---

### 3. [CAU-TRUC-THU-MUC.md](./CAU-TRUC-THU-MUC.md)

**Chủ đề**: Cấu trúc thư mục chi tiết

**Nội dung**:

- Cấu trúc Server package
- Cấu trúc UI package
- Cấu trúc Components package
- Các file quan trọng

**Độ ưu tiên**: ⭐⭐⭐ (Bắt buộc đọc)

---

### 4. [CHAY-BACKEND.md](./CHAY-BACKEND.md)

**Chủ đề**: Hướng dẫn chạy backend

**Nội dung**:

- Yêu cầu hệ thống
- Cài đặt môi trường (step-by-step)
- Cấu hình database
- Các mode chạy backend (dev, production, worker)
- Kiểm tra backend đã chạy thành công
- Debugging
- Vấn đề thường gặp

**Độ ưu tiên**: ⭐⭐⭐ (Bắt buộc đọc)

---

### 5. [CHAY-FRONTEND.md](./CHAY-FRONTEND.md)

**Chủ đề**: Hướng dẫn chạy frontend

**Nội dung**:

- Yêu cầu hệ thống
- Cấu trúc frontend
- Cấu hình môi trường
- Các mode chạy frontend (dev, production)
- Tìm hiểu về UI components
- Debugging
- Vấn đề thường gặp

**Độ ưu tiên**: ⭐⭐⭐ (Bắt buộc đọc)

---

### 6. [COMPONENTS-GUIDE.md](./COMPONENTS-GUIDE.md)

**Chủ đề**: Hướng dẫn tạo custom nodes

**Nội dung**:

- Node là gì?
- Kiến trúc Node (INode interface)
- Quick start - Tạo custom node đầu tiên
- Các loại node thường gặp (LLM, Tool, Vector Store, Chain)
- Node development chi tiết
- Testing custom nodes
- Best practices

**Độ ưu tiên**: ⭐⭐⭐ (Quan trọng cho dev)

---

### 7. [QUY-TRINH-DEV.md](./QUY-TRINH-DEV.md)

**Chủ đề**: Quy trình development & best practices

**Nội dung**:

- Quy trình development
- Git workflow (branch naming, commit messages)
- Code style & best practices (TypeScript, React, Backend)
- Testing guidelines
- Code review process
- Debugging tips
- Performance tips

**Độ ưu tiên**: ⭐⭐⭐ (Bắt buộc cho dev)

---

### 8. [TRO-GIUP-THUONG-GAP.md](./TRO-GIUP-THUONG-GAP.md)

**Chủ đề**: Các vấn đề thường gặp & giải pháp

**Nội dung**:

- Cài đặt & Setup issues
- Backend issues
- Frontend issues
- Components issues
- Database issues
- Development issues
- Performance issues
- Deployment issues
- Debugging tips
- Emergency recovery

**Độ ưu tiên**: ⭐⭐ (Tham khảo khi gặp lỗi)

---

### 9. [THUAT-NGU-CHUYEN-NGANH.md](./THUAT-NGU-CHUYEN-NGANH.md)

**Chủ đề**: Thuật ngữ chuyên ngành AI/LLM

**Nội dung**:

- AI & Machine Learning terms
- Large Language Models (LLM) concepts
- LangChain concepts
- Flowise specific terms
- Database & Storage terms
- Development terms
- Infrastructure & DevOps terms

**Độ ưu tiên**: ⭐⭐ (Tham khảo khi cần)

---

## 🎯 Theo vai trò

### Frontend Developer

Đọc theo thứ tự:

1. README.md
2. KIEN-TRUC.md
3. CHAY-FRONTEND.md
4. CAU-TRUC-THU-MUC.md
5. QUY-TRINH-DEV.md
6. TRO-GIUP-THUONG-GAP.md

### Backend Developer

Đọc theo thứ tự:

1. README.md
2. KIEN-TRUC.md
3. CHAY-BACKEND.md
4. CAU-TRUC-THU-MUC.md
5. QUY-TRINH-DEV.md
6. TRO-GIUP-THUONG-GAP.md

### Fullstack Developer

Đọc theo thứ tự:

1. README.md
2. KIEN-TRUC.md
3. CAU-TRUC-THU-MUC.md
4. CHAY-BACKEND.md
5. CHAY-FRONTEND.md
6. COMPONENTS-GUIDE.md
7. QUY-TRINH-DEV.md
8. THUAT-NGU-CHUYEN-NGANH.md
9. TRO-GIUP-THUONG-GAP.md

### AI/ML Engineer

Đọc theo thứ tự:

1. README.md
2. KIEN-TRUC.md
3. COMPONENTS-GUIDE.md
4. THUAT-NGU-CHUYEN-NGANH.md
5. QUY-TRINH-DEV.md

---

## 💡 Tips khi đọc tài liệu

1. **Đọc theo lộ trình**: Đừng đọc tất cả một lần. Đọc theo phase trên.
2. **Thực hành ngay**: Sau khi đọc mỗi phần, hãy thực hành ngay để củng cố kiến thức.
3. **Ghi chú**: Ghi lại những điểm quan trọng và questions.
4. **Hỏi nếu không hiểu**: Đừng ngại hỏi teammates hoặc mở discussion.
5. **Update tài liệu**: Nếu bạn thấy tài liệu thiếu hoặc sai, hãy update nó!

---

## 🔗 Tài liệu tham khảo khác

- [AGENTS.md](../AGENTS.md) - Coding guidelines cho AI agents
- [README.md](../README.md) - Main project README
- [CONTRIBUTING.md](../CONTRIBUTING.md) - Contributing guide
- [GitHub Documentation](https://docs.flowiseai.com) - Official Flowise documentation
- [LangChain Documentation](https://js.langchain.com/) - LangChain JS docs
- [React Documentation](https://react.dev/) - React docs

---

## 🆘 Cần giúp đỡ?

Nếu bạn cần giúp đỡ:

1. **Search trước**: Check tài liệu trong `ai-docs/`
2. **Check GitHub**: [Issues](https://github.com/FlowiseAI/Flowise/issues), [Discussions](https://github.com/FlowiseAI/Flowise/discussions)
3. **Ask trong team**: Ping trong Slack/Discord với context đầy đủ
4. **Mở issue**: Nếu là bug, tạo issue trên GitHub với template

---

## 📝 Feedback

Nếu bạn có feedback hoặc muốn cải thiện tài liệu:

- Open PR với changes
- Hoặc ping tech lead để discuss

---

Chúc bạn có một trải nghiệm làm việc tuyệt vời với Flowise! 🎉

---

_Bài viết cập nhật lần cuối: 2025-01-22_
