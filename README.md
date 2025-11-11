# Expo Template

这是一个基于Expo Router的React Native示例工程，使用 TypeScript和NativeWind（Tailwind CSS for React Native），展示了如何使用最新的Expo路由系统构建跨平台移动应用。

## 技术栈

- React Native
- Expo SDK 54
- Expo Router
- NativeWind (Tailwind CSS for React Native)
- TypeScript

## 开始使用

### 安装依赖

```bash
# 使用pnpm安装依赖
pnpm install
```

### 运行项目

```bash
# 启动开发服务器
pnpm start

# 在特定平台运行
pnpm ios      # iOS模拟器
pnpm android  # Android模拟器
pnpm web      # Web浏览器
```

## 项目结构

```
.
├── app/             # Expo Router路由目录
│   ├── _layout.tsx  # 根布局
│   └── index.tsx    # 主屏幕
├── assets/          # 静态资源
├── babel.config.js  # Babel配置
├── tailwind.config.js # Tailwind配置
└── App.tsx          # 应用入口
```

## 功能特性

- 基于文件系统的路由系统
- 响应式UI设计
- 跨平台支持（iOS、Android、Web）
- Tailwind CSS样式集成

## 构建和部署

### Web端构建

```bash
# 导出Web版本
npx expo export --platform web
```

### 原生端构建

```bash
# 预构建原生代码
npx expo prebuild

# 然后可以使用相应的平台工具构建
# iOS: 使用Xcode
# Android: 使用Android Studio
```

## 注意事项

- 确保安装了最新版本的Node.js和npm/pnpm
- 对于iOS开发，需要安装Xcode
- 对于Android开发，需要安装Android Studio和SDK
- 运行web版本前，请确保已安装web相关依赖

## 许可证

MIT