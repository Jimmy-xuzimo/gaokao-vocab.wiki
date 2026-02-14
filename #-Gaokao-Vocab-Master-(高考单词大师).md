### **Gaokao Vocab Master**（中文名：**高考单词大师**）是一款专为高中生设计的高效英语单词记忆应用，旨在帮助中国学生攻克高考英语词汇难关。该项目采用现代Web技术栈构建，支持多设备响应式适配，内置完整高考英语大纲词汇（实际收录3817词，超出标准3500词）。

---

## 目录

1. [概述](#概述)
2. [核心功能](#核心功能)
3. [技术架构](#技术架构)
4. [使用指南](#使用指南)
5. [项目结构](#项目结构)
6. [贡献流程](#贡献流程)
7. [版本历史](#版本历史)
8. [常见问题](#常见问题)
9. [相关链接](#相关链接)

---

## 概述

| 属性 | 详情 |
|------|------|
| **项目名称** | Gaokao Vocab Master（高考单词大师）|
| **开发语言** | TypeScript |
| **前端框架** | React 18.3 |
| **构建工具** | Vite 6.0 |
| **样式方案** | Tailwind CSS 3.4 |
| **测试框架** | Vitest 3.0 |
| **许可证** | MIT License |
| **首次发布** | 2025年2月14日 |
| **当前版本** | v1.0.0 |
| **维护状态** | 活跃开发中 |

### 项目背景

高考（普通高等学校招生全国统一考试）是中国最重要的大学入学考试，英语科目要求掌握约3500个核心词汇。然而，传统纸质词汇书存在携带不便、无法追踪学习进度、缺乏互动性等问题。

**Gaokao Vocab Master** 应运而生，通过现代化的Web技术，为学生提供：

- 📱 **随时随地学习** - 支持手机、平板、桌面端
- 📊 **可视化进度追踪** - 实时掌握学习情况
- 🎮 **游戏化体验** - 测验模式增加学习趣味
- 💾 **数据持久化** - 自动保存学习进度

---

## 核心功能

### 1. 完整词库系统

```
┌─────────────────────────────────────────┐
│           词汇数据统计                   │
├─────────────────────────────────────────┤
│  标准高考词汇    │  3500 词             │
│  实际收录词汇    │  3817 词             │
│  超出标准        │  +317 词 (9.1%)      │
│  词汇信息        │  音标、词性、释义     │
└─────────────────────────────────────────┘
```

每个单词包含：
- **英文单词** - 标准拼写
- **音标** - 国际音标标注
- **词性** - 名词、动词、形容词等
- **中文释义** - 详细中文解释

### 2. 学习模式 (Study Mode)

| 功能 | 描述 |
|------|------|
| **单词卡片** | 精美卡片设计，支持点击翻转 |
| **智能队列** | 优先学习未掌握单词 |
| **进度标记** | Mastered / Reviewing 状态 |
| **快速导航** | 左右箭头切换，进度条显示 |
| **防抖处理** | 300ms防抖，防止重复点击 |

**学习流程：**
```
开始学习 → 显示单词卡片 → 点击翻转查看释义
    ↓
选择 Mastered（已掌握）或 Review Later（稍后复习）
    ↓
自动记录进度 → 进入下一个单词
```

### 3. 测验模式 (Quiz Mode)

- **智能抽题** - 随机抽取20个单词生成测验
- **四选一题型** - 标准选择题格式
- **即时反馈** - 正确/错误颜色提示
- **分数报告** - 测验结束显示成绩和评价

### 4. 词典功能 (Dictionary)

| 特性 | 说明 |
|------|------|
| **双向搜索** | 支持英文和中文搜索 |
| **模糊匹配** | 部分匹配即可搜索 |
| **无限滚动** | 流畅加载长列表 |
| **状态标记** | 列表中直接标记已掌握 |
| **防抖优化** | 100ms滚动防抖 |

### 5. 响应式设计

```
┌────────────────────────────────────────┐
│           设备适配方案                  │
├────────────────────────────────────────┤
│  📱 手机端                              │
│     - 底部固定导航栏                    │
│     - 单手操作友好                      │
│     - 触摸优化                          │
├────────────────────────────────────────┤
│  📱 平板端 (iPad)                       │
│     - 可折叠侧边栏                      │
│     - 横竖屏适配                        │
│     - 充分利用屏幕空间                  │
├────────────────────────────────────────┤
│  💻 桌面端                              │
│     - 固定侧边栏导航                    │
│     - 宽屏布局优化                      │
│     - 键盘快捷键支持                    │
└────────────────────────────────────────┘
```

---

## 技术架构

### 技术栈概览

```
┌─────────────────────────────────────────────────┐
│                 技术架构图                       │
├─────────────────────────────────────────────────┤
│  表现层 (Presentation)                           │
│  ├── React 18.3.1       - UI框架                │
│  ├── TypeScript 5.7.3   - 类型安全              │
│  └── Tailwind CSS 3.4.17 - 原子化CSS            │
├─────────────────────────────────────────────────┤
│  构建层 (Build)                                  │
│  ├── Vite 6.0.11        - 构建工具              │
│  ├── ESBuild            - 代码编译              │
│  └── PostCSS            - CSS处理               │
├─────────────────────────────────────────────────┤
│  测试层 (Testing)                                │
│  ├── Vitest 3.0.4       - 单元测试              │
│  └── @testing-library   - 组件测试              │
├─────────────────────────────────────────────────┤
│  数据层 (Data)                                   │
│  ├── LocalStorage       - 本地存储              │
│  └── RAW_DATA           - 词汇数据源            │
└─────────────────────────────────────────────────┘
```

### 核心依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| react | 18.3.1 | UI框架 |
| react-dom | 18.3.1 | DOM渲染 |
| typescript | 5.7.3 | 类型系统 |
| vite | 6.0.11 | 构建工具 |
| tailwindcss | 3.4.17 | CSS框架 |
| vitest | 3.0.4 | 测试框架 |
| vite-plugin-pwa | 0.21.2 | PWA支持 |
| eslint | 9.19.0 | 代码检查 |

### 性能优化

- **代码分割** - 按需加载组件
- **虚拟滚动** - 大数据量列表优化
- **防抖节流** - 减少不必要的计算
- **GPU加速** - CSS动画性能优化
- **PWA缓存** - Service Worker离线支持

---

## 使用指南

### 环境要求

| 要求 | 版本 |
|------|------|
| Node.js | >= 18.0.0 |
| npm | >= 9.0.0 |
| 浏览器 | Chrome 90+, Firefox 88+, Safari 14+ |

### 安装步骤

```bash
# 1. 克隆仓库
git clone https://github.com/Jimmy-xuzimo/gaokao-vocab.git

# 2. 进入项目目录
cd gaokao-vocab

# 3. 安装依赖
npm install

# 4. 启动开发服务器
npm run dev

# 5. 打开浏览器访问
# http://localhost:5173
```

### 可用脚本

| 命令 | 说明 |
|------|------|
| `npm run dev` | 启动开发服务器 |
| `npm run build` | 生产环境构建 |
| `npm run preview` | 预览生产构建 |
| `npm test` | 运行单元测试 |
| `npm run test:coverage` | 生成测试覆盖率报告 |
| `npm run lint` | 运行ESLint检查 |
| `npm run typecheck` | 运行TypeScript类型检查 |

### 部署方式

#### Vercel（推荐）

1. 将代码上传至GitHub
2. 登录 [Vercel](https://vercel.com/)
3. 点击 "Add New Project"
4. 导入GitHub仓库
5. Framework Preset选择 "Vite"
6. 点击 **Deploy**

#### 其他平台

- **GitHub Pages** - 静态托管
- **Netlify** - 自动部署
- **Cloudflare Pages** - CDN加速
- **AWS S3** - 云存储托管

---

## 项目结构

```
gaokao-vocab/
├── public/                    # 静态资源
│   ├── favicon.ico
│   └── ...
├── src/
│   ├── components/            # React组件
│   │   ├── Dashboard/         # 仪表盘
│   │   │   └── index.tsx
│   │   ├── StudyMode/         # 学习模式
│   │   │   └── index.tsx
│   │   ├── QuizMode/          # 测验模式
│   │   │   └── index.tsx
│   │   ├── WordList/          # 单词列表
│   │   │   └── index.tsx
│   │   ├── ErrorBoundary.tsx  # 错误边界
│   │   └── Icons.tsx          # 图标组件
│   ├── hooks/                 # 自定义Hooks
│   │   ├── useLocalStorage.ts # 本地存储
│   │   └── useDebounce.ts     # 防抖处理
│   ├── utils/                 # 工具函数
│   │   ├── parser.ts          # 词汇解析
│   │   ├── parser.test.ts     # 解析器测试
│   │   ├── quiz.ts            # 测验逻辑
│   │   ├── quiz.test.ts       # 测验测试
│   │   ├── array.ts           # 数组工具
│   │   └── array.test.ts      # 数组测试
│   ├── data/                  # 词汇数据
│   │   └── index.ts           # 3817词汇
│   ├── types/                 # TypeScript类型
│   │   └── index.ts
│   ├── App.tsx                # 主应用组件
│   ├── index.tsx              # 入口文件
│   └── index.css              # 全局样式
├── .eslintrc.js               # ESLint配置
├── index.html                 # HTML模板
├── package.json               # 项目配置
├── tailwind.config.js         # Tailwind配置
├── tsconfig.json              # TypeScript配置
├── vite.config.ts             # Vite配置
└── vitest.config.ts           # Vitest配置
```

---

## 贡献流程

### 提交Issue

1. 访问 [Issues页面](https://github.com/Jimmy-xuzimo/gaokao-vocab/issues)
2. 点击 "New Issue"
3. 选择Issue类型（Bug/Feature/Question）
4. 详细描述问题或建议
5. 提交Issue

### 提交Pull Request

```bash
# 1. Fork本仓库

# 2. 克隆你的Fork
git clone https://github.com/YOUR_USERNAME/gaokao-vocab.git

# 3. 创建功能分支
git checkout -b feature/your-feature-name

# 4. 提交更改
git commit -m "feat: 添加新功能"

# 5. 推送到远程
git push origin feature/your-feature-name

# 6. 在GitHub上创建Pull Request
```

### 代码规范

| 规范 | 说明 |
|------|------|
| **TypeScript** | 所有代码使用TypeScript编写 |
| **ESLint** | 遵循项目ESLint规则 |
| **测试** | 新功能必须包含单元测试 |
| **提交信息** | 遵循Conventional Commits规范 |
| **组件** | 保持组件简洁，单一职责 |

### 提交信息规范

```
<type>(<scope>): <subject>

<body>

<footer>
```

**类型说明：**
- `feat` - 新功能
- `fix` - 修复Bug
- `docs` - 文档更新
- `style` - 代码格式
- `refactor` - 重构
- `test` - 测试相关
- `chore` - 构建/工具

---

## 版本历史

### v1.0.0 (2025-02-14)

**初始版本发布**

- ✨ 完整收录3817个高考词汇
- 📱 支持手机、平板、桌面端响应式适配
- 🧠 沉浸式单词卡片学习模式
- 📝 智能测验系统
- 💾 LocalStorage数据持久化
- 🛡️ 完整的错误处理
- 🧪 35个单元测试全覆盖

**技术特性：**
- React 18.3 + TypeScript 5.7
- Vite 6.0构建工具
- Tailwind CSS样式框架
- PWA离线支持
- Vitest测试框架

### 后续计划

| 版本 | 计划功能 |
|------|---------|
| v1.1.0 | 添加发音功能 |
| v1.2.0 | 学习统计图表 |
| v1.3.0 | 用户账户系统 |
| v2.0.0 | AI智能复习算法 |

---

## 常见问题

### Q1: 为什么显示的词汇量是3817而不是3500？

**A:** 我们收录了高考大纲的3500个核心词汇，同时额外添加了317个常见派生词、短语和扩展词汇，帮助学生更全面地掌握英语词汇。

### Q2: 学习进度会丢失吗？

**A:** 不会。学习进度自动保存到浏览器的LocalStorage中，即使关闭浏览器或重启电脑，进度也会保留。支持多标签页同步。

### Q3: 支持离线使用吗？

**A:** 支持。本项目是PWA（渐进式Web应用），首次加载后会缓存资源，之后可以离线使用。需要浏览器支持Service Worker。

### Q4: 如何在手机上安装？

**A:** 
- **iOS Safari**: 点击分享按钮 → "添加到主屏幕"
- **Android Chrome**: 点击菜单 → "安装应用"

### Q5: 可以自定义词汇吗？

**A:** 当前版本暂不支持自定义词汇，但可以通过修改`src/data/index.ts`文件添加自定义词汇，然后重新构建项目。

### Q6: 数据可以导出吗？

**A:** 当前版本暂不支持数据导出功能。可以通过浏览器开发者工具手动导出LocalStorage中的`gaokao-learned`键值。

### Q7: 支持哪些浏览器？

**A:** 支持所有现代浏览器：
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Q8: 如何报告Bug？

**A:** 请访问 [GitHub Issues](https://github.com/Jimmy-xuzimo/gaokao-vocab/issues) 页面，点击 "New Issue" 提交Bug报告，请尽量提供详细的复现步骤和截图。

---

## 相关链接

### 官方链接

| 链接 | 地址 |
|------|------|
| **GitHub仓库** | https://github.com/Jimmy-xuzimo/gaokao-vocab |
| **在线演示** | https://vocab.xuzimo.top |
| **Issues** | https://github.com/Jimmy-xuzimo/gaokao-vocab/issues |
| **Releases** | https://github.com/Jimmy-xuzimo/gaokao-vocab/releases |

### 技术文档

| 文档 | 链接 |
|------|------|
| **React文档** | https://react.dev/ |
| **TypeScript文档** | https://www.typescriptlang.org/docs/ |
| **Vite文档** | https://vitejs.dev/guide/ |
| **Tailwind CSS文档** | https://tailwindcss.com/docs/ |
| **Vitest文档** | https://vitest.dev/guide/ |

### 相关项目

| 项目 | 描述 |
|------|------|
| **高考词汇3500** | 教育部考试中心官方词汇表 |
| **Anki** | 间隔重复记忆软件 |
| **Quizlet** | 在线学习工具 |

---

## 许可证

本项目采用 [MIT License](https://github.com/Jimmy-xuzimo/gaokao-vocab/blob/main/LICENSE) 开源许可证。

```
MIT License

Copyright (c) 2025 Jimmy Xu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

## 致谢

感谢以下开源项目和社区的支持：

- [React](https://react.dev/) - Meta开源的UI库
- [Vite](https://vitejs.dev/) - 下一代前端构建工具
- [Tailwind CSS](https://tailwindcss.com/) - 实用优先的CSS框架
- [Vitest](https://vitest.dev/) - 极速单元测试框架

---

> **最后更新**: 2025年2月15日  
> **文档版本**: v1.0  
> **维护者**: Jimmy Xu

---

*本文档遵循 [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) 授权。*