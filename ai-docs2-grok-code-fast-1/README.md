# 🚀 AI-DOCS2 - GROK CODE FAST #1

**Bộ tài liệu nhanh nhất để hiểu và bắt đầu code Flowise**

---

## 📚 CẤU TRÚC TÀI LIỆU

| #   | Tài liệu                                            | ⏱️ Thời gian | ⭐ Độ ưu tiên | 📋 Nội dung chính         |
| --- | --------------------------------------------------- | ------------ | ------------- | ------------------------- |
| 📖  | [README](./README.md)                               | 5 phút       | ⭐⭐⭐        | Bạn đang đọc tài liệu này |
| 🌟  | [01-GROK-FAST](./01-GROK-FAST.md)                   | 10 phút      | ⭐⭐⭐        | Tổng quan siêu nhanh      |
| 🛠️  | [02-SETUP-ENV](./02-SETUP-ENV.md)                   | 15 phút      | ⭐⭐⭐        | Cài đặt môi trường        |
| ⚙️  | [03-RUN-BACKEND](./03-RUN-BACKEND.md)               | 10 phút      | ⭐⭐⭐        | Chạy Backend              |
| 🎨  | [04-RUN-FRONTEND](./04-RUN-FRONTEND.md)             | 10 phút      | ⭐⭐⭐        | Chạy Frontend             |
| 🏗️  | [05-ARCHITECTURE](./05-ARCHITECTURE.md)             | 20 phút      | ⭐⭐⭐        | Kiến trúc hệ thống        |
| 🎯  | [06-FIRST-PULL-REQUEST](./06-FIRST-PULL-REQUEST.md) | 30 phút      | ⭐⭐⭐        | Task đầu tiên             |
| 🔍  | [07-DEBUGGING](./07-DEBUGGING.md)                   | 15 phút      | ⭐⭐          | Debug nhanh               |
| 📝  | [08-GIT-GUIDE](./08-GIT-GUIDE.md)                   | 10 phút      | ⭐⭐          | Git workflow              |
| 💻  | [09-CODING-STANDARDS](./09-CODING-STANDARDS.md)     | 10 phút      | ⭐⭐          | Coding rules              |
| 📚  | [10-GLOSSARY](./10-GLOSSARY.md)                     | 5 phút       | ⭐            | Từ điển                   |

---

## 🎯 QUICK START - 5 BƯỚC ĐỂ BẮT ĐẦU

### Bước 1: Clone & Setup (15 phút)

```bash
git clone https://github.com/FlowiseAI/Flowise.git
cd Flowise
pnpm install
pnpm build
```

### Bước 2: Chạy Project (5 phút)

```bash
# Terminal 1: Backend
pnpm start

# Terminal 2: Frontend
pnpm dev
```

### Bước 3: Verify (5 phút)

- Backend: http://localhost:3000/api/v1/ping
- Frontend: http://localhost:8080

### Bước 4: Tạo Chatflow Đầu Tiên (10 phút)

1. Mở http://localhost:8080
2. Login
3. Tạo Chatflow mới
4. Kéo node "OpenAI" vào canvas
5. Kéo node "Chat Endpoint" vào canvas
6. Nối 2 nodes
7. Save & Deploy

### Bước 5: Chat với AI (5 phút)

- Chat với chatbot bạn vừa tạo
- Thử hỏi: "Hello, what can you do?"

---

## 🎪 WORKFLOW ĐỀ XUẤT

### Cho người mới hoàn toàn

```
Ngày 1: 01-GROK-FAST → 02-SETUP-ENV → 03-RUN-BACKEND → 04-RUN-FRONTEND
Ngày 2: 05-ARCHITECTURE → 06-FIRST-PULL-REQUEST
Ngày 3: 07-DEBUGGING → 08-GIT-GUIDE → 09-CODING-STANDARDS
```

### Cho người có kinh nghiệm

```
2-3 tiếng: 01-GROK-FAST → 02-SETUP-ENV → 05-ARCHITECTURE → 06-FIRST-PULL-REQUEST
```

### Cho người chỉ cần setup nhanh

```
30 phút: 02-SETUP-ENV → 03-RUN-BACKEND → 04-RUN-FRONTEND → Verify
```

---

## 🔧 PREREQUISITES

### System Requirements

- ✅ Node.js 18.15+ hoặc 20+
- ✅ pnpm 9+
- ✅ Git
- ✅ Modern browser (Chrome/Firefox)
- ✅ 4GB RAM (8GB recommended)

### Quick Check

```bash
# Verify Node.js
node --version  # Should be 18.15+ or 20+

# Verify pnpm
pnpm --version  # Should be 9+

# Verify Git
git --version   # Should be 2.x+
```

---

## 🎯 LEARNING OBJECTIVES

Sau khi đọc xong bộ tài liệu này, bạn sẽ có thể:

- ✅ Hiểu Flowise là gì và hoạt động như thế nào
- ✅ Setup môi trường development hoàn chỉnh
- ✅ Chạy cả Backend và Frontend
- ✅ Hiểu kiến trúc tổng quan của hệ thống
- ✅ Tạo và merge Pull Request đầu tiên
- ✅ Debug issues cơ bản
- ✅ Follow coding standards của dự án
- ✅ Sử dụng Git workflow đúng cách

---

## 📞 SUPPORT & HELP

### Immediate Help

- **Slack/Discord**: Ping team member
- **GitHub Issues**: Create issue nếu cần
- **Documentation**: Check docs.flowiseai.com

### Common Issues

- **"pnpm not found"** → `npm install -g pnpm`
- **"Node version"** → Use nvm: `nvm use 20`
- **"Port in use"** → Kill process: `lsof -ti:3000 | xargs kill`
- **"Build fail"** → Increase memory: `NODE_OPTIONS="--max-old-space-size=4096" pnpm build`

### Best Practices

1. **Đọc theo thứ tự** - Đừng skip sections
2. **Thực hành ngay** - Code while reading
3. **Hỏi khi stuck** - Better ask than stuck for hours
4. **Take notes** - Write down important commands
5. **Practice daily** - Consistency > intensity

---

## 🎉 SUCCESS CRITERIA

Bạn đã thành công khi:

- [ ] Có thể chạy `pnpm dev` và thấy cả BE + FE hoạt động
- [ ] Tạo được một chatflow đơn giản và chat được
- [ ] Commit và push code lên GitHub
- [ ] Tạo Pull Request và nhận approval
- [ ] Hiểu được 80% codebase structure

---

## 📈 NEXT STEPS

Sau khi hoàn thành bộ tài liệu này:

1. **Read the codebase** - Explore từng folder
2. **Find a real issue** - Check GitHub Issues
3. **Implement feature** - Start coding
4. **Ask for mentorship** - Work with senior devs
5. **Contribute regularly** - Build momentum

---

## 📊 PROGRESS TRACKER

### Week 1: Foundations

- [ ] Day 1: Environment Setup
- [ ] Day 2: First Chatflow
- [ ] Day 3: Architecture Understanding
- [ ] Day 4: First Pull Request
- [ ] Day 5: Code Review & Merge

### Week 2: Deep Dive

- [ ] Day 1-2: Component Development
- [ ] Day 3-4: Backend Services
- [ ] Day 5: Advanced Features

### Week 3+: Contributions

- [ ] Bug fixes
- [ ] Feature enhancements
- [ ] Documentation improvements
- [ ] Community support

---

## 🎯 MOTIVATION

**"The best way to learn is by doing"**

Bộ tài liệu này được thiết kế để bạn:

- **Learn by building** - Code ngay từ ngày đầu
- **Fail fast** - Debug và fix issues nhanh
- **Build confidence** - Từ simple đến complex
- **Join the team** - Contribute meaningful code

**Remember**: Every expert was once a beginner. Start small, dream big!

---

**🎉 Happy Coding! Welcome to Flowise! 🎉**

---

_Tài liệu này được cập nhật liên tục. Last updated: 2025-01-22_
_Version: grok-code-fast-1.0_
