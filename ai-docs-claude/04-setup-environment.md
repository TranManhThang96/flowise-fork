# 04 - Cài đặt môi trường phát triển

## Yêu cầu hệ thống

### Bắt buộc

| Phần mềm | Version | Kiểm tra |
|----------|---------|----------|
| **Node.js** | >=18.15.0 <19.0.0 hoặc ^20 | `node --version` |
| **pnpm** | >=8.0.0 | `pnpm --version` |
| **Git** | Bất kỳ | `git --version` |

### Tùy chọn (cho production)

| Phần mềm | Mục đích |
|----------|----------|
| **Docker** | Containerization |
| **PostgreSQL** | Production database |
| **Redis** | Queue mode, caching |

## Bước 1: Cài đặt Node.js

### Sử dụng nvm (Khuyến nghị)

```bash
# Cài đặt nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Reload shell
source ~/.bashrc  # hoặc ~/.zshrc

# Cài đặt Node.js 20
nvm install 20
nvm use 20

# Kiểm tra
node --version  # v20.x.x
```

### Sử dụng package manager

```bash
# Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# macOS (Homebrew)
brew install node@20
```

## Bước 2: Cài đặt pnpm

```bash
# Cài đặt pnpm globally
npm install -g pnpm

# Kiểm tra
pnpm --version  # 8.x.x hoặc 9.x.x
```

## Bước 3: Clone repository

```bash
# Clone repo
git clone <repository-url>
cd Flowise

# Hoặc nếu đã có repo
cd /path/to/Flowise
```

## Bước 4: Cài đặt dependencies

```bash
# Cài đặt tất cả dependencies cho monorepo
pnpm install
```

**Lưu ý**: Quá trình này có thể mất vài phút do số lượng dependencies lớn.

## Bước 5: Cấu hình Environment Variables

### Server (.env)

```bash
# Copy file mẫu
cp packages/server/.env.example packages/server/.env

# Mở và chỉnh sửa
nano packages/server/.env  # hoặc code packages/server/.env
```

**Cấu hình tối thiểu cho development**:

```bash
# packages/server/.env

# Server port
PORT=3000

# Database (SQLite cho development)
DATABASE_TYPE=sqlite
DATABASE_PATH=./flowise.db

# Storage
STORAGE_TYPE=local
BLOB_STORAGE_PATH=./storage

# Logging
LOG_LEVEL=debug
LOG_PATH=./logs

# CORS (cho development)
CORS_ORIGINS=*

# Disable auth cho development (optional)
# FLOWISE_USERNAME=
# FLOWISE_PASSWORD=
```

### UI (.env)

```bash
# Copy file mẫu
cp packages/ui/.env.example packages/ui/.env

# Mở và chỉnh sửa
nano packages/ui/.env
```

**Cấu hình cho development**:

```bash
# packages/ui/.env

# Development server port
VITE_PORT=8080
```

## Bước 6: Build dự án

```bash
# Build tất cả packages
pnpm build
```

**Thứ tự build** (Turbo tự động xử lý):
1. `components` - Build trước vì server phụ thuộc
2. `server` - Build sau components
3. `ui` - Build song song với server
4. `api-documentation` - Build cuối

## Bước 7: Kiểm tra cài đặt

```bash
# Chạy development mode
pnpm dev

# Mở browser
# Frontend: http://localhost:8080
# Backend API: http://localhost:3000
```

## Cấu trúc thư mục sau khi cài đặt

```
Flowise/
├── node_modules/              # Root dependencies
├── packages/
│   ├── server/
│   │   ├── node_modules/      # Server dependencies
│   │   ├── dist/              # Compiled TypeScript
│   │   ├── .env               # Environment config
│   │   └── ...
│   ├── ui/
│   │   ├── node_modules/      # UI dependencies
│   │   ├── dist/              # Built frontend (sau pnpm build)
│   │   ├── .env               # Environment config
│   │   └── ...
│   ├── components/
│   │   ├── node_modules/
│   │   ├── dist/
│   │   └── ...
│   └── api-documentation/
│       └── ...
└── ...
```

## IDE Setup (VS Code)

### Extensions khuyến nghị

```json
// .vscode/extensions.json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "ms-vscode.vscode-typescript-next",
    "formulahendry.auto-rename-tag",
    "christian-kohler.path-intellisense"
  ]
}
```

### Settings khuyến nghị

```json
// .vscode/settings.json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.tsdk": "node_modules/typescript/lib"
}
```

## Xử lý lỗi thường gặp khi cài đặt

### Lỗi: "pnpm: command not found"

```bash
# Cài đặt lại pnpm
npm install -g pnpm

# Hoặc sử dụng corepack (Node.js 16.13+)
corepack enable
corepack prepare pnpm@latest --activate
```

### Lỗi: Node.js version không đúng

```bash
# Kiểm tra version
node --version

# Sử dụng nvm để chuyển version
nvm install 20
nvm use 20
```

### Lỗi: Permission denied

```bash
# Linux/macOS - Không dùng sudo với pnpm
# Thay vào đó, fix npm permissions
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Lỗi: Build failed

```bash
# Clean và rebuild
pnpm clean
pnpm install
pnpm build
```

### Lỗi: Port đã được sử dụng

```bash
# Kiểm tra process đang dùng port
lsof -i :3000
lsof -i :8080

# Kill process
kill -9 <PID>

# Hoặc đổi port trong .env
```

## Tiếp theo

- Đọc [05-run-backend.md](./05-run-backend.md) để chạy Backend
- Đọc [06-run-frontend.md](./06-run-frontend.md) để chạy Frontend
