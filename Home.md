 # 🎓 Gaokao Vocab Master (高考单词大师)

一款专为高中生设计的高效英语单词记忆应用。内置完整高考 3500+ 词汇（实际收录 3817 词），界面美观大气，交互流畅，支持多设备响应式适配，助你轻松攻克英语词汇关！

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-18.3-61DAFB.svg)
![Vite](https://img.shields.io/badge/Vite-6.0-646CFF.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6.svg)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-06B6D4.svg)
![Tests](https://img.shields.io/badge/tests-35%20passed-brightgreen.svg)

---

## 目录

- [项目概述](#项目概述)
- [功能特性](#功能特性)
- [技术架构](#技术架构)
- [快速开始](#快速开始)
- [项目结构](#项目结构)
- [核心模块](#核心模块)
- [测试](#测试)
- [部署](#部署)
- [贡献指南](#贡献指南)
- [更新日志](#更新日志)
- [许可证](#许可证)

---

## 项目概述

**Gaokao Vocab Master** 是一个现代化的高考英语单词学习应用，采用 React + TypeScript + Vite 技术栈构建。项目专注于提供流畅、美观、高效的学习体验，帮助高中生系统性地掌握高考英语词汇。

### 核心目标

- 📚 提供完整的 3817 个高考英语词汇
- 🎯 通过多种学习模式提高记忆效率
- 📱 支持手机、平板、桌面多端适配
- 💾 本地数据持久化，无需联网
- 🧪 完整的单元测试保障代码质量

---

## 功能特性

### 📚 完整词库

| 特性 | 描述 |
|------|------|
| 词汇量 | 收录高考英语大纲 **3817 个单词** |
| 单词信息 | 每个单词包含：音标、词性、详细中文释义 |
| 搜索功能 | 支持英文单词和中文释义双向搜索 |

### 📊 可视化进度

- 主页仪表盘实时展示背诵进度
- 圆形进度环 + 百分比显示
- 已掌握 / 总词汇数一目了然

### 🧠 沉浸式背诵 (Study Mode)

- **精美单词卡片**：简洁优雅的设计，支持点击翻转查看释义
- **智能标记系统**：
  - **"Mastered!"**：标记已掌握，自动更新进度
  - **"Review Later"**：标记待复习，稍后回顾
- **流畅导航**：支持左右箭头切换，进度条实时更新
- **状态标签**：Mastered / Reviewing 状态清晰标识

### 📝 每日测验 (Daily Quiz)

- 智能算法随机抽取 20 个单词生成测验
- 标准四选一题型
- 即时颜色反馈（正确/错误）
- 测验结束显示分数报告和鼓励评语

### 📖 全能词典

- 支持英文单词或中文释义模糊搜索
- 无限滚动 (Infinite Scroll) 技术，流畅加载长列表
- 列表中可直接标记单词为"已掌握"
- 显示掌握状态（Mastered 带勾选图标）

### 📱 多设备响应式设计

| 设备类型 | 设计特点 |
|----------|----------|
| **手机端** | 底部固定导航栏，单手操作友好 |
| **平板端 (iPad)** | 可折叠侧边栏，横竖屏适配 |
| **桌面端** | 固定侧边栏导航，宽屏布局优化 |

### 💾 数据持久化

- 学习进度自动保存到浏览器 LocalStorage
- 支持多标签页同步
- 无需联网，随时随地接着背
- 一键重置进度功能

### 🛡️ 质量保障

- **错误边界处理**：应用崩溃时友好提示
- **数据加载错误处理**：网络异常时显示错误页面
- **输入验证**：防止 XSS 等安全问题
- **性能优化**：GPU 加速动画，60fps 流畅体验

---

## 技术架构

### 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| [React](https://react.dev/) | 18.3.1 | UI 框架 |
| [TypeScript](https://www.typescriptlang.org/) | 5.7.3 | 类型安全 |
| [Vite](https://vitejs.dev/) | 6.0.11 | 构建工具 |
| [Tailwind CSS](https://tailwindcss.com/) | 3.4.17 | 样式框架 |
| [Vitest](https://vitest.dev/) | 3.0.4 | 单元测试 |
| [ESLint](https://eslint.org/) | 9.19.0 | 代码检查 |
| [Capacitor](https://capacitorjs.com/) | 8.1.0 | 移动端打包 |

### 架构特点

```
┌─────────────────────────────────────────────────────────────┐
│                        应用层 (App)                          │
├─────────────────────────────────────────────────────────────┤
│  Dashboard  │  StudyMode  │  QuizMode  │  WordList         │
├─────────────────────────────────────────────────────────────┤
│                      自定义 Hooks                            │
│  useLocalStorage  │  useDebounce  │  useVirtualList        │
├─────────────────────────────────────────────────────────────┤
│                      工具函数层                              │
│  parser.ts  │  quiz.ts  │  array.ts                         │
├─────────────────────────────────────────────────────────────┤
│                      数据层                                  │
│  data.ts  │  data_chunk1.ts  │  data_chunk2.ts  │  data_chunk3.ts │
└─────────────────────────────────────────────────────────────┘
```

---

## 快速开始

### 环境要求

- Node.js >= 18.0.0
- npm >= 9.0.0

### 安装步骤

1. **克隆项目**
   ```bash
   git clone https://github.com/Jimmy-xuzimo/gaokao-vocab.git
   cd gaokao-vocab
   ```

2. **安装依赖**
   ```bash
   npm install
   ```

3. **启动开发服务器**
   ```bash
   npm run dev
   ```
   打开浏览器访问 `http://localhost:5173` 即可开始使用。

### 可用脚本

| 命令 | 说明 |
|------|------|
| `npm run dev` | 启动开发服务器 |
| `npm run build` | 生产环境构建 |
| `npm run preview` | 预览生产构建 |
| `npm test` | 运行单元测试 |
| `npm run test:coverage` | 运行测试并生成覆盖率报告 |
| `npm run lint` | 运行 ESLint 检查 |
| `npm run typecheck` | 运行 TypeScript 类型检查 |

---

## 项目结构

```
gaokao-vocab/
├── src/
│   ├── components/          # React 组件
│   │   ├── Dashboard/       # 主页仪表盘
│   │   ├── StudyMode/       # 学习模式
│   │   ├── QuizMode/        # 测验模式
│   │   ├── WordList/        # 单词列表
│   │   ├── ErrorBoundary.tsx # 错误边界
│   │   ├── Icons.tsx        # 图标组件
│   │   └── index.ts         # 组件导出
│   ├── hooks/               # 自定义 Hooks
│   │   ├── useLocalStorage.ts
│   │   ├── useDebounce.ts
│   │   ├── useVirtualList.ts
│   │   └── index.ts
│   ├── utils/               # 工具函数
│   │   ├── parser.ts        # 词汇解析
│   │   ├── quiz.ts          # 测验逻辑
│   │   ├── array.ts         # 数组操作
│   │   └── index.ts
│   ├── data.ts              # 词汇数据主文件
│   ├── data_chunk1.ts       # 词汇数据分片1
│   ├── data_chunk2.ts       # 词汇数据分片2
│   ├── data_chunk3.ts       # 词汇数据分片3
│   ├── types.ts             # TypeScript 类型定义
│   ├── App.tsx              # 主应用组件
│   ├── index.tsx            # 应用入口
│   └── index.css            # 全局样式
├── android/                 # Android 原生项目
├── .github/workflows/       # GitHub Actions
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── README.md
```

---

## 核心模块

### 1. 词汇解析模块 (parser.ts)

负责将原始文本数据解析为结构化的单词对象。

```typescript
// 核心函数
export function parseVocabulary(rawData: string): Word[]
export function generateStableId(englishWord: string): string
export function isPhonetic(line: string): boolean
export function hasChinese(line: string): boolean
```

### 2. 测验生成模块 (quiz.ts)

实现智能测验算法，生成四选一题目。

```typescript
// 核心函数
export function generateQuiz(allWords: Word[], count: number): QuizQuestion[]
export function calculateScore(answers: number[], questions: QuizQuestion[]): number
export function getScoreRating(score: number, total: number): RatingResult
```

### 3. 本地存储 Hook (useLocalStorage.ts)

实现学习进度的本地持久化存储。

```typescript
// 使用方式
const [learnedIds, setLearnedIds] = useLocalStorage<Set<string>>('gaokao-learned', new Set());
```

**特性**：
- 支持 Set 类型的序列化/反序列化
- 多标签页同步
- 错误静默处理
- 使用 ref 避免闭包问题

### 4. 无限滚动列表 (WordList)

实现高性能的长列表渲染。

**特性**：
- 虚拟滚动优化
- 防抖滚动处理
- 自动加载更多
- 搜索过滤

---

## 测试

项目包含完整的单元测试套件：

```bash
# 运行测试
npm test

# 运行测试并生成覆盖率报告
npm run test:coverage
```

### 测试覆盖范围

| 模块 | 测试数量 | 说明 |
|------|----------|------|
| 词汇解析逻辑 | 12 个 | parser.ts 的各种解析场景 |
| 测验生成算法 | 14 个 | quiz.ts 的题目生成和评分 |
| 数组工具函数 | 9 个 | array.ts 的辅助函数 |
| **总计** | **35 个** | **全部通过** |

---

## 部署

### Web 部署

```bash
# 构建生产版本
npm run build

# 预览构建结果
npm run preview
```

构建输出位于 `dist/` 目录，可直接部署到任何静态托管服务。

### PWA 支持

项目已配置 Vite PWA 插件，支持：
- 离线访问
- 添加到主屏幕
- 自动更新

### Android 应用打包

```bash
# 添加 Android 平台
npx cap add android

# 同步 Web 资源到 Android 项目
npx cap sync

# 打开 Android Studio
npx cap open android
```

---

## 贡献指南

欢迎提交 Issue 或 Pull Request 来改进这个项目！

### 提交 PR 流程

1. Fork 本仓库
2. 创建你的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个 Pull Request

### 代码规范

- 使用 TypeScript 编写代码
- 遵循 ESLint 规则
- 为新功能添加单元测试
- 保持组件简洁，单一职责

### 提交规范

```
feat: 新功能
fix: 修复问题
docs: 文档更新
style: 代码格式调整
refactor: 重构代码
test: 测试相关
chore: 构建/工具相关
```

---

## 更新日志

### v1.0.0 (2025-02-14)

- ✨ 初始版本发布
- 📚 完整收录 3817 个高考词汇
- 📱 支持手机、平板、桌面端响应式适配
- 🧠 沉浸式单词卡片学习模式
- 📝 智能测验系统
- 💾 LocalStorage 数据持久化
- 🛡️ 完整的错误处理和边界情况处理
- 🧪 35 个单元测试全覆盖

---

## 许可证

MIT License © 2025 Jimmy Xu

---

**祝各位学子金榜题名！🎉**

⭐ 如果这个项目对你有帮助，请给个 Star 支持一下！