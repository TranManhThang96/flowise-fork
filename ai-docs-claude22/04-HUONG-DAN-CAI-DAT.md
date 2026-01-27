# 04. Hướng Dẫn Cài Đặt Môi Trường

## Yêu Cầu Hệ Thống

### Bắt Buộc

| Phần mềm | Phiên bản | Kiểm tra |
|----------|-----------|----------|
| Node.js | >=18.15.0 <19.0.0 hoặc >=20 | `node --version` |
| PNPM | >=9 | `pnpm --version` |
| Git | Mới nhất | `git --version` |

### Khuyến Nghị

| Tài nguyên | Yêu cầu |
|------------|---------|
| RAM | >= 8GB |
| Disk | >= 10GB trống |
| OS | macOS, Linux, Windows (WSL2) |

## Bước 1: Cài Đặt Node.js

### Sử dụng NVM (Khuyến nghị)

```bash
# Cài đặt NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Reload shell
source ~/.bashrc  # hoặc ~/.zshrc

# Cài đặt Node.js 20
nvm install 20
nvm use 20

# Verify
node --version  # Phải hiển thị v20.x.x
```

### Cài Đặt Trực Tiếp

**macOS (Homebrew):**
```bash
brew install node@20
```

**Ubuntu/Debian:**
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**Windows:**
- Tải từ https://nodejs.org/
- Hoặc sử dụng WSL2 (khuyến nghị)

## Bước 2: Cài Đặt PNPM

```bash
# Cài đặt PNPM globally
npm install -g pnpm

# Verify
pnpm --version  # Phải >= 9
```

## Bước 3: Clone Repository

```bash
# Clone repo
git clone https://github.com/FlowiseAI/Flowise.git

# Di chuyển vào thư mục
cd Flowise
```

## Bước 4: Cài Đặt Dependencies

```bash
# Cài đặt tất cả dependencies cho monorepo
pnpm install
```

**Lưu ý:** Quá trình này có thể mất vài phút do số lượng dependencies lớn.

### Xử Lý Lỗi Thường Gặp

#### Lỗi: "ERR_PNPM_PEER_DEP_ISSUES"
```bash
# Bỏ qua peer dependency warnings (đã được config trong .npmrc)
pnpm install --no-strict-peer-dependencies
```

#### Lỗi: "EACCES permission denied"
```bash
# Sửa quyền npm global
sudo chown -R $(whoami) ~/.npm
sudo chown -R $(whoami) ~/.pnpm-store
```

#### Lỗi: Node version không đúng
```bash
# Kiểm tra version
node --version

# Nếu sai, dùng NVM để switch
nvm use 20
```

## Bước 5: Build Dự Án

```bash
# Build tất cả packages
pnpm build
```

**Thứ tự build (tự động bởi Turbo):**
1. `packages/components` - Build trước vì server phụ thuộc
2. `packages/server` - Build backend
3. `packages/ui` - Build frontend
4. `packages/api-documentation` - Build docs

### Xử Lý Lỗi Build

#### Lỗi TypeScript
```bash
# Clean và rebuild
pnpm clean
pnpm build
```

#### Lỗi Memory (JavaScript heap out of memory)
```bash
# Tăng memory limit
export NODE_OPTIONS="--max-old-space-size=8192"
pnpm build
```

## Bước 6: Cấu Hình Environment

### Server Environment

```bash
# Copy template
cp packages/server/.env.example packages/server/.env

# Mở file và chỉnh sửa
nano packages/server/.env  # hoặc dùng editor khác
```

**Cấu hình tối thiểu:**
```env
PORT=3000
```

### UI Environment

```bash
# Copy template
cp packages/ui/.env.example packages/ui/.env

# Mở file và chỉnh sửa
nano packages/ui/.env
```

**Cấu hình tối thiểu:**
```env
VITE_PORT=8080
```

## Bước 7: Verify Cài Đặt

```bash
# Chạy development mode
pnpm dev

# Mở browser:
# - Frontend: http://localhost:8080
# - Backend API: http://localhost:3000
```

Nếu thấy giao diện Flowise, bạn đã cài đặt thành công!

## Cấu Trúc Sau Khi Cài Đặt

```
Flowise/
├── node_modules/           # Root dependencies
├── packages/
│   ├── server/
│   │   ├── node_modules/   # Server dependencies
│   │   ├── dist/           # Compiled server code
│   │   └── .env            # Server config (bạn tạo)
│   ├── ui/
│   │   ├── node_modules/   # UI dependencies
│   │   ├── build/          # Compiled UI (sau khi build)
│   │   └── .env            # UI config (bạn tạo)
│   └── components/
│       ├── node_modules/
│       └── dist/           # Compiled components
└── ...
```

## IDE Setup (VS Code)

### Extensions Khuyến Nghị

1. **ESLint** - Linting JavaScript/TypeScript
2. **Prettier** - Code formatting
3. **TypeScript Vue Plugin (Volar)** - TypeScript support
4. **GitLens** - Git integration
5. **Thunder Client** - API testing

### Workspace Settings

Tạo file `.vscode/settings.json`:
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "typescript.tsdk": "node_modules/typescript/lib",
  "eslint.workingDirectories": [
    "packages/server",
    "packages/ui",
    "packages/components"
  ]
}
```

## Checklist Hoàn Thành

- [ ] Node.js >= 18.15.0 hoặc >= 20 đã cài
- [ ] PNPM >= 9 đã cài
- [ ] Repository đã clone
- [ ] `pnpm install` thành công
- [ ] `pnpm build` thành công
- [ ] File `.env` đã tạo cho server và ui
- [ ] `pnpm dev` chạy được
- [ ] Truy cập http://localhost:8080 thấy giao diện

## Tiếp Theo

Đọc [05-CHAY-BACKEND.md](./05-CHAY-BACKEND.md) để hiểu chi tiết cách chạy Backend.
