# 04-RUN-FRONTEND - CHẠY FRONTEND NHANH

## 🎯 MỤC TIÊU

Sau khi hoàn thành phần này, bạn sẽ có thể chạy Frontend của Flowise thành công.

**Thời gian ước tính: 10 phút**

---

## 🚀 QUICK START

### Chạy Frontend Development Mode (Recommended)

```bash
# 1. Đảm bảo backend đang chạy
pnpm start

# 2. Chạy frontend (terminal khác)
pnpm dev

# 3. Mở browser
# http://localhost:8080

# 4. Login và tạo chatflow đầu tiên!
```

---

## 📋 CÁCH CHẠY FRONTEND

### Mode 1: Development Mode

```bash
pnpm dev
```

**Khi nào dùng:**

- ✅ Development
- ✅ UI/UX changes
- ✅ Testing new features
- ✅ Debugging frontend issues

**Ưu điểm:**

- Hot Module Replacement (HMR)
- Fast refresh
- Source maps
- Detailed error messages

### Mode 2: Production Mode

```bash
# Build first
pnpm build

# Then preview
pnpm preview
```

**Khi nào dùng:**

- ✅ Testing production build
- ✅ Deployment testing
- ✅ Performance testing

---

## 🔍 VERIFY FRONTEND ĐANG CHẠY

### Check 1: Terminal Output

Khi frontend start thành công:

```
VITE v5.x.x ready in 200 ms

➜ Local:   http://localhost:8080/
➜ Network: use --host to expose
➜ press h + enter to show help
```

### Check 2: Browser Access

1. Mở browser
2. Truy cập http://localhost:8080
3. Bạn sẽ thấy Flowise login page

### Check 3: Network Tab

1. Mở DevTools (F12)
2. Tab Network
3. Refresh page
4. Check requests đến backend:
    - `/api/v1/ping` - Health check
    - `/api/v1/version` - Version info

---

## 🎨 GIAO DIỆN FRONTEND

### Login Page

```
┌─────────────────────────────────────────────────────────────┐
│                        LOGIN PAGE                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────┐                           │
│  │          FLOWISE            │                           │
│  │     Drag & Drop LLM Apps    │                           │
│  └─────────────────────────────┘                           │
│                                                             │
│  ┌─────────────────────────────────┐                       │
│  │ Email:                         │                       │
│  │ [input field]                  │                       │
│  └─────────────────────────────────┘                       │
│                                                             │
│  ┌─────────────────────────────────┐                       │
│  │ Password:                      │                       │
│  │ [input field]                  │                       │
│  └─────────────────────────────────┘                       │
│                                                             │
│  ┌─────────────────────────────────┐                       │
│  │ [ ] Remember me                 │                       │
│  └─────────────────────────────────┘                       │
│                                                             │
│  ┌─────────────────────────────────┐                       │
│  │        SIGN IN                  │                       │
│  └─────────────────────────────────┘                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Dashboard

Sau khi login, bạn sẽ thấy:

```
┌─────────────────────────────────────────────────────────────┐
│                       DASHBOARD                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    SIDEBAR                           │   │
│  │                                                     │   │
│  │  🏠 Dashboard                                       │   │
│  │  🤖 Chatflows                                        │   │
│  │  ⚙️ Settings                                         │   │
│  │  📊 Marketplace                                      │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  MAIN CONTENT                       │   │
│  │                                                     │   │
│  │  Welcome to Flowise!                               │   │
│  │                                                     │   │
│  │  📊 Recent Chatflows: 3                             │   │
│  │  🎯 Total Executions: 127                           │   │
│  │  ⚡ API Calls: 1,234                                │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 TẠO CHATFLOW ĐẦU TIÊN

### Bước 1: Truy cập Chatflows

1. Click **"Chatflows"** trong sidebar
2. Click **"Create New Chatflow"**

### Bước 2: Canvas Builder

```
┌─────────────────────────────────────────────────────────────┐
│                     CANVAS BUILDER                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   SIDEBAR PANEL                      │   │
│  │                                                     │   │
│  │  📂 LLMs                                           │   │
│  │    ├── OpenAI                                       │   │
│  │    ├── Anthropic                                    │   │
│  │    ├── Ollama                                       │   │
│  │                                                     │   │
│  │  🔧 Tools                                           │   │
│  │    ├── Google Search                                │   │
│  │    ├── Calculator                                   │   │
│  │    ├── HTTP Request                                 │   │
│  │                                                     │   │
│  │  🎯 Endpoints                                       │   │
│  │    ├── Chat Endpoint                                │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    CANVAS                           │   │
│  │                                                     │   │
│  │  [Empty canvas - drag nodes here]                  │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  TOOLBAR                            │   │
│  │                                                     │   │
│  │  💾 Save    ▶️ Deploy    🗑️ Clear    🔍 Zoom       │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Bước 3: Build Chatflow

1. **Drag "OpenAI" node** từ sidebar vào canvas
2. **Drag "Chat Endpoint" node** từ sidebar vào canvas
3. **Connect 2 nodes** bằng cách kéo từ output của OpenAI đến input của Chat Endpoint
4. **Click "Save"** và đặt tên cho chatflow
5. **Click "Deploy"** để activate

### Bước 4: Test Chatflow

1. Click **"Chat"** button trên chatflow
2. Gửi message: "Hello, what can you do?"
3. AI sẽ trả lời!

---

## 🔧 TROUBLESHOOTING FRONTEND

### Issue 1: "Cannot connect to backend"

**Symptoms:**

- Frontend loads but shows connection errors
- API calls fail

**Solution:**

```bash
# 1. Check backend is running
curl http://localhost:3000/api/v1/ping

# 2. Check VITE_API_BASE_URL in .env
cat packages/ui/.env

# 3. Check CORS in backend .env
cat packages/server/.env | grep CORS
```

### Issue 2: "White screen"

**Symptoms:**

- Frontend shows blank page
- No errors in console

**Solution:**

```bash
# 1. Check console errors (F12 > Console)
# 2. Clear browser cache
# 3. Hard reload (Ctrl+Shift+R)
# 4. Reinstall dependencies
cd packages/ui
rm -rf node_modules
pnpm install
pnpm dev
```

### Issue 3: "Hot reload not working"

**Symptoms:**

- Code changes but UI doesn't update

**Solution:**

```bash
# Clear Vite cache
rm -rf packages/ui/node_modules/.vite

# Restart dev server
pnpm dev
```

### Issue 4: "Build failed"

**Symptoms:**

- pnpm build fails

**Solution:**

```bash
# Increase memory
NODE_OPTIONS="--max-old-space-size=4096" pnpm build

# Or check TypeScript errors
cd packages/ui
npx tsc --noEmit
```

### Issue 5: "Port 8080 in use"

**Symptoms:**

- "Port 8080 is already in use"

**Solution:**

```bash
# Kill process using port 8080
lsof -i :8080
kill -9 <PID>

# Or use different port
VITE_PORT=8081 pnpm dev
```

---

## 🛠️ DEVELOPMENT TOOLS

### React DevTools

```bash
# Install Chrome extension
# Search: "React Developer Tools"

# Usage:
# 1. Open DevTools (F12)
# 2. Tab "Components" - Inspect React component tree
# 3. Tab "Profiler" - Performance profiling
```

### Redux DevTools

```bash
# Install Chrome extension
# Search: "Redux DevTools"

# Usage:
# 1. Open DevTools (F12)
# 2. Tab "Redux" - Inspect state and actions
# 3. Time-travel debugging
```

### Browser Network Tab

```bash
# F12 > Network tab

# Useful for:
# - API request/response inspection
# - CORS issues
# - Loading performance
# - Failed requests
```

---

## 🎨 UI COMPONENTS

### Material-UI Components

Flowise sử dụng Material-UI (MUI) cho consistent UI:

```javascript
// Button
import { Button } from '@mui/material'
;<Button variant='contained' color='primary'>
    Click me
</Button>

// Text Field
import { TextField } from '@mui/material'
;<TextField label='Name' variant='outlined' />

// Dialog
import { Dialog, DialogTitle, DialogContent } from '@mui/material'
```

### React Flow Canvas

Canvas sử dụng React Flow library:

```javascript
import ReactFlow, { Controls, MiniMap } from 'reactflow'

function FlowCanvas() {
    return (
        <ReactFlow nodes={nodes} edges={edges} onNodesChange={onNodesChange} onEdgesChange={onEdgesChange} fitView>
            <Controls />
            <MiniMap />
        </ReactFlow>
    )
}
```

### Redux State Management

```javascript
// Action
const setNodes = (nodes) => ({
    type: 'canvas/setNodes',
    payload: nodes
})

// Reducer
const canvasReducer = (state = initialState, action) => {
    switch (action.type) {
        case 'canvas/setNodes':
            return { ...state, nodes: action.payload }
        default:
            return state
    }
}

// Component usage
import { useSelector, useDispatch } from 'react-redux'
const nodes = useSelector((state) => state.canvas.nodes)
const dispatch = useDispatch()
dispatch(setNodes(newNodes))
```

---

## 📊 PERFORMANCE MONITORING

### Lighthouse

```bash
# Run Lighthouse audit
# 1. F12 > Lighthouse tab
# 2. Generate report
# 3. Check performance, accessibility, SEO
```

### React Profiler

```javascript
# 1. Open React DevTools
# 2. Tab "Profiler"
# 3. Start recording
# 4. Interact with UI
# 5. Stop and analyze
```

### Bundle Analyzer

```bash
# Analyze bundle size
pnpm build --analyze

# Opens browser with bundle visualization
```

---

## 🔧 CONFIGURATION

### Vite Configuration

File: `packages/ui/vite.config.js`

```javascript
export default defineConfig({
    server: {
        port: 8080,
        proxy: {
            '/api': {
                target: 'http://localhost:3000',
                changeOrigin: true
            }
        }
    },
    build: {
        outDir: 'build',
        sourcemap: true
    }
})
```

### Environment Variables

File: `packages/ui/.env`

```env
# Frontend port
VITE_PORT=8080

# Backend API URL
VITE_API_BASE_URL=http://localhost:3000

# Feature flags
# VITE_DISABLE_TELEMETRY=true
```

---

## 🚀 ADVANCED USAGE

### Multiple Frontend Instances

```bash
# Instance 1: Port 8080
pnpm dev

# Instance 2: Port 8081
VITE_PORT=8081 pnpm dev
```

### Production Build Optimization

```bash
# Analyze bundle
pnpm build --analyze

# Custom build
pnpm build --mode production

# Preview production
pnpm preview --port 4173
```

### PWA Features

Flowise có Progressive Web App features:

```javascript
// Service worker for offline support
// Install prompt
// Cache management
```

---

## 📋 CHECKLIST FRONTEND

- [ ] Frontend builds successfully (`pnpm build`)
- [ ] Frontend starts on port 8080 (`pnpm dev`)
- [ ] Browser loads Flowise UI
- [ ] Backend API connection works
- [ ] Canvas renders correctly
- [ ] Can create and deploy chatflow
- [ ] Can chat with AI

---

## 🎯 NEXT STEPS

1. **Create your first chatflow** (do it now!)
2. **Understand architecture** (05-ARCHITECTURE.md)
3. **Create first PR** (06-FIRST-PULL-REQUEST.md)

---

## 📞 SUPPORT

Nếu gặp vấn đề:

1. **Check browser console** (F12 > Console)
2. **Check network tab** (F12 > Network)
3. **Clear cache and reload**
4. **Ask team** on Slack/Discord

---

**🎉 Frontend is running! Create your first chatflow now!**

---

_Tài liệu này được cập nhật liên tục. Last updated: 2025-01-22_
