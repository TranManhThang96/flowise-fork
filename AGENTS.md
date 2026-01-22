# AGENTS.md

This file provides guidance for agentic coding assistants working in the Flowise repository.

## Build, Lint, and Test Commands

### Development

```bash
# Install dependencies
pnpm install

# Start development servers (parallel)
pnpm dev

# Start production server
pnpm start

# Build all packages
pnpm build

# Clean build artifacts
pnpm clean
```

### Linting and Formatting

```bash
# Run linter
pnpm lint

# Fix linting issues
pnpm lint-fix

# Format code with Prettier
pnpm format
```

### Testing

```bash
# Run all tests
pnpm test

# Run tests for specific package
cd packages/server && pnpm test
cd packages/components && pnpm test

# Run a single test file (server)
cd packages/server && npx jest test/index.test.ts --no-coverage

# Run a single test file (components)
cd packages/components && npx jest src/validator.test.ts --no-coverage

# Run tests in watch mode
cd packages/components && pnpm test:watch

# Run tests with coverage
cd packages/components && pnpm test:coverage
```

## Code Style Guidelines

### TypeScript/JavaScript Files

- Server and components use TypeScript
- UI uses JavaScript/JSX
- Strict mode enabled for TypeScript
- Experimental decorators enabled (for TypeORM)

### Formatting (Prettier)

```json
{
    "printWidth": 140,
    "singleQuote": true,
    "jsxSingleQuote": true,
    "trailingComma": "none",
    "tabWidth": 4,
    "semi": false,
    "endOfLine": "auto"
}
```

### Imports

- Use named imports for utility functions: `import { cloneDeep, omit } from 'lodash'`
- Use default imports for modules: `import express from 'express'`
- Group imports: external libraries, internal modules, relative paths
- No unused imports (ESLint warns on unused-imports/no-unused-imports)

### Naming Conventions

- Classes: PascalCase (e.g., `InternalFlowiseError`, `Ollama_LLMs`)
- Functions/variables: camelCase (e.g., `getAllNodes`, `getNodeByName`)
- Constants: UPPER_SNAKE_CASE (e.g., `OMIT_QUEUE_JOB_DATA`)
- Interfaces: PascalCase with `I` prefix (e.g., `INode`, `INodeData`, `INodeParams`)
- Files: kebab-case for services/routes, index.ts for exports
- Test files: `*.test.ts` or `*.spec.ts` suffix

### Error Handling

- Use custom `InternalFlowiseError` class for server errors
- Include HTTP status codes: `throw new InternalFlowiseError(StatusCodes.NOT_FOUND, 'Message')`
- Wrap try-catch blocks for all service functions
- Use `getErrorMessage(error)` utility for error stringification
- Console statements: allow `warn`, `error`, `info` (warns on other console calls)

### Type Safety

- Use `as` type assertions sparingly, prefer type guards
- Optional chaining with `?.` for nested access
- Destructure with type annotations: `const { name, id } = nodeData`
- Use strict property initialization (set to false in tsconfig)

### File Structure

- Server: `src/routes/`, `src/controllers/`, `src/services/`, `src/utils/`, `src/errors/`
- Components: `nodes/` categorized by type (llms, chains, tools, etc.)
- UI: `src/routes/`, `src/store/`, `src/ui-component/`, `src/api/`, `src/utils/`
- Index files use default exports for service objects

### Node Components

- Implement `INode` interface
- Define properties: `label`, `name`, `version`, `type`, `icon`, `category`, `description`
- Include `baseClasses` extending from LangChain base classes
- Use `inputs` array for configuration parameters
- Implement `init(nodeData: INodeData)` method
- Export with `module.exports = { nodeClass: ClassName }`

### Database

- TypeORM for ORM
- Entities in `src/database/entities/`
- Migrations in `src/database/migrations/`
- Use snake_case for database column names
- Decorators: `@Entity`, `@Column`, `@PrimaryGeneratedColumn`, `@ManyToOne`, etc.

### Testing

- Use Jest with ts-jest preset
- Test environment: node
- Test regex for server: `((\\.|/)index\\.test)\\.tsx?$`
- Test regex for components: `(/__tests__/.*|(\\.|/)(test|spec))\\.tsx?$`
- Use `describe` and `it` (or `test`) blocks
- Mock external dependencies
- Test timeout: 6 minutes for server tests (300 seconds default)

### Comments

- Do NOT add comments unless asked
- Keep code self-documenting through clear naming
- Use JSDoc only for complex utility functions requiring external documentation

### Environment

- Node.js: >=18.15.0 <19.0.0 || ^20
- Package manager: pnpm >=9
- Build tool: Turbo (monorepo orchestration)

### Branch Naming

- Features: `feature/<Your New Feature>`
- Bug fixes: `bugfix/<Your New Bugfix>`

### Console Usage

- `console.warn`, `console.error`, `console.info` allowed
- `console.log` warns in CI, use logger utility instead
