# Hướng Dẫn Tạo Custom Nodes Flowise

Tài liệu này hướng dẫn bạn cách tạo custom nodes cho Flowise để mở rộng khả năng của nền tảng.

## 📋 Mục Lục

- [Node là gì?](#node-là-gì)
- [Kiến trúc Node](#kiến-trúc-node)
- [Tạo Custom Node - Quick Start](#tạo-custom-node---quick-start)
- [Các loại Node thường gặp](#các-loại-node-thường-gặp)
- [Node Development Chi Tiết](#node-development-chi-tiết)
- [Testing Custom Nodes](#testing-custom-nodes)
- [Deploy Custom Nodes](#deploy-custom-nodes)
- [Best Practices](#best-practices)

---

## Node là gì?

Trong Flowise, **Node** là một module có thể kéo thả vào canvas để xây dựng chatflow. Mỗi node đại diện cho một functionality cụ thể:

- **LLM Nodes**: Language Models (OpenAI, Anthropic, v.v.)
- **Tool Nodes**: Tools (Google Search, Calculator, v.v.)
- **Chain Nodes**: Chains (Sequential, RetrievalQA, v.v.)
- **Memory Nodes**: Memory types (Buffer, Summary, v.v.)
- **Vector Store Nodes**: Vector databases (Pinecone, Qdrant, v.v.)
- **Embedding Nodes**: Embedding models
- **Document Loader Nodes**: Document loaders
- **Utility Nodes**: Utilities (Text Splitter, JSON Agent, v.v.)

---

## Kiến trúc Node

### INode Interface

Mọi node trong Flowise đều phải implement `INode` interface:

```typescript
interface INode {
    label: string // Hiển thị trên UI
    name: string // Tên định danh (unique)
    version: number // Phiên bản
    type: string // Loại node
    icon: string // Icon hiển thị
    category: string // Category hiển thị trong sidebar
    description: string // Mô tả ngắn
    baseClasses: string[] // Base classes (LangChain classes)
    inputs?: INodeParams[] // Input parameters
    outputs?: INodeParams[] // Output parameters
    credential?: INodeParams // Credential input (optional)
    loadMethods?: Record<string, Function> // Load methods cho dynamic options
    init(nodeData: INodeData): Promise<any> // Initialize method
}
```

### INodeParams Interface

```typescript
interface INodeParams {
    label: string // Label hiển thị trên UI
    name: string // Parameter name
    type: string // Parameter type
    default?: any // Default value
    placeholder?: string // Placeholder text
    description?: string // Description
    optional?: boolean // Optional or required
    rows?: number // Số rows cho textarea
    step?: number // Step cho number input
    additionalParams?: boolean // Show in additional params section
    list?: boolean // Allow multiple values
    options?: Array<{ label: string; value: any }> // Dropdown options
}
```

---

## Tạo Custom Node - Quick Start

### Step 1: Tạo folder cho node mới

```bash
cd packages/components/nodes/llms

# Tạo folder mới cho node của bạn
mkdir MyCustomLLM
cd MyCustomLLM
```

### Step 2: Tạo file implementation

Tạo file `MyCustomLLM.ts`:

```typescript
import { BaseLLM, BaseLLMParams } from '@langchain/core/language_models/llms'
import { INode, INodeData, INodeParams } from '../../../src/Interface'
import { getBaseClasses } from '../../../src/utils'

class MyCustomLLM implements INode {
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
        this.label = 'My Custom LLM'
        this.name = 'myCustomLLM'
        this.version = 1.0
        this.type = 'MyCustomLLM'
        this.icon = 'MyCustomLLM.svg'
        this.category = 'LLMs'
        this.description = 'My custom LLM implementation'
        this.baseClasses = [this.type, ...getBaseClasses(BaseLLM)]
        this.inputs = [
            {
                label: 'Model Name',
                name: 'modelName',
                type: 'string',
                default: 'my-model'
            },
            {
                label: 'API Key',
                name: 'apiKey',
                type: 'password',
                description: 'Your API key'
            },
            {
                label: 'Temperature',
                name: 'temperature',
                type: 'number',
                default: 0.7,
                step: 0.1
            }
        ]
    }

    async init(nodeData: INodeData): Promise<any> {
        const modelName = nodeData.inputs?.modelName as string
        const apiKey = nodeData.inputs?.apiKey as string
        const temperature = nodeData.inputs?.temperature as number

        // Initialize your LLM here
        const llm = new MyCustomLLMImplementation({
            model: modelName,
            apiKey: apiKey,
            temperature: temperature
        })

        return llm
    }
}

module.exports = { nodeClass: MyCustomLLM }
```

### Step 3: Export node từ components index

Edit file `packages/components/src/index.ts`:

```typescript
export * from './nodes/llms/MyCustomLLM/MyCustomLLM'
```

### Step 4: Build và restart

```bash
# Build components package
cd packages/components
pnpm build

# Restart backend server để load node mới
cd ../../
pnpm start
```

### Step 5: Test node

1. Mở http://localhost:8080
2. Mở canvas mới
3. Search "My Custom LLM" trong sidebar
4. Kéo node vào canvas
5. Configure inputs
6. Test node

---

## Các loại Node thường gặp

### 1. LLM Node

Dùng để implement các language models.

```typescript
import { BaseLLM, BaseLLMParams } from '@langchain/core/language_models/llms'
import { INode, INodeData } from '../../../src/Interface'

class MyLLM implements INode {
    label = 'My LLM'
    name = 'myLLM'
    version = 1.0
    type = 'MyLLM'
    icon = 'MyLLM.svg'
    category = 'LLMs'
    description = 'My custom LLM'
    baseClasses = [this.type, ...getBaseClasses(BaseLLM)]

    inputs = [
        {
            label: 'Model Name',
            name: 'modelName',
            type: 'string'
        },
        {
            label: 'API Key',
            name: 'apiKey',
            type: 'password'
        }
    ]

    async init(nodeData: INodeData): Promise<BaseLLM> {
        const modelName = nodeData.inputs?.modelName as string
        const apiKey = nodeData.inputs?.apiKey as string

        const llm = new BaseLLM({
            modelName: modelName,
            apiKey: apiKey
        })

        return llm
    }
}
```

### 2. Tool Node

Dùng để implement các tools cho agents.

```typescript
import { Tool } from '@langchain/core/tools'
import { INode, INodeData } from '../../../src/Interface'

class MyTool implements INode {
    label = 'My Tool'
    name = 'myTool'
    version = 1.0
    type = 'MyTool'
    icon = 'MyTool.svg'
    category = 'Tools'
    description = 'My custom tool'
    baseClasses = [this.type, ...getBaseClasses(Tool)]

    inputs = [
        {
            label: 'Description',
            name: 'description',
            type: 'string',
            default: 'My custom tool for...'
        }
    ]

    async init(nodeData: INodeData): Promise<Tool> {
        const description = nodeData.inputs?.description as string

        const tool = new Tool({
            name: 'my_tool',
            description: description,
            func: async (input: string) => {
                // Your tool logic here
                return `Result: ${input}`
            }
        })

        return tool
    }
}
```

### 3. Vector Store Node

Dùng để implement vector databases.

```typescript
import { VectorStore } from '@langchain/core/vectorstores'
import { INode, INodeData } from '../../../src/Interface'

class MyVectorStore implements INode {
    label = 'My Vector Store'
    name = 'myVectorStore'
    version = 1.0
    type = 'MyVectorStore'
    icon = 'MyVectorStore.svg'
    category = 'Vector Stores'
    description = 'My custom vector store'
    baseClasses = [this.type, ...getBaseClasses(VectorStore)]

    inputs = [
        {
            label: 'Index Name',
            name: 'indexName',
            type: 'string'
        },
        {
            label: 'API Key',
            name: 'apiKey',
            type: 'password'
        }
    ]

    async init(nodeData: INodeData): Promise<VectorStore> {
        const indexName = nodeData.inputs?.indexName as string
        const apiKey = nodeData.inputs?.apiKey as string

        const vectorStore = new MyVectorStoreImplementation({
            indexName: indexName,
            apiKey: apiKey
        })

        return vectorStore
    }
}
```

### 4. Chain Node

Dùng để implement chains.

```typescript
import { Chain } from '@langchain/core/chains'
import { INode, INodeData } from '../../../src/Interface'

class MyChain implements INode {
    label = 'My Chain'
    name = 'myChain'
    version = 1.0
    type = 'MyChain'
    icon = 'MyChain.svg'
    category = 'Chains'
    description = 'My custom chain'
    baseClasses = [this.type, ...getBaseClasses(Chain)]

    inputs = [
        {
            label: 'LLM',
            name: 'llm',
            type: 'BaseLanguageModel'
        },
        {
            label: 'Prompt',
            name: 'prompt',
            type: 'BasePromptTemplate'
        }
    ]

    async init(nodeData: INodeData): Promise<Chain> {
        const llm = nodeData.inputs?.llm as BaseLanguageModel
        const prompt = nodeData.inputs?.prompt as BasePromptTemplate

        const chain = new Chain({
            llm: llm,
            prompt: prompt
        })

        return chain
    }
}
```

---

## Node Development Chi Tiết

### Input Types

| Type                 | Description        | Ví dụ           |
| -------------------- | ------------------ | --------------- |
| `string`             | Text input         | Model name      |
| `number`             | Number input       | Temperature     |
| `password`           | Password input     | API key         |
| `boolean`            | Checkbox           | Enable debug    |
| `options`            | Dropdown selection | Model type      |
| `BaseLanguageModel`  | LLM node input     | Chain input     |
| `BasePromptTemplate` | Prompt node input  | Chain input     |
| `BaseVectorStore`    | Vector store input | Retriever input |
| `BaseCache`          | Cache node input   | LLM cache       |
| `Tool`               | Tool node input    | Agent tools     |

### Dynamic Options (Load Methods)

Để load options động từ API:

```typescript
class MyNode implements INode {
    loadMethods = {
        getModels: async (nodeData: INodeData, options: any) => {
            // Call API để get danh sách models
            const response = await fetch('https://api.example.com/models', {
                headers: {
                    Authorization: `Bearer ${nodeData.inputs?.apiKey}`
                }
            })
            const data = await response.json()

            // Return format cho UI dropdown
            return data.models.map((model: any) => ({
                label: model.name,
                value: model.id
            }))
        }
    }

    inputs = [
        {
            label: 'Model',
            name: 'model',
            type: 'options',
            loadMethod: 'getModels' // Reference load method
        }
    ]
}
```

### Credential Support

Để node yêu cầu credential:

```typescript
class MyNode implements INode {
    credential: INodeParams = {
        label: 'Credential',
        name: 'credential',
        type: 'credential',
        credentialNames: ['myCustomCredential']
    }

    async init(nodeData: INodeData): Promise<any> {
        const credentialData = nodeData.inputs?.credential as any

        // Access decrypted credential data
        const apiKey = credentialData.apiKey

        // Use credential
        const model = new MyModel({ apiKey: apiKey })

        return model
    }
}
```

### Icon

Thêm icon cho node:

1. Tạo file `.svg` cùng folder với node implementation
2. Set `icon` property:

```typescript
this.icon = 'MyNode.svg'
```

### Helper Functions

Các helper functions hữu ích:

```typescript
import { getBaseClasses } from '../../../src/utils'
import { removeAPIKeys } from '../../../src/utils'

// Get base classes cho LangChain classes
const baseClasses = [this.type, ...getBaseClasses(BaseLLM)]

// Remove API keys từ logs/output
const sanitized = removeAPIKeys(result)
```

---

## Testing Custom Nodes

### Unit Tests

Tạo file test trong `__tests__/` hoặc `.test.ts`:

```typescript
import { MyNode } from '../MyNode'

describe('MyNode', () => {
    it('should initialize correctly', async () => {
        const node = new MyNode()

        const nodeData = {
            inputs: {
                apiKey: 'test-key',
                modelName: 'test-model'
            }
        }

        const result = await node.init(nodeData)

        expect(result).toBeDefined()
        expect(result.apiKey).toBe('test-key')
    })

    it('should throw error without API key', async () => {
        const node = new MyNode()

        const nodeData = {
            inputs: {}
        }

        await expect(node.init(nodeData)).rejects.toThrow('API key is required')
    })
})
```

### Integration Tests

Test node trong chatflow:

1. Tạo chatflow với node mới
2. Execute chatflow
3. Verify output

---

## Deploy Custom Nodes

### Option 1: Contribute to Core

Fork repo, create PR với node mới:

```bash
# Fork and clone
git clone https://github.com/YOUR_USERNAME/Flowise.git
cd Flowise

# Create feature branch
git checkout -b feature/add-my-custom-node

# Add node implementation
# ...

# Commit and push
git add .
git commit -m "feat: add My Custom LLM node"
git push origin feature/add-my-custom-node

# Create PR on GitHub
```

### Option 2: Community Marketplace

Deploy node lên Flowise community marketplace:

1. Tạo repo riêng cho node
2. Follow community node guidelines
3. Submit để được review
4. Deploy lên marketplace

### Option 3: Local Development

Sử dụng node local cho development:

1. Add node vào `packages/components/nodes/`
2. Build components: `pnpm --filter components build`
3. Restart backend

---

## Best Practices

### 1. Naming Conventions

- Class name: PascalCase với mô tả rõ ràng

    ```typescript
    class OpenAI_LLMs {} // ✅ Good
    class openai {} // ❌ Bad
    ```

- Node name: camelCase
    ```typescript
    name: 'openai' // ✅ Good
    name: 'OpenAI' // ❌ Bad
    ```

### 2. Error Handling

```typescript
async init(nodeData: INodeData): Promise<any> {
  try {
    // Validate inputs
    if (!nodeData.inputs?.apiKey) {
      throw new InternalFlowiseError(
        StatusCodes.BAD_REQUEST,
        'API Key is required'
      )
    }

    // Initialize node
    const model = new MyModel({
      apiKey: nodeData.inputs.apiKey
    })

    return model
  } catch (error) {
    throw new InternalFlowiseError(
      StatusCodes.INTERNAL_SERVER_ERROR,
      `Failed to initialize node: ${getErrorMessage(error)}`
    )
  }
}
```

### 3. Type Safety

```typescript
// ✅ Good - Explicit types
const apiKey = nodeData.inputs?.apiKey as string
const temperature = parseFloat(nodeData.inputs?.temperature as string)

// ❌ Bad - Implicit any
const apiKey = nodeData.inputs?.apiKey
```

### 4. Input Validation

```typescript
async init(nodeData: INodeData): Promise<any> {
  // Validate required inputs
  const modelName = nodeData.inputs?.modelName
  if (!modelName) {
    throw new Error('Model name is required')
  }

  // Validate input type
  const temperature = nodeData.inputs?.temperature
  if (temperature && typeof temperature !== 'number') {
    throw new Error('Temperature must be a number')
  }

  // Validate input range
  if (temperature && (temperature < 0 || temperature > 2)) {
    throw new Error('Temperature must be between 0 and 2')
  }

  // Initialize node...
}
```

### 5. Documentation

```typescript
class MyNode implements INode {
    label = 'My Node' // Short, descriptive label
    name = 'myNode'
    description = 'My custom node for...' // Clear description
    category = 'LLMs' // Appropriate category
}
```

### 6. Performance

- Cache expensive operations
- Use async/await properly
- Avoid blocking operations
- Use pagination cho large datasets

### 7. Security

- Never hardcode credentials
- Always validate inputs
- Remove API keys từ logs
- Use HTTPS cho API calls

---

## Examples

Xem các node hiện có trong `packages/components/nodes/` để học từ ví dụ thực tế:

- `nodes/llms/OpenAI/` - LLM implementation
- `nodes/tools/GoogleSearch/` - Tool implementation
- `nodes/vectorstores/Pinecone/` - Vector store implementation
- `nodes/chains/ConversationChain/` - Chain implementation

---

## Troubleshooting

### Node không hiển thị trong sidebar

1. Đảm bảo node đã được export trong `packages/components/src/index.ts`
2. Build lại components: `pnpm --filter components build`
3. Restart backend server

### Node init() không được gọi

1. Check node data structure
2. Check if inputs có đúng types
3. Check logs trong terminal

### Test fail

1. Check test setup
2. Mock external dependencies
3. Verify input data

---

## Next Steps

- [BACKEND-DEEP-DIVE.md](./BACKEND-DEEP-DIVE.md) - Deep dive backend
- [FRONTEND-DEEP-DIVE.md](./FRONTEND-DEEP-DIVE.md) - Deep dive frontend
- [KIEN-TRUC.md](./KIEN-TRUC.md) - Kiến trúc tổng quan

---

_Bài viết cập nhật lần cuối: 2025-01-22_
