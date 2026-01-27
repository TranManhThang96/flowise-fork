# 09 - Hướng dẫn tạo Node Component mới

## Tổng quan

Flowise sử dụng hệ thống node-based để xây dựng chatflows. Mỗi node là một component có thể kéo-thả và kết nối với nhau.

**Location**: `packages/components/nodes/`

## Cấu trúc Node Categories

```
packages/components/nodes/
├── agents/              # AI agents (ReAct, OpenAI Functions, etc.)
├── cache/               # Caching mechanisms
├── chains/              # LangChain chains
├── chatmodels/          # LLM chat models
│   ├── ChatOpenAI/
│   ├── ChatAnthropic/
│   ├── ChatGoogleGenerativeAI/
│   └── ...
├── documentloaders/     # Document loaders (PDF, DOCX, Web, etc.)
├── embeddings/          # Text embeddings
├── memory/              # Conversation memory
├── outputparsers/       # Output parsing
├── prompts/             # Prompt templates
├── retrievers/          # Information retrieval
├── textsplitters/       # Text splitting
├── tools/               # External tools
├── vectorstores/        # Vector databases
└── ...
```

## Cấu trúc một Node

Mỗi node là một thư mục chứa:

```
nodes/chatmodels/ChatOpenAI/
├── ChatOpenAI.ts        # Main node file
├── openai.svg           # Node icon (optional)
└── FlowiseChatOpenAI.ts # Custom implementation (optional)
```

## Tạo Node mới - Step by Step

### Bước 1: Tạo thư mục node

```bash
# Ví dụ: Tạo node cho một LLM mới
mkdir -p packages/components/nodes/chatmodels/ChatMyLLM
```

### Bước 2: Tạo file node chính

```typescript
// packages/components/nodes/chatmodels/ChatMyLLM/ChatMyLLM.ts

import { ICommonObject, INode, INodeData, INodeParams } from '../../../src/Interface'
import { getBaseClasses } from '../../../src/utils'
import { BaseChatModel } from '@langchain/core/language_models/chat_models'

class ChatMyLLM_ChatModels implements INode {
    // ============================================
    // NODE METADATA
    // ============================================

    label: string
    name: string
    version: number
    type: string
    icon: string
    category: string
    description: string
    baseClasses: string[]
    credential: INodeParams
    inputs: INodeParams[]

    constructor() {
        // Tên hiển thị trên UI
        this.label = 'ChatMyLLM'

        // Unique identifier (không có space, lowercase)
        this.name = 'chatMyLLM'

        // Version của node
        this.version = 1.0

        // Type để group nodes
        this.type = 'ChatMyLLM'

        // Icon file name
        this.icon = 'myllm.svg'

        // Category trong sidebar
        this.category = 'Chat Models'

        // Mô tả ngắn
        this.description = 'Chat completion using MyLLM API'

        // Base classes để xác định compatibility
        this.baseClasses = [this.type, ...getBaseClasses(BaseChatModel)]

        // Credential cần thiết
        this.credential = {
            label: 'Connect Credential',
            name: 'credential',
            type: 'credential',
            credentialNames: ['myLLMApi']  // Tên credential type
        }

        // Input parameters
        this.inputs = [
            {
                label: 'Model Name',
                name: 'modelName',
                type: 'options',
                options: [
                    { label: 'myllm-small', name: 'myllm-small' },
                    { label: 'myllm-large', name: 'myllm-large' }
                ],
                default: 'myllm-small'
            },
            {
                label: 'Temperature',
                name: 'temperature',
                type: 'number',
                default: 0.7,
                optional: true,
                description: 'Controls randomness (0-1)'
            },
            {
                label: 'Max Tokens',
                name: 'maxTokens',
                type: 'number',
                optional: true,
                additionalParams: true,  // Hiển thị trong "Additional Parameters"
                description: 'Maximum tokens to generate'
            },
            {
                label: 'Top P',
                name: 'topP',
                type: 'number',
                optional: true,
                additionalParams: true
            }
        ]
    }

    // ============================================
    // INIT METHOD - Khởi tạo node instance
    // ============================================

    async init(nodeData: INodeData, _: string, options: ICommonObject): Promise<any> {
        // Lấy values từ inputs
        const modelName = nodeData.inputs?.modelName as string
        const temperature = nodeData.inputs?.temperature as number
        const maxTokens = nodeData.inputs?.maxTokens as number
        const topP = nodeData.inputs?.topP as number

        // Lấy credential
        const credentialData = await getCredentialData(nodeData.credential ?? '', options)
        const apiKey = getCredentialParam('myLLMApiKey', credentialData, nodeData)

        // Tạo instance
        const model = new MyLLMChatModel({
            apiKey,
            modelName,
            temperature,
            maxTokens,
            topP
        })

        return model
    }
}

module.exports = { nodeClass: ChatMyLLM_ChatModels }
```

### Bước 3: Tạo Credential (nếu cần)

```typescript
// packages/components/credentials/MyLLMApi.credential.ts

import { INodeParams, INodeCredential } from '../src/Interface'

class MyLLMApi implements INodeCredential {
    label: string
    name: string
    version: number
    description: string
    inputs: INodeParams[]

    constructor() {
        this.label = 'MyLLM API'
        this.name = 'myLLMApi'
        this.version = 1.0
        this.description = 'API credentials for MyLLM'

        this.inputs = [
            {
                label: 'API Key',
                name: 'myLLMApiKey',
                type: 'password',
                description: 'Your MyLLM API key'
            },
            {
                label: 'API Endpoint',
                name: 'myLLMEndpoint',
                type: 'string',
                optional: true,
                default: 'https://api.myllm.com',
                description: 'Custom API endpoint (optional)'
            }
        ]
    }
}

module.exports = { credClass: MyLLMApi }
```

### Bước 4: Thêm icon (optional)

```bash
# Copy icon vào thư mục node
cp myllm.svg packages/components/nodes/chatmodels/ChatMyLLM/
```

**Yêu cầu icon**:
- Format: SVG (khuyến nghị) hoặc PNG
- Kích thước: 24x24 hoặc 32x32 pixels
- Nền trong suốt

### Bước 5: Build và test

```bash
# Build components package
cd packages/components
pnpm build

# Hoặc build toàn bộ
cd ../..
pnpm build

# Chạy dev để test
pnpm dev
```

## Input Types

### Các loại input có sẵn

| Type | Mô tả | Ví dụ |
|------|-------|-------|
| `string` | Text input | API endpoint |
| `number` | Numeric input | Temperature |
| `boolean` | Checkbox | Enable streaming |
| `password` | Hidden text | API key |
| `options` | Dropdown select | Model name |
| `multiOptions` | Multi-select | Features |
| `json` | JSON editor | Custom config |
| `code` | Code editor | Custom function |
| `file` | File upload | Document |

### Input từ node khác

```typescript
{
    label: 'Chat Model',
    name: 'model',
    type: 'BaseChatModel',  // Accepts any BaseChatModel node
    description: 'LLM to use for chat'
}
```

### Options input

```typescript
{
    label: 'Model',
    name: 'modelName',
    type: 'options',
    options: [
        { label: 'GPT-4', name: 'gpt-4' },
        { label: 'GPT-3.5', name: 'gpt-3.5-turbo' }
    ],
    default: 'gpt-3.5-turbo'
}
```

### Conditional input

```typescript
{
    label: 'Custom Endpoint',
    name: 'customEndpoint',
    type: 'string',
    optional: true,
    show: {
        'inputs.useCustomEndpoint': true  // Chỉ hiện khi useCustomEndpoint = true
    }
}
```

## Output Types (baseClasses)

Node outputs được xác định bởi `baseClasses`. Các node chỉ có thể kết nối nếu output type match với input type.

### Common base classes

| Base Class | Mô tả |
|------------|-------|
| `BaseChatModel` | Chat models (OpenAI, Anthropic, etc.) |
| `BaseLLM` | Language models |
| `BaseRetriever` | Retrievers |
| `VectorStore` | Vector stores |
| `Embeddings` | Embedding models |
| `BaseMemory` | Memory components |
| `Tool` | Tools |
| `Document` | Documents |
| `BaseChain` | Chains |

## Ví dụ: Tool Node

```typescript
// packages/components/nodes/tools/MyCustomTool/MyCustomTool.ts

import { INode, INodeData, INodeParams } from '../../../src/Interface'
import { DynamicStructuredTool } from '@langchain/core/tools'
import { z } from 'zod'

class MyCustomTool_Tools implements INode {
    label: string
    name: string
    version: number
    type: string
    icon: string
    category: string
    description: string
    baseClasses: string[]
    inputs: INodeParams[]

    constructor() {
        this.label = 'My Custom Tool'
        this.name = 'myCustomTool'
        this.version = 1.0
        this.type = 'MyCustomTool'
        this.icon = 'tool.svg'
        this.category = 'Tools'
        this.description = 'A custom tool that does something'
        this.baseClasses = [this.type, 'Tool', 'DynamicStructuredTool']

        this.inputs = [
            {
                label: 'Tool Name',
                name: 'toolName',
                type: 'string',
                default: 'my_tool'
            },
            {
                label: 'Tool Description',
                name: 'toolDescription',
                type: 'string',
                rows: 3,
                default: 'Use this tool to...'
            }
        ]
    }

    async init(nodeData: INodeData): Promise<any> {
        const toolName = nodeData.inputs?.toolName as string
        const toolDescription = nodeData.inputs?.toolDescription as string

        const tool = new DynamicStructuredTool({
            name: toolName,
            description: toolDescription,
            schema: z.object({
                input: z.string().describe('The input to process')
            }),
            func: async ({ input }) => {
                // Tool logic here
                return `Processed: ${input}`
            }
        })

        return tool
    }
}

module.exports = { nodeClass: MyCustomTool_Tools }
```

## Ví dụ: Document Loader Node

```typescript
// packages/components/nodes/documentloaders/MyLoader/MyLoader.ts

import { INode, INodeData, INodeParams } from '../../../src/Interface'
import { Document } from '@langchain/core/documents'

class MyLoader_DocumentLoaders implements INode {
    label: string
    name: string
    version: number
    type: string
    icon: string
    category: string
    description: string
    baseClasses: string[]
    inputs: INodeParams[]

    constructor() {
        this.label = 'My Document Loader'
        this.name = 'myLoader'
        this.version = 1.0
        this.type = 'Document'
        this.icon = 'loader.svg'
        this.category = 'Document Loaders'
        this.description = 'Load documents from my source'
        this.baseClasses = [this.type, 'Document']

        this.inputs = [
            {
                label: 'Source URL',
                name: 'sourceUrl',
                type: 'string',
                placeholder: 'https://example.com/data'
            },
            {
                label: 'Text Splitter',
                name: 'textSplitter',
                type: 'TextSplitter',
                optional: true
            },
            {
                label: 'Metadata',
                name: 'metadata',
                type: 'json',
                optional: true,
                additionalParams: true
            }
        ]
    }

    async init(nodeData: INodeData): Promise<any> {
        const sourceUrl = nodeData.inputs?.sourceUrl as string
        const textSplitter = nodeData.inputs?.textSplitter
        const metadata = nodeData.inputs?.metadata

        // Load documents
        const docs = await this.loadDocuments(sourceUrl)

        // Add metadata
        if (metadata) {
            docs.forEach(doc => {
                doc.metadata = { ...doc.metadata, ...JSON.parse(metadata) }
            })
        }

        // Split if splitter provided
        if (textSplitter) {
            return await textSplitter.splitDocuments(docs)
        }

        return docs
    }

    private async loadDocuments(url: string): Promise<Document[]> {
        // Implementation
        const response = await fetch(url)
        const text = await response.text()

        return [
            new Document({
                pageContent: text,
                metadata: { source: url }
            })
        ]
    }
}

module.exports = { nodeClass: MyLoader_DocumentLoaders }
```

## Best Practices

### 1. Naming Convention
- **label**: Human-readable, có thể có spaces
- **name**: camelCase, không có spaces
- **type**: PascalCase

### 2. Error Handling

```typescript
async init(nodeData: INodeData): Promise<any> {
    const apiKey = nodeData.inputs?.apiKey as string

    if (!apiKey) {
        throw new Error('API Key is required')
    }

    try {
        // Initialize
    } catch (error) {
        throw new Error(`Failed to initialize: ${error.message}`)
    }
}
```

### 3. Optional Parameters

```typescript
{
    label: 'Max Tokens',
    name: 'maxTokens',
    type: 'number',
    optional: true,           // Không bắt buộc
    additionalParams: true,   // Ẩn trong "Additional Parameters"
    default: 1000
}
```

### 4. Documentation

```typescript
{
    label: 'Temperature',
    name: 'temperature',
    type: 'number',
    description: 'Controls randomness. Lower = more deterministic, Higher = more creative',
    hint: 'Recommended: 0.7 for general use'
}
```

## Tiếp theo

Đọc [10-docker-deployment.md](./10-docker-deployment.md) để triển khai với Docker.
