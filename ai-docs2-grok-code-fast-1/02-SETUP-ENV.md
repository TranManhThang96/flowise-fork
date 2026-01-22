# 02-SETUP-ENV - CÀI ĐẶT MÔI TRƯỜNG CHI TIẾT

## 🎯 MỤC TIÊU

Sau khi hoàn thành phần này, bạn sẽ có môi trường development hoàn chỉnh để chạy Flowise.

**Thời gian ước tính: 15-30 phút**

---

## 📋 CHECKLIST CÀI ĐẶT

- [ ] Node.js 18.15+ hoặc 20+
- [ ] pnpm 9+
- [ ] Git
- [ ] VS Code (recommended)
- [ ] Fork & Clone Flowise repository
- [ ] Install dependencies
- [ ] Build project
- [ ] Configure environment
- [ ] Test setup

---

## 🛠️ BƯỚC 1: CÀI ĐẶT NODE.JS

### Option A: Sử dụng nvm (Recommended)

```bash
# 1. Install nvm (Node Version Manager)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# 2. Load nvm (add to your shell profile)
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# 3. Install Node.js 20
nvm install 20
nvm use 20

# 4. Verify installation
node --version  # Should show v20.x.x
npm --version   # Should show 10.x.x
```

### Option B: Direct Download

1. Go to https://nodejs.org/
2. Download Node.js 20.x LTS
3. Run installer
4. Restart terminal
5. Verify: `node --version`

### Option C: Package Managers

**macOS (Homebrew):**

```bash
brew install node@20
echo 'export PATH="/usr/local/opt/node@20/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**Ubuntu/Debian:**

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

---

## 📦 BƯỚC 2: CÀI ĐẶT PNPM

```bash
# 1. Install pnpm globally
npm install -g pnpm

# 2. Verify installation
pnpm --version  # Should show 9.x.x

# 3. If permission error, try:
sudo npm install -g pnpm
```

### Troubleshooting pnpm

```bash
# Check if pnpm is in PATH
which pnpm

# If not found, add to PATH
echo 'export PATH="$HOME/.local/share/pnpm:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Alternative: Use npx
npx pnpm --version
```

---

## 🐙 BƯỚC 3: CÀI ĐẶT GIT

### Check if Git is installed

```bash
git --version  # Should show 2.x.x
```

### Install Git (if needed)

**macOS:**

```bash
# Already installed, or:
brew install git
```

**Ubuntu/Debian:**

```bash
sudo apt-get update
sudo apt-get install git
```

**Windows:**
Download from https://git-scm.com/downloads

### Configure Git

```bash
# Set up your identity
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify
git config --list
```

---

## 💻 BƯỚC 4: CÀI ĐẶT VS CODE (RECOMMENDED)

### Install VS Code

**macOS:**

```bash
brew install --cask visual-studio-code
```

**Ubuntu/Debian:**

```bash
sudo apt install ./code_*.deb  # Download from code.visualstudio.com
```

**Windows:**
Download installer from code.visualstudio.com

### Essential Extensions

1. **ESLint** - Code linting
2. **Prettier** - Code formatting
3. **TypeScript Vue Plugin (Volar)** - TypeScript support
4. **Tailwind CSS IntelliSense** - CSS IntelliSense
5. **GitLens** - Git integration

### VS Code Settings

Create `.vscode/settings.json`:

```json
{
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "typescript.preferences.importModuleSpecifier": "relative",
    "emmet.includeLanguages": {
        "typescript": "html",
        "typescriptreact": "html"
    }
}
```

---

## 📥 BƯỚC 5: FORK & CLONE REPOSITORY

### Step 1: Fork on GitHub

1. Go to https://github.com/FlowiseAI/Flowise
2. Click **"Fork"** button (top-right)
3. Select your account
4. Wait for fork to complete

### Step 2: Clone your fork

```bash
# 1. Navigate to your projects directory
cd ~/projects  # or wherever you keep code

# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/Flowise.git

# 3. Enter the project directory
cd Flowise

# 4. Add upstream remote
git remote add upstream https://github.com/FlowiseAI/Flowise.git

# 5. Verify remotes
git remote -v

# Output should show:
# origin    https://github.com/YOUR_USERNAME/Flowise.git (fetch)
# origin    https://github.com/YOUR_USERNAME/Flowise.git (push)
# upstream  https://github.com/FlowiseAI/Flowise.git (fetch)
# upstream  https://github.com/FlowiseAI/Flowise.git (push)
```

### Step 3: Sync with upstream

```bash
# Get latest changes from upstream
git fetch upstream

# Merge upstream main into your main
git checkout main
git merge upstream/main

# Push to your fork
git push origin main
```

---

## ⚙️ BƯỚC 6: INSTALL DEPENDENCIES

### Install all packages

```bash
# 1. Make sure you're in the Flowise directory
cd ~/projects/Flowise

# 2. Install dependencies (this will take 5-15 minutes)
pnpm install

# 3. If you get memory errors, increase Node memory:
NODE_OPTIONS="--max-old-space-size=4096" pnpm install
```

### What pnpm install does

```
├── packages/server/           # Backend dependencies
├── packages/ui/               # Frontend dependencies
├── packages/components/       # Custom nodes dependencies
├── packages/api-documentation/# API docs dependencies
└── root dependencies          # Monorepo tools
```

### Verify installation

```bash
# Check if node_modules exist
ls -la node_modules/ | head -5

# Check package versions
pnpm list | head -10

# Should see packages like:
# @types/express, express, typescript, etc.
```

---

## 🔨 BƯỚC 7: BUILD PROJECT

### Build all packages

```bash
# 1. Build the entire project
pnpm build

# 2. If memory error, use:
NODE_OPTIONS="--max-old-space-size=4096" pnpm build

# 3. Build takes 10-20 minutes on first run
```

### Build process explained

```
1. TypeScript compilation (server, components)
2. React build (ui)
3. Asset copying
4. Dependency bundling
```

### Build output locations

```
├── packages/server/dist/      # Compiled backend
├── packages/ui/build/         # Compiled frontend
├── packages/components/dist/  # Compiled components
└── packages/api-documentation/dist/ # API docs
```

### Build individual packages

```bash
# Build only server
pnpm --filter server build

# Build only UI
pnpm --filter ui build

# Build only components
pnpm --filter components build
```

---

## 🔧 BƯỚC 8: CONFIGURE ENVIRONMENT

### Backend Configuration

```bash
# 1. Go to server package
cd packages/server

# 2. Copy environment template
cp .env.example .env

# 3. Edit .env file
code .env  # or nano .env
```

### Essential .env settings

```env
# ===========================================
# SERVER CONFIGURATION
# ===========================================

PORT=3000
DEBUG=
LOG_LEVEL=info

# ===========================================
# DATABASE CONFIGURATION
# ===========================================

DATABASE_TYPE=sqlite
DATABASE_PATH=~/.flowise

# ===========================================
# SECURITY CONFIGURATION
# ===========================================

SECRETKEY_PATH=~/.flowise

# ===========================================
# STORAGE CONFIGURATION
# ===========================================

STORAGE_TYPE=local
BLOB_STORAGE_PATH=~/.flowise/storage

# ===========================================
# CORS CONFIGURATION
# ===========================================

CORS_ORIGINS=http://localhost:8080
```

### Create required directories

```bash
# Create Flowise data directories
mkdir -p ~/.flowise
mkdir -p ~/.flowise/storage

# Verify permissions
ls -la ~/.flowise/
```

### Frontend Configuration (Optional)

```bash
# Go to UI package
cd ../ui

# Create .env if needed
touch .env

# Add basic config
cat > .env << 'EOF'
VITE_PORT=8080
VITE_API_BASE_URL=http://localhost:3000
EOF
```

---

## 🧪 BƯỚC 9: TEST SETUP

### Test Backend

```bash
# 1. Start backend
cd ~/projects/Flowise
pnpm start

# Terminal should show:
# [server]: Data Source has been initialized!
# [server]: Connected to the database
# [server]: Server started on port 3000
```

### Test API Health

```bash
# In another terminal, test health endpoint
curl http://localhost:3000/api/v1/ping

# Should return: {"status":"ok"}
```

### Test Frontend

```bash
# 1. Stop backend (Ctrl+C)
# 2. Start development mode
pnpm dev

# Should show:
# VITE v5.x.x ready in XXX ms
# ➜ Local:   http://localhost:8080/
# ➜ Network: use --host to expose
```

### Test Complete Setup

```bash
# Terminal 1: Backend
pnpm start

# Terminal 2: Frontend
pnpm dev

# Terminal 3: Test API
curl http://localhost:3000/api/v1/nodes
# Should return array of nodes
```

### Open in Browser

1. Go to http://localhost:8080
2. You should see Flowise login page
3. If everything works: 🎉 Setup complete!

---

## 🔧 TROUBLESHOOTING

### Issue 1: "pnpm: command not found"

**Solution:**

```bash
# Reinstall pnpm
npm install -g pnpm

# Or use npx
npx pnpm --version
```

### Issue 2: "Node version not supported"

**Solution:**

```bash
# Check current version
node --version

# Install correct version with nvm
nvm install 20
nvm use 20
```

### Issue 3: "Build failed with memory error"

**Solution:**

```bash
# Increase Node memory
NODE_OPTIONS="--max-old-space-size=4096" pnpm build

# Or build packages individually
pnpm --filter server build
pnpm --filter ui build
pnpm --filter components build
```

### Issue 4: "Database connection failed"

**Solution:**

```bash
# Check .env configuration
cat packages/server/.env | grep DATABASE

# Make sure directories exist
mkdir -p ~/.flowise

# Try again
pnpm start
```

### Issue 5: "CORS error"

**Solution:**

```bash
# Check CORS config in .env
cat packages/server/.env | grep CORS

# Make sure it includes localhost:8080
CORS_ORIGINS=http://localhost:8080
```

### Issue 6: "Port already in use"

**Solution:**

```bash
# Find process using port
lsof -i :3000

# Kill the process
kill -9 <PID>

# Or use different port
PORT=3001 pnpm start
```

---

## 📊 VERIFICATION CHECKLIST

- [ ] Node.js version >= 18.15 or 20+
- [ ] pnpm version >= 9
- [ ] Git configured with name and email
- [ ] VS Code installed with extensions
- [ ] Repository forked and cloned
- [ ] Dependencies installed successfully
- [ ] Project builds without errors
- [ ] Environment configured
- [ ] Backend starts on port 3000
- [ ] Frontend starts on port 8080
- [ ] Health check returns OK
- [ ] Browser loads Flowise UI

---

## 🎯 NEXT STEPS

1. **Run your first chatflow** (03-RUN-BACKEND.md + 04-RUN-FRONTEND.md)
2. **Understand architecture** (05-ARCHITECTURE.md)
3. **Create your first PR** (06-FIRST-PULL-REQUEST.md)

---

## 📞 NEED HELP?

- **Check this document** first
- **Google the error message**
- **Ask in Slack/Discord**
- **Create GitHub issue** if needed

---

**🎉 Environment setup complete! Ready to grok code fast!**

---

_Tài liệu này được cập nhật liên tục. Last updated: 2025-01-22_
