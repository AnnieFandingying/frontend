# 📝 待办事项管理系统 (Todo List)

一个基于 Vue 3 + Vite 构建的现代化待办事项管理应用，界面简洁优雅，操作流畅便捷。

## ✨ 项目特点

- 🎨 **现代化设计** - 采用柔和的色彩搭配，视觉体验舒适
- ⚡ **快速响应** - 基于 Vue 3 Composition API，性能优异
- 📱 **响应式布局** - 完美适配桌面端和移动端设备
- 🎯 **简单易用** - 直观的交互设计，零学习成本
- 🔄 **实时更新** - 添加、删除操作即时生效

## 🎯 功能介绍

### 核心功能
- ✅ **添加待办事项** - 输入框输入内容，点击"添加"按钮或按 Enter 键即可添加
- ❌ **删除单项任务** - 每个待办事项右侧都有删除按钮，点击即可删除
- 🗑️ **清空所有任务** - 一键清空所有待办事项
- 📝 **任务列表展示** - 清晰展示所有待办事项
- ⌨️ **键盘支持** - 支持 Enter 键快速添加任务

### 界面特色
- 🎨 **柔和配色方案**
  - 背景色：`#f7f1f1` (浅粉灰)
  - 添加按钮：`#e6f2f2` (浅青色)
  - 删除按钮：`#b8c4c4` (浅蓝灰)
  - 清空按钮：`#efded6` (浅米色)
- 🖱️ **悬浮效果** - 按钮和列表项都有平滑的悬浮动画
- 📐 **卡片式设计** - 采用圆角卡片布局，视觉层次分明

## 🚀 快速开始

### 环境要求
- Node.js 16.0 或更高版本
- npm 7.0 或更高版本

### 安装依赖

```bash
npm install
```

### 开发模式运行

```bash
npm run dev
```

启动后在浏览器中访问 `http://localhost:5173` 即可查看应用。

### 生产环境构建

```bash
npm run build
```

构建后的文件将输出到 `dist` 目录。

### 代码检查

```bash
npm run lint
```

## 🛠️ 技术栈

- **前端框架**: Vue 3
- **构建工具**: Vite 5
- **开发语言**: JavaScript (ES6+)
- **样式方案**: CSS3 (Scoped Styles)
- **包管理器**: npm

## 📁 项目结构

```
todo_list/
├── src/
│   ├── App.vue          # 主应用组件
│   ├── main.js          # 应用入口文件
│   └── assets/          # 静态资源
├── public/              # 公共资源
├── index.html           # HTML 模板
├── package.json         # 项目配置
├── vite.config.js       # Vite 配置
└── README.md           # 项目文档
```

## 💡 使用说明

### 添加待办事项
1. 在输入框中输入待办事项内容
2. 点击"添加"按钮或按下 Enter 键
3. 新的待办事项将出现在列表中

### 删除待办事项
- 点击任意待办事项右侧的"删除"按钮即可删除该项

### 清空所有待办事项
- 点击底部的"清空所有"按钮可以删除所有待办事项

## 🎨 界面预览

应用包含以下主要区域：
1. **标题栏** - 显示"本周待办事项"
2. **任务列表区** - 展示所有待办事项
3. **输入区域** - 用于添加新的待办事项
4. **清空区域** - 包含清空所有任务的按钮

## 📱 响应式支持

应用在不同设备上都有良好的显示效果：
- **桌面端** (>768px): 横向布局，最佳体验
- **移动端** (≤768px): 纵向堆叠，适配小屏幕

## 🔧 开发工具推荐

### IDE 配置
推荐使用 [VS Code](https://code.visualstudio.com/) + [Vue Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar) 扩展

### 浏览器开发工具
- Chrome/Edge: [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
- Firefox: [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)

## 📄 许可证

本项目仅供学习和个人使用。

## 🤝 贡献

欢迎提出问题和建议！

## 📮 联系方式

如有任何问题，欢迎通过 Issue 提出。

---

**最后更新时间**: 2025年11月27日
