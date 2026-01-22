# 📘 HƯỚNG DẪN DÀNH CHO NGƯỜI MỚI THAM GIA DỰ ÁN FLOWISE

## Mục lục tổng quát

| #   | Tài liệu                                           | Mô tả                                 | Thời gian đọc |
| --- | -------------------------------------------------- | ------------------------------------- | ------------- |
| 1   | [01-OVERVIEW.md](./01-OVERVIEW.md)                 | Tổng quan dự án Flowise               | 15 phút       |
| 2   | [02-INSTALLATION.md](./02-INSTALLATION.md)         | Hướng dẫn cài đặt môi trường chi tiết | 30 phút       |
| 3   | [03-BACKEND-SETUP.md](./03-BACKEND-SETUP.md)       | Cách chạy và cấu hình Backend         | 25 phút       |
| 4   | [04-FRONTEND-SETUP.md](./04-FRONTEND-SETUP.md)     | Cách chạy và cấu hình Frontend        | 25 phút       |
| 5   | [05-ARCHITECTURE.md](./05-ARCHITECTURE.md)         | Kiến trúc hệ thống chi tiết           | 30 phút       |
| 6   | [06-FIRST-TASK.md](./06-FIRST-TASK.md)             | Hướng dẫn hoàn thành task đầu tiên    | 45 phút       |
| 7   | [07-DEBUGGING.md](./07-DEBUGGING.md)               | Cách debug và troubleshooting         | 20 phút       |
| 8   | [08-GIT-WORKFLOW.md](./08-GIT-WORKFLOW.md)         | Quy trình làm việc với Git            | 15 phút       |
| 9   | [09-CODING-STANDARDS.md](./09-CODING-STANDARDS.md) | Tiêu chuẩn code của dự án             | 20 phút       |
| 10  | [10-GLOSSARY.md](./10-GLOSSARY.md)                 | Từ điển thuật ngữ                     | 15 phút       |

---

## 🎯 Lộ trình học tập khuyến nghị

### Tuần 1: Môi trường & Hiểu biết cơ bản

```
Ngày 1-2:
├── Đọc [01-OVERVIEW.md] - Hiểu Flowise là gì
├── Đọc [05-ARCHITECTURE.md] - Hiểu kiến trúc
└── Đọc [02-INSTALLATION.md] - Chuẩn bị môi trường

Ngày 3-4:
├── Cài đặt môi trường theo hướng dẫn
├── Chạy thành công Backend
├── Chạy thành công Frontend
└── [03-BACKEND-SETUP.md] + [04-FRONTEND-SETUP.md]

Ngày 5:
├── Tạo tài khoản GitHub (nếu chưa có)
├── Fork repository
├── Clone về máy local
└── Thử chạy dự án lần đầu
```

### Tuần 2: Development & Best Practices

```
Ngày 1-2:
├── Đọc [08-GIT-WORKFLOW.md]
├── Đọc [09-CODING-STANDARDS.md]
└── Thực hành tạo branch, commit, push

Ngày 3-4:
├── Đọc [06-FIRST-TASK.md]
├── Chọn một issue nhỏ để fix
├── Áp dụng coding standards
└── Hoàn thành task đầu tiên

Ngày 5:
├── Đọc [07-DEBUGGING.md]
├── Thực hành debug
├── Tổng kết tuần
└── Đặt câu hỏi cho tuần tiếp theo
```

### Tuần 3+: Nâng cao

```
Ngày 1:
└── Đọc [10-GLOSSARY.md] - Nắm vững thuật ngữ

Ngày 2-5:
├── Deep dive vào phần mình phụ trách
├── Đặt câu hỏi khi không hiểu
└── Tham gia code review
```

---

## 🚀 Bắt đầu nhanh (Quick Start)

Nếu bạn muốn bắt đầu ngay lập tức:

1. **Clone repository:**

```bash
git clone https://github.com/FlowiseAI/Flowise.git
cd Flowise
```

2. **Cài đặt dependencies:**

```bash
pnpm install
```

3. **Build project:**

```bash
pnpm build
```

4. **Chạy development mode:**

```bash
pnpm dev
```

5. **Mở trình duyệt:**

- Frontend: http://localhost:8080
- Backend API: http://localhost:3000
- Health check: http://localhost:3000/api/v1/ping

---

## ❓ Khi cần hỗ trợ

### Thứ tự ưu tiên khi gặp vấn đề:

1. **Tự tìm hiểu:** Đọc tài liệu trong folder này
2. **Tìm kiếm:** Search trong tài liệu, Google, Stack Overflow
3. **Tự debug:** Sử dụng logs, breakpoint, DevTools
4. **Hỏi teammates:** Ping trên Slack/Discord
5. **Tạo issue:** Nếu là bug thật sự

### Cách hỏi hiệu quả:

```
🙋 Vấn đề: [Mô tả ngắn gọn]

📋 Đã thử:
- [ ] Cách thử 1
- [ ] Cách thử 2

🔍 Thông tin:
- Error message: [Copy error]
- Logs: [Copy relevant logs]
- Screenshots: [Nếu có]

🎯 Mong muốn: [Mô tả kết quả mong đợi]
```

---

## 📞 Liên hệ

| Kênh               | Mục đích                   |
| ------------------ | -------------------------- |
| Slack/Discord      | Hỏi nhanh, thảo luận       |
| GitHub Issues      | Báo lỗi, đề xuất tính năng |
| GitHub Discussions | Hỏi đáp, chia sẻ           |
| Email              | Vấn đề riêng tư            |

---

## 📚 Tài liệu bổ sung

- [README chính thức](../README.md)
- [Hướng dẫn đóng góp](../CONTRIBUTING.md)
- [Tài liệu Flowise](https://docs.flowiseai.com)
- [GitHub Repository](https://github.com/FlowiseAI/Flowise)

---

## 🎉 Chào mừng!

Chào mừng bạn đến với đội ngũ Flowise!

Hãy dành thời gian đọc kỹ các tài liệu trong folder này. Nếu có bất kỳ câu hỏi nào, đừng ngại hỏi. Chúc bạn có một trải nghiệm làm việc tuyệt vời!

---

**Cập nhật lần cuối:** 2025-01-22
**Phiên bản:** 2.0
