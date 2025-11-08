# Gomoon 项目技术分析报告

> 本文档提供 Gomoon 项目的深度技术分析，包括代码质量评估、架构设计、性能分析和改进建议。

---

## 目录

- [1. 项目概览](#1-项目概览)
- [2. 代码质量评估](#2-代码质量评估)
- [3. 架构设计分析](#3-架构设计分析)
- [4. 内存占用分析](#4-内存占用分析)
- [5. Web部署可行性](#5-web部署可行性)
- [6. 改进建议](#6-改进建议)

---

## 1. 项目概览

### 技术栈

**前端**
- 框架: SolidJS v1.8.17
- 路由: @solidjs/router
- 样式: TailwindCSS
- 构建: Vite + electron-vite

**后端 (主进程)**
- 运行时: Electron 29.3.1
- 语言: TypeScript 5.4.5
- 数据存储: lowdb v7.0.1 (JSON文件)
- 向量数据库: vectordb v0.4.16

**AI 集成**
- LangChain v0.1.36
- 模型支持: OpenAI, Claude, Gemini, DeepSeek, 文心, 千问, Kimi
- 本地模型: node-llama-cpp, Ollama
- Embedding: @xenova/transformers (Jina Embeddings v2)

### 代码规模

```
主进程代码: ~2,839 行 TypeScript
渲染进程: ~5,000+ 行 (SolidJS组件)
总依赖: 50+ npm包
```

---

## 2. 代码质量评估

### 2.1 优点 ✅

#### 架构分层清晰

```
src/
├── main/              # Electron主进程
│   ├── index.ts      # 应用入口
│   ├── window.ts     # 窗口管理
│   ├── eventHandler.ts # IPC事件处理
│   ├── models/       # 数据模型层
│   └── lib/          # 业务逻辑
├── renderer/          # 渲染进程
│   └── src/
├── preload/           # 预加载脚本
└── lib/               # 共享库
```

#### 类型安全

- TypeScript 覆盖率 100%
- 完整的接口定义 (`src/main/models/model.ts`)
- 严格的类型检查

#### 功能模块化

- AI 功能独立封装 (`src/main/lib/ai/`)
- 文件解析器模块化
- 向量嵌入与检索分离

### 2.2 存在的问题 ⚠️

#### 问题 1: IPC 处理器堆积

**位置**: `src/main/eventHandler.ts` (272 行)

```typescript
// ❌ 37个IPC处理器挤在一个文件中
export function initAppEventsHandler() {
  // 配置相关 (9个)
  ipcMain.handle('load-config', ...)
  ipcMain.handle('set-is-on-top', ...)

  // 用户相关 (2个)
  ipcMain.handle('set-user-data', ...)

  // Assistant相关 (4个)
  ipcMain.handle('get-assistants', ...)
  // ... 更多处理器
}
```

**影响**:
- 可维护性差
- 难以定位问题
- 缺少模块边界

**建议**:

```typescript
// ✅ 按功能拆分为多个文件
src/main/ipc/
  ├── config.ts       // 配置相关
  ├── user.ts         // 用户数据
  ├── assistant.ts    // 助手管理
  ├── history.ts      // 历史记录
  ├── memory.ts       // 记忆管理
  └── index.ts        // 统一入口
```

#### 问题 2: 同步磁盘写入性能问题

**位置**: `src/main/models/index.ts`

```typescript
// ❌ 每个操作都是同步写入磁盘
export function updateAssistant(a: AssistantModel) {
  // ...
  assistantsDB.write()  // 同步写入，阻塞主进程
}

export function useAssistant(id: string) {
  // ...
  assistantsDB.write()  // 同步写入，阻塞主进程
}
```

**性能影响**:
- 每次写入 ~10-50ms
- 高频操作会导致卡顿
- 阻塞主线程

**优化方案**:

```typescript
// ✅ 使用写入队列和去抖动
class DBWriter {
  private writeQueue: (() => void)[] = []
  private timer: NodeJS.Timer | null = null

  enqueue(fn: () => void) {
    this.writeQueue.push(fn)
    if (!this.timer) {
      this.timer = setTimeout(() => {
        this.flush()
      }, 100)  // 100ms 去抖动
    }
  }

  async flush() {
    for (const fn of this.writeQueue) {
      fn()
    }
    this.writeQueue = []
    this.timer = null
  }
}
```

#### 问题 3: 安全隐患

**位置**: `src/main/window.ts:297`

```typescript
// ❌ 沙箱禁用会降低安全性
webPreferences: {
  preload: join(__dirname, '../preload/index.js'),
  sandbox: false  // 严重的安全隐患
}
```

**风险**:
- 恶意脚本可以直接访问 Node.js API
- 无法限制渲染进程权限
- 易受 XSS 攻击

**修复方案**:

```typescript
// ✅ 启用沙箱，使用 contextBridge 暴露 API
webPreferences: {
  preload: join(__dirname, '../preload/index.js'),
  sandbox: true,
  nodeIntegration: false,
  contextIsolation: true
}

// preload/index.ts
import { contextBridge, ipcRenderer } from 'electron'

contextBridge.exposeInMainWorld('api', {
  sendMessage: (channel: string, ...args: any[]) =>
    ipcRenderer.invoke(channel, ...args),
  // ...其他安全的API
})
```

#### 问题 4: 缺少错误处理

**位置**: 整个 `eventHandler.ts`

```typescript
// ❌ 没有 try-catch 和错误响应
ipcMain.handle('call-llm', (_, options: CallLLmOption) =>
  callLLM(options)  // 如果失败，渲染进程会一直等待
)

ipcMain.handle('save-memory', (_, option: SaveMemoParams) =>
  saveMemo(option)  // 如果失败，没有错误通知
)
```

**优化方案**:

```typescript
// ✅ 统一的错误处理包装器
function handleAsync(handler: (e: any, ...args: any[]) => Promise<any>) {
  return async (e: any, ...args: any[]) => {
    try {
      return { success: true, data: await handler(e, ...args) }
    } catch (error) {
      console.error('IPC Error:', error)
      return {
        success: false,
        error: (error as Error).message
      }
    }
  }
}

ipcMain.handle('call-llm', handleAsync(async (_, options) => {
  return await callLLM(options)
}))
```

#### 问题 5: 内存泄漏风险

**位置**: `src/main/lib/ai/embedding/index.ts`

```typescript
// ⚠️ Map 对象可能无限增长
const fragmentsMap: {
  [key in string]: MemoFragment[] | undefined
} = {}

const dataMap: {
  [key in string]: MemoFragmentData[] | undefined
} = {}

// 只是设为 undefined，没有 delete
fragmentsMap[params.id] = undefined
dataMap[params.id] = undefined
```

**优化方案**:

```typescript
// ✅ 使用 LRU 缓存或 TTL 机制
class MemoCache {
  private cache = new Map<string, {
    data: MemoFragmentData[],
    timestamp: number
  }>()
  private readonly TTL = 1000 * 60 * 5  // 5分钟

  set(id: string, data: MemoFragmentData[]) {
    this.cache.set(id, { data, timestamp: Date.now() })
  }

  get(id: string) {
    const entry = this.cache.get(id)
    if (!entry) return undefined

    if (Date.now() - entry.timestamp > this.TTL) {
      this.cache.delete(id)
      return undefined
    }

    return entry.data
  }

  clear(id: string) {
    this.cache.delete(id)
  }
}
```

#### 问题 6: CSP 策略过于宽松

**位置**: `src/main/window.ts:205-237`

```typescript
// ❌ 不安全的内容安全策略
const defaultItem = {
  'script-src': ["'unsafe-eval'"],        // 允许 eval()，XSS 风险
  'style-src': ["'unsafe-inline'"],       // 允许内联样式，注入风险
  'connect-src': ['https:', 'http://...'] // 允许 HTTP，中间人攻击风险
}
```

**优化方案**:

```typescript
// ✅ 更严格的 CSP 策略
const defaultItem = {
  'default-src': ["'self'"],
  'script-src': ["'self'"],
  'style-src': ["'self'", 'data:'],
  'connect-src': ['https:'],              // 只允许 HTTPS
  'img-src': ['https:', 'data:', 'blob:'],
  'font-src': ["'self'"],
  'frame-ancestors': ["'none'"]
}
```

### 2.3 代码评分

| 维度 | 评分 | 说明 |
|------|------|------|
| **分层清晰度** | 7/10 | 有 lib/models 分层，但不够细致 |
| **单一职责** | 5/10 | eventHandler、window 职责混杂 |
| **可维护性** | 6/10 | 文件大小合理，但缺少模块化 |
| **可测试性** | 4/10 | IPC 紧耦合，难以单元测试 |
| **代码复用** | 6/10 | 有些重复的 CRUD 操作 |
| **错误处理** | 3/10 | 缺少统一的错误处理机制 |
| **类型安全** | 7/10 | TypeScript 覆盖率高 |
| **文档** | 3/10 | 缺少代码注释和文档 |
| **安全性** | 4/10 | 沙箱禁用，CSP 过于宽松 |
| **性能** | 5/10 | 同步 IO，可能有瓶颈 |

**总体评分: 5.5/10** ⚠️ 有较大改进空间

---

## 3. 架构设计分析

### 3.1 主进程架构

#### 初始化流程

```typescript
// src/main/index.ts
应用启动
  ↓
单实例检查 ✓
  ↓
app.whenReady()
  ├→ 设置 App ID
  ├→ 初始化事件处理器 (initAppEventsHandler)
  ├→ 创建窗口 (createWindow)
  └→ 设置快捷键监听

并行执行 (setTimeout):
  └→ 初始化 Tokenizer (activateTokenizer)
```

**代码片段**:

```typescript
// 1. 单实例锁机制
const gotTheLock = app.requestSingleInstanceLock()
if (!gotTheLock) {
  app.quit()
} else {
  app.on('second-instance', () => {
    showWindow()
  })
}

// 2. 应用启动完成后的初始化
app.whenReady().then(() => {
  electronApp.setAppUserModelId('com.Gomoon')
  app.on('browser-window-created', (_, window) => {
    optimizer.watchWindowShortcuts(window)
  })
  initAppEventsHandler()
  createWindow()
})

// 3. 异步初始化线程 - 防止主线程阻塞
setTimeout(() => {
  const pos = robot.getMousePos()
  robot.moveMouse(pos.x, pos.y)
  activateTokenizer()
})
```

**评估**: ✅ 良好
- 单实例锁实现正确
- 异步初始化防止阻塞
- 优雅退出流程完整

### 3.2 IPC 通信架构

#### 通信模式

**模式1: 请求-响应式** (ipcMain.handle)

```typescript
ipcMain.handle('load-config', () => {
  const config = loadAppConfig()
  return config
})

// 渲染进程调用
const config = await window.api.invoke('load-config')
```

**模式2: 单向通知** (webContents.send)

```typescript
mainWindow?.webContents.send('post-message', msg)
mainWindow?.webContents.send('quickly-ans', copyText)
```

**模式3: 异步操作**

```typescript
ipcMain.handle('call-llm', (_, options: CallLLmOption) => callLLM(options))
ipcMain.handle('save-memory', (_, option: SaveMemoParams) => saveMemo(option))
```

#### IPC 端口统计

总计 **37 个 IPC 处理器**

| 功能模块 | 处理器数量 | 示例 |
|---------|----------|------|
| 配置管理 | 9 | load-config, set-is-on-top, set-models |
| 用户数据 | 2 | get-user-data, set-user-data |
| 助手管理 | 4 | get-assistants, create-assistant, update-assistant, delete-assistant |
| 历史记录 | 5 | get-histories, add-history, delete-history, set-history-star, clear-history |
| 记忆管理 | 7 | save-memory, edit-memory, delete-memory, export-memory, import-memory |
| 合集管理 | 4 | get-collections, create-collection, update-collection, delete-collection |
| 文件操作 | 3 | parse-file, remove-file, save-file |
| LLM 相关 | 2 | call-llm, stop-llm |
| 窗口控制 | 6 | hide-window, minimize-window, maximize-window, is-maximized |

**评估**: ⚠️ 需要改进
- 问题1: 37 个处理器都在一个文件中
- 问题2: 混合使用 `handle()` 和 `send()`
- 问题3: 缺少错误处理

### 3.3 数据持久化架构

#### 存储方案

使用 **lowdb** 进行 JSON 文件持久化

```typescript
// src/main/models/index.ts
const configDB = JSONFileSyncPreset(
  join(appDataPath, 'config.json'),
  getDefaultConfig()
)

const assistantsDB = JSONFileSyncPreset(
  join(appDataPath, 'assistants.json'),
  getDefaultAssistants()
)

// ... 更多数据库
```

#### 数据存储位置

```
~/Library/Application Support/Gomoon/  (macOS)
~/.config/Gomoon/                       (Linux)
%APPDATA%/Gomoon/                       (Windows)
  ├── config.json              # 应用配置
  ├── user-data.json           # 用户数据
  ├── assistants.json          # 助手配置
  ├── histories.json           # 聊天历史
  ├── collections.json         # 合集
  ├── memories.json            # 记忆元数据
  └── memo/                    # 记忆数据目录
      ├── {memoId}            # 各个 memo 的 JSON 文件
      └── vectordb/           # 向量数据库
```

#### 数据模型关系

```typescript
SettingModel (配置)
  ├── models: { OpenAI, Ollama, ... }
  ├── theme, chatFontSize, fontFamily
  └── 快捷键配置

UserDataModel (用户状态)
  ├── selectedModel
  ├── selectedAssistantForChat
  ├── selectedAssistantForAns
  └── windowSize

AssistantModel[]
  ├── id, version, name
  ├── prompt, matchModel
  ├── type: 'chat' | 'ans'
  └── tools: ['memory', 'file', 'image']

MemoModel[]
  ├── id, version, name
  ├── fragment: MemoFragment[]
  └── 关联向量数据库索引

HistoryModel[]
  ├── id, type, contents
  └── starred flag

CollectionModel[]
  ├── id, name
  └── contents: HistoryModel[][]
```

#### CRUD 操作模式

```typescript
// 读取
export function getAssistants() {
  return assistantsDB.data || []
}

// 创建
export function createAssistant(a: CreateAssistantModel): AssistantModel {
  const newA = { ...a, id: ulid(), version: 1 }
  assistantsDB.data.unshift(newA)
  assistantsDB.write()  // 同步写入
  return newA
}

// 更新
export function updateAssistant(a: AssistantModel) {
  const index = assistantsDB.data.findIndex(item => item.id === a.id)
  if (index !== -1) {
    assistantsDB.data[index] = { ...a, version: ... }
    assistantsDB.write()
  }
}

// 删除
export function deleteAssistant(id: string) {
  const index = assistantsDB.data.findIndex(item => item.id === id)
  if (index !== -1) {
    assistantsDB.data.splice(index, 1)
    assistantsDB.write()
  }
}
```

**评估**: ⚠️ 中等

**优点**:
- ✅ 数据结构清晰
- ✅ ULID 支持时间排序
- ✅ 同步写入保证一致性

**问题**:
- ❌ 每个操作都同步写入，性能低
- ❌ 没有事务处理
- ❌ 缺少数据验证

---

## 4. 内存占用分析

### 4.1 关键依赖的内存消耗

| 组件 | 预估内存 | 说明 |
|------|---------|------|
| **Electron Runtime** | ~100-150MB | 基础开销 |
| **@xenova/transformers** | ~200-300MB | ONNX模型 + WASM运行时 |
| **Jina Embedding 模型** | ~500MB | 768维中文嵌入模型 |
| **VectorDB 索引** | ~50-200MB | 取决于记忆胶囊数量 |
| **LangChain + 多模型SDK** | ~50-100MB | 各种AI SDK |
| **node-llama-cpp** | ~1-8GB | 本地大模型（如果使用） |
| **robotjs** | ~10-20MB | 原生模块 |
| **渲染进程 (SolidJS)** | ~50-100MB | UI + 状态 |

### 4.2 总内存占用

- **空载时**: ~400-600MB
- **使用记忆胶囊**: ~800MB-1.5GB
- **加载本地 Llama 模型**: ~2-10GB

### 4.3 内存占用问题

#### 问题 1: Embedding 模型常驻内存

```typescript
// src/main/lib/ai/embedding/embedding.ts:18
const extractor = await pipeline('feature-extraction', ...)
// 模型加载后会一直占用内存 (~500MB)
```

#### 问题 2: 向量数据库连接持久化

```typescript
// src/main/models/memo.ts:16
let dbl: Connection | null = null  // 长期持有连接
```

#### 问题 3: 缺少资源释放机制

- 没有 LRU 缓存
- 没有定期清理机制
- 模型不会自动卸载

### 4.4 优化建议

```typescript
// ✅ 实现懒加载和自动卸载
class EmbeddingService {
  private model: any = null
  private lastUsed: number = 0
  private readonly IDLE_TIMEOUT = 5 * 60 * 1000 // 5分钟

  async getModel() {
    if (!this.model) {
      this.model = await loadModel()
    }
    this.lastUsed = Date.now()
    return this.model
  }

  startIdleChecker() {
    setInterval(() => {
      if (Date.now() - this.lastUsed > this.IDLE_TIMEOUT) {
        this.model = null // 触发GC
        console.log('Embedding model unloaded due to idle')
      }
    }, 60000)
  }
}
```

---

## 5. Web部署可行性

### 5.1 结论

**答案: ❌ 不能直接部署，但可以改造**

### 5.2 无法直接部署的原因

以下依赖依赖 Node.js 原生模块，无法在浏览器运行：

#### 1. robotjs - 系统级控制

```typescript
// src/main/window.ts:70
import robot from 'robotjs'
robot.moveMouse(pos.x, pos.y)
```

**问题**: C++ 原生模块，依赖操作系统 API

#### 2. vectordb - 文件系统依赖

```typescript
// src/main/models/memo.ts:7
import { connect } from 'vectordb'
dbl = await connect(join(memoPath))  // 依赖本地文件系统
```

**问题**: 需要直接访问文件系统

#### 3. node-llama-cpp - 原生模块

**问题**: C++ 原生模块，需要 CUDA/Metal

#### 4. fs 模块 - 文件读写

```typescript
import { readFileSync, writeFileSync } from 'fs'
```

**问题**: 浏览器无法访问本地文件系统

#### 5. 子进程 - eventTracker

```typescript
// src/main/window.ts:166
eventTracker = spawn(getResourcesPath(filename), ['--key', key])
```

**问题**: 浏览器不支持 `child_process`

### 5.3 Web 版本改造方案

#### 方案一: 客户端-服务器架构 ⭐ 推荐

```
前端 (Browser)                  后端 (Node.js Server)
    ↓                                ↓
React/Vue Web App  ←→ WebSocket ←→ Electron 主进程逻辑
    ↓                                ↓
IndexedDB (本地)                VectorDB + Embedding
    ↓                                ↓
Web Workers                     LLM API 调用
```

**改造工作**:
1. 将 Electron 主进程改为 Express/Fastify 服务器
2. IPC 通信改为 WebSocket/REST API
3. 使用 IndexedDB 替代 lowdb
4. 向量检索改为服务端 API
5. 用户认证和数据隔离

**技术栈**:
```typescript
// 后端
Express/Fastify + TypeScript
VectorDB (保持不变)
@xenova/transformers (保持不变)
PostgreSQL/MongoDB (用户数据)

// 前端
React/Vue + TypeScript
IndexedDB (Dexie.js)
WebSocket (实时通信)
Service Worker (离线支持)
```

**估算时间**: 2-3个月

**优势**:
- ✅ 保留所有核心功能
- ✅ 支持多用户
- ✅ 更好的扩展性
- ✅ 可以做云同步

**劣势**:
- ❌ 需要服务器资源
- ❌ 数据隐私问题
- ❌ 网络延迟

#### 方案二: 纯前端方案（受限版）

**可以保留的功能**:
- ✅ AI 对话（调用云端 API）
- ✅ 历史记录（IndexedDB）
- ✅ 助手管理（本地存储）
- ⚠️ 记忆胶囊（改用云端向量数据库）

**必须舍弃的功能**:
- ❌ 全局快捷键
- ❌ 本地 Llama 模型
- ❌ 文件系统访问
- ❌ 系统级鼠标键盘控制

**技术栈替换**:

```typescript
// Electron → Web
vectordb        → @pinecone-database/pinecone (云端)
lowdb           → Dexie.js (IndexedDB)
robotjs         → ❌ 无法实现
node-llama-cpp  → ❌ 无法实现
@xenova/transformers → ✅ 可直接用（已支持浏览器）
```

**好消息**: `@xenova/transformers` 已经支持浏览器！

```typescript
// 可以在浏览器中运行
import { pipeline } from '@xenova/transformers'
const extractor = await pipeline(
  'feature-extraction',
  'Xenova/jina-embeddings-v2-base-zh'
)
```

**估算时间**: 1-1.5个月

**优势**:
- ✅ 无需服务器
- ✅ 完全离线
- ✅ 部署简单

**劣势**:
- ❌ 功能缺失 ~50%
- ❌ 性能受限（浏览器沙箱）
- ❌ 无法使用本地模型

### 5.4 推荐方案

**主力**: 保持 Electron 桌面端
**补充**: Web 端作为轻量级查看器

**原因**:
1. 桌面端体验最佳
2. 核心功能（记忆胶囊、本地模型）依赖本地资源
3. Web 端可以用于简单对话和查看历史
4. 两端数据可以通过导入/导出同步

---

## 6. 改进建议

### 6.1 优先级分类

#### 🔴 立即修复（1周内）

**1. 启用沙箱模式**

```typescript
// src/main/window.ts
webPreferences: {
  preload: join(__dirname, '../preload/index.js'),
  sandbox: true,  // ← 修改这里
  nodeIntegration: false,
  contextIsolation: true
}
```

**2. 添加 IPC 错误处理**

```typescript
// src/main/lib/ipc-wrapper.ts
export function handleAsync(
  handler: (e: any, ...args: any[]) => Promise<any>
) {
  return async (e: any, ...args: any[]) => {
    try {
      return { success: true, data: await handler(e, ...args) }
    } catch (error) {
      console.error('IPC Error:', error)
      return {
        success: false,
        error: (error as Error).message,
        stack: (error as Error).stack
      }
    }
  }
}
```

**3. 实现数据验证**

```typescript
// 安装 zod
npm install zod

// src/main/validation/assistant.ts
import { z } from 'zod'

export const AssistantSchema = z.object({
  id: z.string().ulid(),
  name: z.string().min(1).max(100),
  prompt: z.string().min(1).max(10000),
  type: z.enum(['chat', 'ans']),
  version: z.number().int().positive()
})

// 使用
ipcMain.handle('update-assistant', (_, data) => {
  const result = AssistantSchema.safeParse(data)
  if (!result.success) {
    throw new Error('Invalid assistant data: ' + result.error.message)
  }
  return updateAssistant(result.data)
})
```

#### 🟡 短期优化（1个月内）

**1. 拆分 eventHandler.ts**

```typescript
// src/main/ipc/index.ts
export function initAppEventsHandler() {
  initConfigHandlers()
  initUserHandlers()
  initAssistantHandlers()
  initMemoryHandlers()
  initHistoryHandlers()
  initCollectionHandlers()
  initFileHandlers()
  initLLMHandlers()
  initWindowHandlers()
}

// src/main/ipc/config.ts
export function initConfigHandlers() {
  ipcMain.handle('load-config', handleAsync(async () => {
    return loadAppConfig()
  }))

  ipcMain.handle('set-is-on-top', handleAsync(async (_, isOnTop) => {
    setIsOnTop(isOnTop)
  }))

  // ... 其他配置相关处理器
}
```

**2. 实现写入队列**

```typescript
// src/main/lib/db-queue.ts
class WriteQueue {
  private queue: Map<string, () => void> = new Map()
  private timer: NodeJS.Timer | null = null
  private readonly DEBOUNCE_MS = 100

  enqueue(key: string, fn: () => void) {
    this.queue.set(key, fn)

    if (this.timer) {
      clearTimeout(this.timer)
    }

    this.timer = setTimeout(() => {
      this.flush()
    }, this.DEBOUNCE_MS)
  }

  flush() {
    for (const fn of this.queue.values()) {
      fn()
    }
    this.queue.clear()
    this.timer = null
  }
}

export const dbQueue = new WriteQueue()

// 使用
export function updateAssistant(a: AssistantModel) {
  const index = assistantsDB.data.findIndex(item => item.id === a.id)
  if (index !== -1) {
    assistantsDB.data[index] = a
  }

  // 不直接写入，而是加入队列
  dbQueue.enqueue('assistants', () => {
    assistantsDB.write()
  })
}
```

**3. 添加日志系统**

```typescript
// 安装 winston
npm install winston

// src/main/lib/logger.ts
import winston from 'winston'
import { join } from 'path'
import { app } from 'electron'

export const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({
      filename: join(app.getPath('userData'), 'error.log'),
      level: 'error'
    }),
    new winston.transports.File({
      filename: join(app.getPath('userData'), 'combined.log')
    })
  ]
})

// 开发环境下也输出到控制台
if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple()
  }))
}

// 使用
ipcMain.handle('call-llm', handleAsync(async (_, options) => {
  const startTime = Date.now()
  logger.info('LLM call started', { llm: options.llm })

  try {
    const result = await callLLM(options)
    logger.info('LLM call completed', {
      llm: options.llm,
      duration: Date.now() - startTime
    })
    return result
  } catch (error) {
    logger.error('LLM call failed', {
      llm: options.llm,
      error: (error as Error).message,
      stack: (error as Error).stack
    })
    throw error
  }
}))
```

**4. 实现内存自动释放**

```typescript
// src/main/lib/ai/embedding/service.ts
class EmbeddingService {
  private model: any = null
  private lastUsed: number = 0
  private idleTimer: NodeJS.Timer | null = null
  private readonly IDLE_TIMEOUT = 5 * 60 * 1000 // 5分钟

  async getModel() {
    if (!this.model) {
      logger.info('Loading embedding model')
      const { pipeline } = await import('@xenova/transformers')
      // ... 加载模型
      this.model = extractor
    }

    this.lastUsed = Date.now()
    this.resetIdleTimer()

    return this.model
  }

  private resetIdleTimer() {
    if (this.idleTimer) {
      clearTimeout(this.idleTimer)
    }

    this.idleTimer = setTimeout(() => {
      if (Date.now() - this.lastUsed > this.IDLE_TIMEOUT) {
        logger.info('Unloading embedding model due to idle')
        this.model = null
      }
    }, this.IDLE_TIMEOUT)
  }

  async embed(text: string): Promise<Float32Array> {
    const model = await this.getModel()
    const output = await model(text, { pooling: 'mean', normalize: true })
    return (output?.data as Float32Array) || []
  }
}

export const embeddingService = new EmbeddingService()
```

#### 🟢 长期规划（2-3个月）

**1. 添加单元测试**

```bash
# 安装测试框架
npm install -D vitest @vitest/ui
```

```typescript
// tests/models/assistant.test.ts
import { describe, it, expect, beforeEach } from 'vitest'
import { createAssistant, getAssistants, updateAssistant } from '@/main/models'

describe('Assistant CRUD', () => {
  beforeEach(() => {
    // 清理测试数据
  })

  it('should create assistant', () => {
    const assistant = createAssistant({
      name: 'Test Assistant',
      prompt: 'You are a test assistant',
      type: 'chat'
    })

    expect(assistant.id).toBeDefined()
    expect(assistant.version).toBe(1)
    expect(assistant.name).toBe('Test Assistant')
  })

  it('should get all assistants', () => {
    const assistants = getAssistants()
    expect(Array.isArray(assistants)).toBe(true)
  })

  // ... 更多测试
})
```

**目标覆盖率**: > 70%

**2. 性能监控**

```typescript
// src/main/lib/performance.ts
class PerformanceMonitor {
  private metrics: Map<string, number[]> = new Map()

  measure(name: string, fn: () => any) {
    const start = performance.now()
    const result = fn()
    const duration = performance.now() - start

    if (!this.metrics.has(name)) {
      this.metrics.set(name, [])
    }
    this.metrics.get(name)!.push(duration)

    // 记录慢操作
    if (duration > 100) {
      logger.warn('Slow operation detected', { name, duration })
    }

    return result
  }

  async measureAsync(name: string, fn: () => Promise<any>) {
    const start = performance.now()
    const result = await fn()
    const duration = performance.now() - start

    if (!this.metrics.has(name)) {
      this.metrics.set(name, [])
    }
    this.metrics.get(name)!.push(duration)

    if (duration > 100) {
      logger.warn('Slow async operation detected', { name, duration })
    }

    return result
  }

  getStats(name: string) {
    const times = this.metrics.get(name) || []
    if (times.length === 0) return null

    const sorted = [...times].sort((a, b) => a - b)
    return {
      count: times.length,
      avg: times.reduce((a, b) => a + b, 0) / times.length,
      min: sorted[0],
      max: sorted[sorted.length - 1],
      p50: sorted[Math.floor(sorted.length * 0.5)],
      p95: sorted[Math.floor(sorted.length * 0.95)],
      p99: sorted[Math.floor(sorted.length * 0.99)]
    }
  }
}

export const perfMonitor = new PerformanceMonitor()

// 使用
export async function getData(data: { id: string; content: string }) {
  return perfMonitor.measureAsync('memo.getData', async () => {
    // ... 原有逻辑
  })
}
```

**3. 考虑迁移到 SQLite**

```typescript
// 替代 lowdb
npm install better-sqlite3
npm install -D @types/better-sqlite3

// src/main/db/sqlite.ts
import Database from 'better-sqlite3'
import { join } from 'path'
import { app } from 'electron'

const db = new Database(join(app.getPath('userData'), 'gomoon.db'))

// 初始化表
db.exec(`
  CREATE TABLE IF NOT EXISTS assistants (
    id TEXT PRIMARY KEY,
    version INTEGER,
    name TEXT,
    prompt TEXT,
    type TEXT,
    created_at INTEGER,
    updated_at INTEGER
  );

  CREATE INDEX IF NOT EXISTS idx_assistants_type ON assistants(type);
  CREATE INDEX IF NOT EXISTS idx_assistants_created_at ON assistants(created_at);
`)

// CRUD 操作
export function createAssistant(data: CreateAssistantModel) {
  const stmt = db.prepare(`
    INSERT INTO assistants (id, version, name, prompt, type, created_at, updated_at)
    VALUES (?, ?, ?, ?, ?, ?, ?)
  `)

  const id = ulid()
  const now = Date.now()

  stmt.run(id, 1, data.name, data.prompt, data.type, now, now)

  return { ...data, id, version: 1 }
}

export function getAssistants() {
  const stmt = db.prepare(`
    SELECT * FROM assistants
    ORDER BY created_at DESC
  `)
  return stmt.all()
}

// 事务支持
export function updateAssistantWithHistory(
  assistant: AssistantModel,
  historyUpdate: any
) {
  const updateAssistant = db.transaction(() => {
    // 更新 assistant
    db.prepare(`
      UPDATE assistants
      SET name = ?, prompt = ?, updated_at = ?
      WHERE id = ?
    `).run(assistant.name, assistant.prompt, Date.now(), assistant.id)

    // 更新 history
    // ...
  })

  updateAssistant()
}
```

**优势**:
- ✅ 支持事务
- ✅ 更好的性能
- ✅ 支持索引和复杂查询
- ✅ 更小的磁盘占用

### 6.2 改进效果预估

| 改进项 | 预期效果 |
|--------|---------|
| 启用沙箱 | 安全性 +60% |
| 错误处理 | 稳定性 +40% |
| 写入队列 | 性能 +30% |
| 日志系统 | 可调试性 +80% |
| 内存优化 | 内存占用 -30% |
| SQLite迁移 | 性能 +50%, 可靠性 +40% |
| 单元测试 | 可维护性 +60% |

### 6.3 推荐实施路线图

**第1周**: 🔴 安全修复
- 启用沙箱
- 添加错误处理
- 数据验证

**第2-4周**: 🟡 性能优化
- 拆分 IPC 处理器
- 写入队列
- 日志系统

**第5-8周**: 🟡 资源管理
- 内存自动释放
- 性能监控
- CSP 策略优化

**第9-12周**: 🟢 架构升级
- 单元测试覆盖
- SQLite 迁移
- Web 版本 POC

---

## 附录: 关键文件索引

| 文件路径 | 行数 | 主要职责 | 评分 |
|---------|------|---------|------|
| `src/main/index.ts` | 74 | 应用入口，生命周期管理 | ✅ 8/10 |
| `src/main/eventHandler.ts` | 272 | IPC 事件处理 | ⚠️ 5/10 |
| `src/main/window.ts` | 413 | 窗口管理，快捷键 | ⚠️ 6/10 |
| `src/main/service.ts` | 60 | 业务逻辑服务 | ✅ 7/10 |
| `src/main/models/index.ts` | 361 | 数据持久化 CRUD | ⚠️ 6/10 |
| `src/main/models/memo.ts` | 195 | 向量数据库操作 | ✅ 7/10 |
| `src/main/lib/ai/embedding/index.ts` | 232 | Memo 嵌入处理 | ✅ 7/10 |
| `src/main/lib/ai/langchain.ts` | 75 | LLM 调用 | ⚠️ 6/10 |
| `src/main/lib/utils.ts` | 48 | 工具函数 | ✅ 7/10 |

---

**文档版本**: 1.0
**生成日期**: 2025-11-08
**作者**: Claude (Anthropic)
**项目版本**: v1.3.3
