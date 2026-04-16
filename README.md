# Agents Templates

这个目录存放 5 份面向不同项目类型的技术总监型 Agent 模板。每个文件都是一份可直接复制、重命名或作为 `CLAUDE.md` 基础版本使用的 Markdown 提示词。

## 文件列表

- `frontend-technical-director.md`
  - 适用于 React + TypeScript + Vite 前端项目
  - 聚焦组件架构、状态管理、样式系统、性能与测试

- `backend-technical-director.md`
  - 适用于 Node.js / Nest.js / Fastify 后端项目
  - 聚焦 API 契约、分层架构、数据库建模、稳定性与可观测性

- `fullstack-technical-director.md`
  - 适用于 Turborepo + pnpm 的全栈 Monorepo 项目
  - 聚焦共享类型、前后端协作、端到端类型安全与工程化

- `ai-agent-technical-director.md`
  - 适用于 Vercel AI SDK + LangGraph.js + MCP 的 Agent 项目
  - 聚焦 Agent 编排、工具集成、上下文工程、成本控制与安全边界

- `chrome-extension-technical-director.md`
  - 适用于 Manifest V3 + TypeScript + WXT/Vite 的 Chrome 扩展项目
  - 聚焦多环境架构、消息通信、权限控制、上架合规与多浏览器兼容

## 适用场景

当你需要为不同类型的 TypeScript 项目准备一份高层技术管理型系统提示词时，可以直接从这里选择最接近的一份作为基础模板。

这些模板的共同特点：

- 强调技术决策、任务拆解和代理分工
- 默认不直接写代码，而是负责管理与协调
- 明确技术栈约束、工作流程和重要原则
- 适合作为项目根目录下的 `CLAUDE.md` 初始版本

## 使用建议

1. 根据项目类型选择最接近的一份模板。
2. 复制内容到项目根目录的 `CLAUDE.md`。
3. 按实际项目栈删除不需要的备选技术，例如 `Nest.js / Fastify` 中未使用的一项。
4. 根据业务特点补充项目专属约束，例如目录结构、发布流程、文档规范或测试要求。

## 命名说明

当前文件名采用“项目类型 + technical-director”风格，便于在同一目录中继续扩展更多模板。

如果后续需要，也可以按具体产品或宿主环境再派生专属版本，例如：

- Chrome Extension
- Electron App
- SaaS Admin
- AI Chat App
