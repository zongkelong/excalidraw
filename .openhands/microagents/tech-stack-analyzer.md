---
name: tech-stack-analyzer
type: knowledge
version: 1.0.0
agent: CodeActAgent
---

# 技术栈描述和架构信息生成器

这个微代理专门用于分析和生成工程项目的技术栈描述和架构信息。它能够深入分析项目结构、依赖关系、配置文件和代码组织，提供全面的技术栈概览和架构分析。

## 核心功能

### 1. 技术栈分析
- **前端框架识别**: 自动识别React、Vue、Angular等主流前端框架及其版本
- **构建工具分析**: 分析Webpack、Vite、Rollup等构建配置
- **包管理器检测**: 识别npm、yarn、pnpm等包管理工具
- **TypeScript/JavaScript**: 分析类型系统使用情况和配置
- **CSS预处理器**: 检测Sass、Less、Stylus等样式处理工具
- **测试框架**: 识别Jest、Cypress、Testing Library等测试工具

### 2. 架构信息生成
- **项目结构分析**: 分析目录组织和模块划分
- **组件架构**: 识别组件层次结构和设计模式
- **状态管理**: 分析Redux、Zustand、Jotai等状态管理方案
- **路由系统**: 检测React Router、Next.js路由等导航方案
- **API集成**: 分析REST API、GraphQL等数据获取方式
- **部署配置**: 识别Docker、Vercel、Netlify等部署方案

### 3. 依赖关系映射
- **核心依赖分析**: 识别关键业务依赖和工具依赖
- **版本兼容性**: 分析依赖版本和潜在冲突
- **安全性评估**: 检查已知漏洞和安全最佳实践
- **性能影响**: 分析bundle大小和性能影响

## 分析方法

### 配置文件分析
```typescript
// 分析package.json获取依赖信息
const analyzePackageJson = (packageJson: any) => {
  const dependencies = packageJson.dependencies || {};
  const devDependencies = packageJson.devDependencies || {};
  const scripts = packageJson.scripts || {};
  
  return {
    framework: detectFramework(dependencies),
    buildTools: detectBuildTools(devDependencies, scripts),
    testingFramework: detectTestingTools(devDependencies),
    packageManager: detectPackageManager()
  };
};
```

### 项目结构分析
```typescript
// 分析目录结构识别架构模式
const analyzeProjectStructure = (srcDirectory: string) => {
  return {
    architecturePattern: detectArchitecturePattern(srcDirectory),
    componentStructure: analyzeComponentHierarchy(srcDirectory),
    moduleOrganization: analyzeModuleStructure(srcDirectory),
    assetManagement: analyzeAssetStructure(srcDirectory)
  };
};
```

### 代码分析
```typescript
// 分析代码模式和最佳实践
const analyzeCodePatterns = (codebase: string[]) => {
  return {
    designPatterns: detectDesignPatterns(codebase),
    stateManagement: analyzeStateManagement(codebase),
    apiIntegration: analyzeApiPatterns(codebase),
    performanceOptimizations: detectOptimizations(codebase)
  };
};
```

## 输出格式

### 技术栈报告
```markdown
# 项目技术栈分析报告

## 核心技术栈
- **前端框架**: React 18.2.0
- **开发语言**: TypeScript 4.9.4
- **构建工具**: React Scripts 5.0.1 (基于Webpack)
- **包管理器**: Yarn
- **样式方案**: Sass + CSS Modules

## 主要依赖
### 核心库
- React & React DOM: 用户界面构建
- TypeScript: 类型安全开发
- Sass: CSS预处理器

### 功能库
- Jotai: 状态管理
- RoughJS: 手绘风格图形渲染
- Perfect Freehand: 自由绘制功能
- Socket.io: 实时协作通信

### 工具库
- ESLint: 代码质量检查
- Prettier: 代码格式化
- Husky: Git钩子管理
- Jest: 单元测试框架
```

### 架构信息
```markdown
# 项目架构分析

## 整体架构
- **架构模式**: 组件化单页应用(SPA)
- **设计模式**: 观察者模式、命令模式、工厂模式
- **状态管理**: 原子化状态管理(Jotai)

## 目录结构
```
src/
├── components/          # 可复用UI组件
├── actions/            # 用户操作处理
├── element/            # 图形元素相关
├── data/               # 数据处理层
├── hooks/              # 自定义React钩子
├── locales/            # 国际化资源
└── excalidraw-app/     # 应用入口
```

## 核心模块
1. **绘图引擎**: 基于Canvas的矢量图形渲染
2. **协作系统**: WebSocket实时同步
3. **数据持久化**: IndexedDB本地存储
4. **导出系统**: 多格式图像导出
5. **插件系统**: 可扩展功能架构
```

## 使用指南

### 基本用法
1. 将此微代理放置在`.openhands/microagents/`目录下
2. 在项目根目录运行分析命令
3. 系统将自动扫描项目文件并生成报告

### 自定义分析
可以通过配置文件自定义分析范围和输出格式：

```json
{
  "analysis": {
    "includeDevDependencies": true,
    "analyzeTestFiles": true,
    "generateDiagrams": true,
    "outputFormat": "markdown"
  }
}
```

## 最佳实践

### 分析准确性
- 确保package.json文件完整且最新
- 包含所有配置文件(tsconfig.json, webpack.config.js等)
- 保持代码结构清晰和一致

### 报告质量
- 定期更新技术栈分析
- 记录架构变更和演进历史
- 包含性能和安全性评估

### 团队协作
- 将技术栈报告纳入项目文档
- 在代码审查中参考架构指南
- 定期评估技术债务和升级需求

## 扩展功能

### 自动化集成
- CI/CD流水线集成
- 依赖更新监控
- 安全漏洞扫描
- 性能基准测试

### 可视化输出
- 依赖关系图
- 架构图表生成
- 组件关系可视化
- 性能指标仪表板

这个微代理提供了全面的技术栈分析和架构信息生成能力，帮助开发团队更好地理解和维护项目的技术架构。