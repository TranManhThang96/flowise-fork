# 02-INSTALLATION.md - Hướng Dẫn Cài Đặt Môi Trường Chi Tiết

## Mục lục

- [Tổng quan](#tổng-quan)
- [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
- [Bước 1: Cài đặt công cụ cơ bản](#bước-1-cài-đặt-công-cụ-cơ-bản)
- [Bước 2: Clone repository](#bước-2-clone-repository)
- [Bước 3: Cài đặt pnpm và dependencies](#bước-3-cài-đặt-pnpm-và-dependencies)
- [Bước 4: Cấu hình môi trường](#bước-4-cấu-hình-môi-trường)
- [Bước 5: Build project](#bước-5-build-project)
- [Bước 6: Thiết lập database](#bước-6-thiết-lập-database)
- [Bước 7: Verify installation](#bước-7-verify-installation)
- [Cấu hình cho các hệ điều hành](#cấu-hình-cho-các-hệ-điều-hành)
- [Troubleshooting](#troubleshooting)
- [Câu hỏi thường gặp](#câu-hỏi-thường-gặp)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

---

## Tổng quan

Tài liệu này hướng dẫn bạn cài đặt và cấu hình môi trường phát triển Flowise từ đầu đến cuối.

### Thời gian ước tính: 30-60 phút

### Các bước chính

```
┌─────────────────────────────────────────────────────────────┐
│                    INSTALLATION STEPS                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1️⃣  Cài đặt công cụ cơ bản                                │
│      ├── Node.js 18+/20+                                    │
│      ├── Git                                                │
│      └── VS Code (recommended)                              │
│                                                             │
│  2️⃣  Clone repository                                       │
│      ├── Fork repository                                    │
│      └── Clone về máy                                       │
│                                                             │
│  3️⃣  Cài đặt pnpm và dependencies                           │
│      ├── Cài pnpm                                           │
│      └── Install all packages                               │
│                                                             │
│  4️⃣  Cấu hình môi trường                                    │
│      ├── Copy .env.example                                  │
│      └── Cấu hình biến môi trường                           │
│                                                             │
│  5️⃣  Build project                                          │
│      ├── Build all packages                                 │
│      └── Xử lý memory issues                                │
│                                                             │
│  6️⃣  Thiết lập database                                     │
│      ├── SQLite (mặc định)                                  │
│      └── MySQL/PostgreSQL (production)                      │
│                                                             │
│  7️⃣  Verify installation                                    │
│      ├── Chạy backend                                       │
│      ├── Chạy frontend                                      │
│      └── Kiểm tra health check                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Yêu cầu hệ thống

### Minimum Requirements

| Thành phần  | Yêu cầu tối thiểu           | Khuyến nghị          |
| ----------- | --------------------------- | -------------------- |
| **OS**      | macOS / Linux / Windows 10+ | macOS / Ubuntu 22.04 |
| **Node.js** | >=18.15.0 <19.0.0 hoặc ^20  | 20.x LTS             |
| **pnpm**    | >=9                         | 9.x                  |
| **Git**     | 2.x                         | Latest               |
| **RAM**     | 4 GB                        | 8+ GB                |
| **Disk**    | 2 GB free                   | 10+ GB free          |
| **CPU**     | Dual-core                   | Quad-core            |

### Yêu cầu chi tiết theo hệ điều hành

#### macOS

```bash
# Kiểm tra phiên bản
node --version   # Cần >= 18.15.0 hoặc ^20
git --version    # Cần >= 2.x
```

#### Linux (Ubuntu/Debian)

```bash
# Kiểm tra phiên bản
node --version
npm --version
git --version
```

#### Windows

```bash
# Cần Windows 10 hoặc 11
# Khuyến nghị sử dụng WSL2
node --version
git --version
```

### Phần mềm khuyến nghị

| Phần mềm       | Mục đích                | Link tải                       |
| -------------- | ----------------------- | ------------------------------ |
| VS Code        | Code editor             | https://code.visualstudio.com/ |
| Docker Desktop | Container (optional)    | https://www.docker.com/        |
| Postman        | API testing (optional)  | https://www.postman.com/       |
| DBeaver        | Database GUI (optional) | https://dbeaver.io/            |

---

## Bước 1: Cài đặt công cụ cơ bản

### 1.1 Cài đặt Node.js

#### macOS (sử dụng nvm)

```bash
# Cài đặt nvm (Node Version Manager)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Load nvm
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# Cài đặt Node.js 20 (khuyến nghị)
nvm install 20
nvm use 20

# Xác nhận cài đặt
node --version
# Output: v20.x.x
```

#### macOS (sử dụng Homebrew)

```bash
# Cài đặt Homebrew (nếu chưa có)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Cài đặt Node.js
brew install node@20

# Thêm vào PATH
echo 'export PATH="/usr/local/opt/node@20/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Xác nhận
node --version
```

#### Linux (Ubuntu/Debian)

```bash
# Cài đặt Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Xác nhận
node --version
npm --version
```

#### Windows

**Cách 1: Sử dụng installer**

1. Tải Node.js từ https://nodejs.org/
2. Chọn phiên bản 20.x LTS
3. Chạy installer
4. Restart terminal

**Cách 2: Sử dụng nvm-windows**

```powershell
# Mở PowerShell as Administrator
# Cài đặt nvm-windows
winget install CoreyButler.NVM.Windows

# Khởi động lại terminal
nvm install 20
nvm use 20

# Xác nhận
node --version
```

### 1.2 Cài đặt Git

#### macOS

```bash
# Cách 1: Homebrew
brew install git

# Cách 2: Đã có sẵn (thường có sẵn)
git --version
```

#### Linux (Ubuntu/Debian)

```bash
sudo apt-get update
sudo apt-get install -y git

# Xác nhận
git --version
```

#### Windows

```bash
# Tải từ https://git-scm.com/download/win
# Hoặc sử dụng Winget
winget install Git.Git
```

### 1.3 Cài đặt VS Code (Recommended)

```bash
# macOS
brew install --cask visual-studio-code

# Linux (Ubuntu)
sudo apt install ./code_*.deb

# Windows
winget install Microsoft.VisualStudioCode
```

#### VS Code Extensions khuyến nghị

Mở VS Code, đi đến Extensions (Ctrl+Shift+X) và cài đặt:

```
1. ESLint (dbaeumer.vscode-eslint)
2. Prettier (esbenp.prettier-vscode)
3. TypeScript Vue Plugin (Vue.volar)
4. Tailwind CSS IntelliSense (bradlc.vscode-tailwindcss)
5. GitLens (eamodio.gitlens)
6. Path Intellisense (christian-kohler.path-intellisense)
```

### 1.4 Cài đặt Docker (Optional - cho database)

```bash
# macOS
brew install --cask docker

# Linux (Ubuntu)
sudo apt-get install docker.io
sudo systemctl start docker
sudo systemctl enable docker

# Windows
winget install Docker.DockerDesktop
```

---

## Bước 2: Clone repository

### 2.1 Fork repository (Bắt buộc nếu bạn muốn contribute)

1. Mở trình duyệt và truy cập: https://github.com/FlowiseAI/Flowise
2. Click nút **Fork** ở góc trên bên phải
3. Chọn account của bạn để fork
4. Đợi quá trình fork hoàn tất

### 2.2 Clone về máy

```bash
# Di chuyển đến thư mục làm việc (ví dụ: ~/projects)
cd ~/projects

# Clone repository (sử dụng URL của fork bạn)
git clone https://github.com/YOUR_USERNAME/Flowise.git

# Di chuyển vào thư mục dự án
cd Flowise

# Kiểm tra cấu trúc
ls -la
```

### 2.3 Thiết lập upstream remote

```bash
# Thêm upstream repository (chính thức)
git remote add upstream https://github.com/FlowiseAI/Flowise.git

# Xác nhận remotes
git remote -v

# Output:
# origin    https://github.com/YOUR_USERNAME/Flowise.git (fetch)
# origin    https://github.com/YOUR_USERNAME/Flowise.git (push)
# upstream  https://github.com/FlowiseAI/Flowise.git (fetch)
# upstream  https://github.com/FlowiseAI/Flowise.git (push)
```

### 2.4 Sync với upstream (nếu cần)

```bash
# Lấy latest từ upstream
git fetch upstream

# Merge upstream/main vào branch hiện tại
git checkout main
git merge upstream/main

# Push lên fork của bạn
git push origin main
```

---

## Bước 3: Cài đặt pnpm và dependencies

### 3.1 Cài đặt pnpm

```bash
# Cài đặt pnpm global
npm install -g pnpm

# Xác nhận cài đặt
pnpm --version
# Output: 9.x.x
```

**Nếu gặp lỗi permission:**

```bash
# macOS/Linux - Sử dụng npx thay vì cài global
npx pnpm --version

# Hoặc cấp quyền
sudo chown -R $USER ~/.npm
npm install -g pnpm
```

### 3.2 Cài đặt dependencies cho tất cả packages

```bash
# Di chuyển vào thư mục gốc của dự án
cd ~/projects/Flowise

# Cài đặt tất cả dependencies
pnpm install
```

### ⏱️ Thời gian chờ: 5-15 phút (tùy tốc độ mạng)

**Trong quá trình cài đặt, bạn sẽ thấy:**

```
├── Extracting packages...
├── Resolution: done
├── Verifying packages...
├── Linking dependencies...
└── Building packages...
```

### 3.3 Giải thích cấu trúc packages

```bash
# Sau khi cài đặt xong, kiểm tra cấu trúc
ls packages/

# Output:
# api-documentation/
# components/
# server/
# ui/

# Kiểm tra node_modules trong từng package
ls packages/server/node_modules | head -20
ls packages/ui/node_modules | head -20
ls packages/components/node_modules | head -20
```

---

## Bước 4: Cấu hình môi trường

### 4.1 Tạo file .env cho Server

```bash
# Di chuyển vào thư mục server
cd packages/server

# Copy file .env.example thành .env
cp .env.example .env
```

### 4.2 Cấu hình các biến môi trường quan trọng

Mở file `.env` bằng editor:

```bash
code .env
# Hoặc
nano .env
```

**Cấu hình tối thiểu cho development:**

```env
# ===========================================
# SERVER CONFIGURATION
# ===========================================

# Port cho server (mặc định: 3000)
PORT=3000

# Debug mode - bật để xem detailed logs
DEBUG=

# Log level: error, info, verbose, debug
LOG_LEVEL=info

# ===========================================
# DATABASE CONFIGURATION
# ===========================================

# Database type: sqlite, mysql, postgres
DATABASE_TYPE=sqlite

# Nếu dùng SQLite (mặc định)
DATABASE_PATH=~/.flowise

# Nếu dùng MySQL (uncomment và cấu hình)
# DATABASE_HOST=localhost
# DATABASE_PORT=3306
# DATABASE_USER=root
# DATABASE_PASSWORD=your_password
# DATABASE_NAME=flowise

# Nếu dùng PostgreSQL (uncomment và cấu hình)
# DATABASE_HOST=localhost
# DATABASE_PORT=5432
# DATABASE_USER=postgres
# DATABASE_PASSWORD=your_password
# DATABASE_NAME=flowise

# ===========================================
# SECURITY CONFIGURATION
# ===========================================

# API Key encryption path
SECRETKEY_PATH=~/.flowise

# Encryption key override (optional)
# FLOWISE_SECRETKEY_OVERWRITE=your_secret_key

# ===========================================
# STORAGE CONFIGURATION
# ===========================================

# Storage type: local, s3, gcs
STORAGE_TYPE=local

# Local storage path
BLOB_STORAGE_PATH=~/.flowise/storage

# ===========================================
# CORS CONFIGURATION
# ===========================================

# Allow frontend origins (cho phép localhost:8080)
CORS_ORIGINS=http://localhost:8080

# ===========================================
# FEATURE FLAGS
# ===========================================

# Show community nodes
# SHOW_COMMUNITY_NODES=true

# Disable specific nodes (comma-separated)
# DISABLED_NODES=CustomTool,PythonFunction
```

### 4.3 Tạo thư mục cho database và storage

```bash
# Tạo thư mục cho SQLite database
mkdir -p ~/.flowise

# Tạo thư mục cho file storage
mkdir -p ~/.flowise/storage

# Kiểm tra
ls -la ~/.flowise/
```

### 4.4 Cấu hình .env cho UI (Optional)

```bash
# Di chuyển vào thư mục ui
cd ../ui

# Tạo .env file
touch .env

# Cấu hình
cat > .env << 'EOF'
# Frontend dev server port
VITE_PORT=8080

# Backend API URL
VITE_API_BASE_URL=http://localhost:3000

# Disable telemetry
# VITE_DISABLE_TELEMETRY=true
EOF
```

---

## Bước 5: Build project

### 5.1 Build tất cả packages

```bash
# Di chuyển về thư mục gốc
cd ~/projects/Flowise

# Build tất cả packages
pnpm build
```

### ⏱️ Thời gian chờ: 10-20 phút

**Trong quá trình build, bạn sẽ thấy:**

```
• packages/server
  - TypeScript compilation
  - Output: dist/

• packages/ui
  - Vite build
  - Output: build/

• packages/components
  - TypeScript compilation
  - Output: dist/
```

### 5.2 Xử lý lỗi "JavaScript heap out of memory"

**Lỗi:**

```
FATAL ERROR: Reaged heap limit Allocation failed - JavaScript heap out of memory
```

**Giải pháp - Tăng Node heap size:**

```bash
# macOS / Linux / Git Bash
export NODE_OPTIONS="--max-old-space-size=4096"
pnpm build

# Windows PowerShell
$env:NODE_OPTIONS="--max-old-space-size=4096"
pnpm build

# Windows CMD
set NODE_OPTIONS=--max-old-space-size=4096
pnpm build
```

**Giải pháp thay thế - Build từng package:**

```bash
# Build từng package riêng lẻ
cd packages/components && pnpm build
cd ../server && pnpm build
cd ../ui && pnpm build
```

### 5.3 Verify build output

```bash
# Kiểm tra build output
ls -la packages/server/dist/ | head -10
ls -la packages/ui/build/ | head -10
ls -la packages/components/dist/ | head -10
```

---

## Bước 6: Thiết lập database

### 6.1 Sử dụng SQLite (Mặc định - Recommended cho development)

```bash
# Database sẽ tự động được tạo khi chạy server
# Vị trí: ~/.flowise/flowise.db

# Tạo thư mục nếu chưa có
mkdir -p ~/.flowise

# Kiểm tra quyền truy cập
ls -la ~/.flowise/
```

**Tự động tạo database:**

- Khi chạy server lần đầu, database sẽ tự động được tạo
- TypeORM sẽ chạy migrations tự động
- Không cần làm gì thêm

### 6.2 Sử dụng MySQL (Optional - cho production)

**Cài đặt MySQL:**

```bash
# macOS (Homebrew)
brew install mysql
brew services start mysql

# Linux (Ubuntu)
sudo apt-get install mysql-server
sudo systemctl start mysql
sudo systemctl enable mysql

# Windows
# Tải từ https://dev.mysql.com/downloads/mysql/
```

**Tạo database và user:**

```bash
# Đăng nhập MySQL
mysql -u root -p

# Tạo database
CREATE DATABASE flowise CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# Tạo user (thay thế 'your_password')
CREATE USER 'flowise'@'localhost' IDENTIFIED BY 'your_password';

# Cấp quyền
GRANT ALL PRIVILEGES ON flowise.* TO 'flowise'@'localhost';

# Áp dụng quyền
FLUSH PRIVILEGES;

# Thoát
EXIT;
```

**Cập nhật .env:**

```env
DATABASE_TYPE=mysql
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_USER=flowise
DATABASE_PASSWORD=your_password
DATABASE_NAME=flowise
```

### 6.3 Sử dụng PostgreSQL (Optional - cho production)

**Cài đặt PostgreSQL:**

```bash
# macOS (Homebrew)
brew install postgresql
brew services start postgresql

# Linux (Ubuntu)
sudo apt-get install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**Tạo database và user:**

```bash
# Chuyển sang user postgres
sudo -i -u postgres

# Đăng nhập psql
psql

# Tạo database
CREATE DATABASE flowise;

# Tạo user
CREATE USER flowise_user WITH ENCRYPTED PASSWORD 'your_password';

# Cấp quyền
GRANT ALL PRIVILEGES ON DATABASE flowise TO flowise_user;

# Thoát
\q
```

**Cập nhật .env:**

```env
DATABASE_TYPE=postgres
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=flowise_user
DATABASE_PASSWORD=your_password
DATABASE_NAME=flowise
```

### 6.4 Chạy migrations thủ công (nếu cần)

```bash
cd packages/server

# Run migrations
pnpm typeorm migration:run -d ./src/utils/typeormDataSource.ts

# Revert last migration (nếu cần)
pnpm typeorm migration:revert -d ./src/utils/typeormDataSource.ts

# Generate new migration
pnpm typeorm migration:generate -d ./src/utils/typeormDataSource.ts -n YourMigrationName
```

---

## Bước 7: Verify installation

### 7.1 Chạy Backend

```bash
# Terminal 1 - Chạy backend
cd ~/projects/Flowise
pnpm start
```

**Khi thành công, bạn sẽ thấy:**

```
[server]: Data Source has been initialized!
[server]: Connected to the database
[server]: Server started on port 3000
```

**Kiểm tra Backend:**

```bash
# Health check
curl http://localhost:3000/api/v1/ping

# Expected output:
# {"status":"ok"}
```

### 7.2 Chạy Frontend

```bash
# Terminal 2 - Chạy frontend
cd ~/projects/Flowise
pnpm dev
```

**Khi thành công, bạn sẽ thấy:**

```
VITE v5.x.x ready in 200 ms

  ➜  Local:   http://localhost:8080/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

**Kiểm tra Frontend:**

1. Mở trình duyệt
2. Truy cập: http://localhost:8080
3. Bạn sẽ thấy trang đăng nhập hoặc dashboard của Flowise

### 7.3 Test tích hợp Backend + Frontend

```bash
# Tạo chatflow mới
# 1. Đăng nhập vào http://localhost:8080
# 2. Click "Create New Chatflow"
# 3. Kéo thả một node (ví dụ: Chat Endpoint)
# 4. Click "Save"
# 5. Click "Deploy"

# Backend logs sẽ hiển thị:
# [server]: Chatflow loaded: [chatflow_id]
# [server]: Prediction completed in 123ms
```

---

## Cấu hình cho các hệ điều hành

### macOS

```bash
# Các lệnh đã được test trên macOS Sonoma 14.x

# Homebrew thường cài đặt dependencies ở:
# - Node.js: /usr/local/bin/node hoặc /opt/homebrew/bin/node
# - npm packages: ~/.npm/_npx/
# - Global packages: ~/Library/Python/

# Zsh config
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.zshrc
echo 'export NVM_DIR="$HOME/.nvm"' >> ~/.zshrc
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" >> ~/.zshrc
source ~/.zshrc
```

### Linux (Ubuntu 22.04)

```bash
# Các lệnh đã được test trên Ubuntu 22.04 LTS

# Node.js thường cài đặt ở:
# - /usr/bin/node
# - /usr/lib/node_modules/

# NPM global packages ở:
# ~/.npm-global/

# Thêm vào PATH
echo 'export NPM_CONFIG_PREFIX=~/.npm-global' >> ~/.bashrc
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Windows (WSL2 Recommended)

```bash
# Cài đặt WSL2 (nếu chưa có)
wsl --install

# Khởi động WSL
wsl

# Trong WSL, làm theo hướng dẫn Linux ở trên

# Hoặc sử dụng PowerShell (không khuyến nghị)
# Cài đặt Node.js từ https://nodejs.org/
# Sử dụng Git Bash hoặc PowerShell
```

---

## Troubleshooting

### Lỗi 1: `pnpm: command not found`

**Nguyên nhân:** pnpm chưa được cài đặt hoặc chưa có trong PATH

**Giải pháp:**

```bash
# Cài đặt lại pnpm
npm install -g pnpm

# Kiểm tra
which pnpm
pnpm --version

# Nếu vẫn không được, thử npx
npx pnpm --version
```

### Lỗi 2: `node: command not found`

**Nguyên nhân:** Node.js chưa được cài đặt hoặc chưa có trong PATH

**Giải pháp:**

```bash
# Kiểm tra Node.js
which node
node --version

# Nếu chưa cài đặt, cài đặt theo hướng dẫn ở Bước 1

# Reload shell
exec $SHELL
```

### Lỗi 3: `EACCES: permission denied`

**Nguyên nhân:** Không có quyền ghi vào thư mục

**Giải pháp:**

```bash
# Sửa quyền thư mục
sudo chown -R $USER ~/.npm
sudo chown -R $USER ~/.cache

# Hoặc sử dụng npx thay vì cài global
npx pnpm install
```

### Lỗi 4: `Cannot find module 'some-module'`

**Nguyên nhân:** Dependencies chưa được cài đặt đúng

**Giải pháp:**

```bash
# Xóa node_modules và cài lại
rm -rf node_modules
rm -rf packages/*/node_modules
pnpm install
```

### Lỗi 5: `ENOSPC: System limit for file watchers reached`

**Nguyên nhân:** Quá nhiều file watchers

**Giải pháp:**

```bash
# Tăng limit file watchers
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### Lỗi 6: `Database is locked`

**Nguyên nhân:** Database đang được sử dụng bởi process khác

**Giải pháp:**

```bash
# Kill các process đang sử dụng database
lsof ~/.flowise/flowise.db

# Hoặc xóa database và tạo mới
rm ~/.flowise/flowise.db
pnpm start
```

---

## Câu hỏi thường gặp

### Q1: Tôi có thể sử dụng npm thay vì pnpm không?

**Trả lời:** Không khuyến nghích. Flowise được thiết kế để sử dụng với pnpm workspace. Nếu bạn sử dụng npm, có thể gặp vấn đề với dependency resolution.

### Q2: Tôi nên sử dụng Node.js version nào?

**Trả lời:** Khuyến nghị sử dụng Node.js 20.x LTS. Không sử dụng Node.js 19.x hoặc các version lẻ.

### Q3: Database của tôi ở đâu?

**Trả lời:**

- SQLite (development): `~/.flowise/flowise.db`
- MySQL/PostgreSQL: Server bạn đã cấu hình

### Q4: Tôi có cần cài đặt Redis không?

**Trả lời:** Không bắt buộc. Redis chỉ được sử dụng cho caching và session storage, tùy chọn trong production.

### Q5: Làm sao để xóa toàn bộ dữ liệu và bắt đầu lại?

**Trả lời:**

```bash
# Dừng tất cả servers (Ctrl+C)

# Xóa database
rm -rf ~/.flowise

# Xóa node_modules
rm -rf node_modules
rm -rf packages/*/node_modules

# Cài đặt lại
pnpm install
pnpm build

# Chạy lại
pnpm start
```

### Q6: Tôi có thể chạy backend và frontend trên cùng một terminal không?

**Trả lời:** Có, sử dụng `concurrently`:

```bash
cd ~/projects/Flowise

# Chạy cả hai cùng lúc
npx concurrently "pnpm --filter server dev" "pnpm --filter ui dev"
```

---

## Tài liệu liên quan

### Tài liệu trong ai-docs2s

| File                                           | Mô tả                  |
| ---------------------------------------------- | ---------------------- |
| [01-OVERVIEW.md](./01-OVERVIEW.md)             | Tổng quan dự án        |
| [03-BACKEND-SETUP.md](./03-BACKEND-SETUP.md)   | Chi tiết chạy Backend  |
| [04-FRONTEND-SETUP.md](./04-FRONTEND-SETUP.md) | Chi tiết chạy Frontend |

### Tài liệu bên ngoài

- [Node.js Documentation](https://nodejs.org/docs/)
- [pnpm Documentation](https://pnpm.io/)
- [Flowise GitHub](https://github.com/FlowiseAI/Flowise)
- [TypeORM Documentation](https://typeorm.io/)

---

## ✅ Checklist sau khi cài đặt

Sau khi hoàn thành cài đặt, hãy đảm bảo:

- [ ] Node.js đã cài đặt và hoạt động (`node --version`)
- [ ] pnpm đã cài đặt và hoạt động (`pnpm --version`)
- [ ] Repository đã được clone và fork
- [ ] Dependencies đã được cài đặt (`pnpm install`)
- [ ] Project đã được build (`pnpm build`)
- [ ] Backend chạy thành công (`curl http://localhost:3000/api/v1/ping`)
- [ ] Frontend truy cập được (`http://localhost:8080`)

---

## 🔜 Bước tiếp theo

Tiếp tục với tài liệu tiếp theo:

**[03-BACKEND-SETUP.md](./03-BACKEND-SETUP.md)** → Hướng dẫn chi tiết chạy Backend

hoặc

**[04-FRONTEND-SETUP.md](./04-FRONTEND-SETUP.md)** → Hướng dẫn chi tiết chạy Frontend

---

**Cập nhật lần cuối:** 2025-01-22
**Phiên bản:** 2.0
