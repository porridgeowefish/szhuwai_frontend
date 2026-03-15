# 户外出行智能策划 - 前端

基于 Vite + React + Tailwind CSS 的现代化户外出行策划书前端界面。

## 技术栈

| 技术 | 版本 | 说明 |
|------|------|------|
| React | 18.x | UI 框架 |
| Vite | 5.x | 构建工具 |
| TypeScript | 5.x | 类型安全 |
| Tailwind CSS | 3.x | 原子化 CSS |
| Recharts | 2.x | 数据可视化 |
| Framer Motion | 11.x | 动画效果 |
| Lucide React | 最新 | 图标库 |

## 项目结构

```
04_Frontend/
├── src/
│   ├── App.tsx              # 主组件（包含所有 UI 逻辑）
│   ├── types.ts              # TypeScript 类型定义
│   └── main.tsx              # 应用入口
├── public/                   # 静态资源
├── package.json              # 依赖配置
├── tsconfig.json             # TypeScript 配置
├── vite.config.ts            # Vite 配置
└── tailwind.config.js        # Tailwind CSS 配置
```

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 启动开发服务器

```bash
npm run dev
```

默认访问地址：`http://localhost:5173`

### 3. 构建生产版本

```bash
npm run build
```

构建产物位于 `dist/` 目录。

### 4. 预览生产构建

```bash
npm run preview
```

## 前后端联调指南

### 后端服务配置

后端服务运行于 `http://localhost:8000`

| 接口 | 方法 | 请求体 | 返回值 |
|------|------|--------|--------|
| `/api/generate-plan` | POST | `{ "user_request": string }` | `OutdoorActivityPlan` |

### 启动后端服务

在 `03_Code/` 目录下：

```bash
# 1. 激活虚拟环境
conda activate real_base

# 2. 配置环境变量（复制 .env.example 到 .env 并填入 API 密钥）
cp .env.example .env

# 3. 启动后端服务
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### 前端请求配置

前端在 `App.tsx` 中的 `handleGenerate` 函数中发起请求：

```typescript
const response = await fetch("http://localhost:8000/api/generate-plan", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ user_request: requestText }),
});
```

### 联调步骤

1. **启动后端服务**（确保运行在 `http://localhost:8000`）
2. **启动前端服务**（`npm run dev`）
3. **访问前端页面**（`http://localhost:5173`）
4. **输入需求并生成策划书**

## 应用状态管理

应用使用 React Hooks 进行状态管理：

| 状态 | 类型 | 说明 |
|------|------|------|
| `requestText` | `string` | 用户输入的出行需求 |
| `plan` | `PlanData \| null` | 生成的策划书数据 |
| `isLoading` | `boolean` | 加载状态 |
| `error` | `string \| null` | 错误信息 |
| `weatherTab` | `'overview' \| 'hourly'` | 天气面板当前标签 |

### 状态流转

```
初始状态 → 空状态（欢迎界面）
    ↓
用户输入需求 → Loading 状态
    ↓
请求成功 → 数据态（显示完整策划书）
    ↓
重新生成 → Loading → 数据态
```

## UI 模块说明

### Header 组件

| 状态 | 内容 |
|------|------|
| `plan === null` | 居中大气输入框 + "生成智能策划"按钮 |
| `plan !== null` | 计划标题/标签 + 右侧小输入框 + 导出按钮 |

### Main 内容区域

| 模块 | 说明 |
|------|------|
| Executive Summary | 轨迹/天气/交通三张总览卡片 |
| Weather Board | 详情与格点 / 逐小时天气预报 |
| Safety & Emergency | 安全评估、风险点、应急联络 |
| Itinerary & POIs | 行程规划 + 途经风景点 |
| Preparation & Gear | 装备建议清单 + 注意事项 |

## 调试技巧

### 1. 浏览器开发者工具

打开 Chrome DevTools（F12）：

- **Network 面板**：查看 API 请求和响应
- **Console 面板**：查看错误日志
- **React DevTools**：查看组件树和状态

### 2. 打印调试

在 `App.tsx` 中添加 `console.log`：

```typescript
const handleGenerate = async () => {
  console.log("开始生成，请求文本:", requestText);
  // ...
  const data = await response.json();
  console.log("后端返回数据:", data);
  setPlan(data);
};
```

### 3. 使用 MOCK 数据

后端未就绪时可使用 MOCK_PLAN 测试前端 UI：

```typescript
// 暂时注释掉 API 调用
// const data = await response.json();
// setPlan(data);

// 使用 MOCK 数据
setPlan(MOCK_PLAN);
```

### 4. 网络代理配置

如果本地使用代理（端口 7890），确保：

1. 后端正确配置代理（在 `.env` 中设置 `PROXY_HTTP/HTTPS`）
2. 前端 API 请求直连后端（无需代理配置）

### 5. 常见错误排查

| 错误 | 原因 | 解决方案 |
|------|------|----------|
| `fetch failed` | 后端未启动 | 检查 `localhost:8000` 是否可访问 |
| `404 Not Found` | API 路由错误 | 确认后端路由为 `/api/generate-plan` |
| `CORS 错误` | 跨域问题 | 后端需配置 CORS 中间件 |
| `null.plan_name` | 状态判断错误 | 确保所有 UI 访问都包裹在 `plan && ( ... )` 中 |

## 代码规范

### TypeScript 类型定义

所有数据类型定义在 `src/types.ts`：

```typescript
export interface PlanData {
  plan_id: string;
  created_at: string;
  plan_name: string;
  // ...
}

export interface WeatherData {
  high: number;
  low: number;
  day_desc: string;
  // ...
}

export interface SafetyIssue {
  type: string;
  severity: string;
  description: string;
  mitigation: string;
}
```

### 组件约定

- 使用函数组件 + Hooks
- Props 使用 TypeScript 接口定义
- 样式使用 Tailwind CSS 类名
- 工具函数使用 `cn()` 合并类名（`clsx` + `tailwind-merge`）

## 浏览器兼容性

| 浏览器 | 版本 |
|--------|------|
| Chrome | 最新 2 个版本 |
| Firefox | 最新 2 个版本 |
| Safari | 最新 2 个版本 |
| Edge | 最新 2 个版本 |

## 许可证

MIT License
