# 美容理发店预约系统

基于 Convex 全栈框架的美容理发店预约管理系统，提供完整的预约、服务管理、员工管理等功能。

## 项目概述

本系统是一个现代化的美容理发店预约管理平台，支持用户在线预约、服务管理、员工排班、营业数据分析等功能。采用前后端分离架构，后端使用 Convex 提供 API 和数据库服务，前端使用 React + TypeScript + Tailwind CSS 构建响应式用户界面。

## 功能特性

### 👤 用户端功能
- **用户注册/登录**: 支持邮箱注册和第三方登录
- **服务浏览**: 查看服务项目、价格、时长等信息
- **在线预约**: 选择服务、造型师、时间段进行预约
- **预约管理**: 查看、修改、取消预约
- **会员体系**: 积累计算、会员等级管理
- **评价系统**: 对服务进行评价和反馈

### 👨‍💼 员工端功能
- **工作台**: 查看今日预约、业绩统计
- **预约管理**: 确认、完成预约，添加服务备注
- **工作时间**: 设置个人工作时间和休息日
- **业绩统计**: 查看服务次数、收入统计
- **客户评价**: 查看客户反馈和评分

### 🏪 管理端功能
- **服务管理**: 添加、编辑、删除服务项目
- **员工管理**: 员工信息、权限管理
- **预约管理**: 查看所有预约，处理异常情况
- **营业设置**: 营业时间、店铺信息配置
- **数据分析**: 营业数据、客流量分析
- **营销管理**: 促销活动、会员管理

## 技术栈

### 后端技术
- **Convex**: 全栈应用框架，提供数据库、实时同步和云函数
- **TypeScript**: 类型安全的 JavaScript 超集
- **Node.js**: JavaScript 运行时环境

### 前端技术
- **React 18**: 用户界面库
- **TypeScript**: 类型安全开发
- **Tailwind CSS**: 实用优先的 CSS 框架
- **React Router v6**: 前端路由管理
- **React Query**: 数据获取和状态管理
- **React Hook Form**: 表单处理
- **Framer Motion**: 动画库

### 部署与托管
- **Vercel**: 前端托管平台
- **Convex Cloud**: 后端服务和数据库托管

## 项目结构

```
convex-demo/
├── convex/                    # Convex 后端代码
│   ├── schema.ts             # 数据模型定义
│   ├── functions/            # API 函数
│   │   ├── users.ts         # 用户管理
│   │   ├── appointments.ts  # 预约管理
│   │   ├── services.ts      # 服务管理
│   │   ├── staff.ts         # 员工管理
│   │   └── analytics.ts     # 数据分析
│   └── _generated/          # 自动生成的类型
├── src/                      # 前端代码
│   ├── components/          # 通用组件
│   │   ├── ui/             # UI 基础组件
│   │   ├── forms/          # 表单组件
│   │   └── common/         # 业务组件
│   ├── pages/              # 页面组件
│   │   ├── customer/       # 客户端页面
│   │   ├── staff/          # 员工端页面
│   │   └── admin/          # 管理端页面
│   ├── hooks/              # 自定义 Hooks
│   ├── utils/              # 工具函数
│   ├── types/              # TypeScript 类型
│   └── styles/             # 样式文件
├── docs/                    # 项目文档
│   ├── 技术架构方案.md      # 系统架构设计
│   ├── 数据库Schema设计.md   # 数据库设计
│   ├── 后端API函数设计.md    # API 接口设计
│   ├── 前端页面设计.md      # 前端界面设计
│   ├── 项目部署配置指南.md   # 部署配置指南
│   └── 项目开发流程.md      # 开发流程规范
└── scripts/                 # 工具脚本
    ├── seed.ts             # 数据初始化
    └── backup.sh           # 数据备份
```

## 快速开始

### 环境要求

- Node.js 18.0 或更高版本
- npm 8.0 或更高版本
- Git 2.0 或更高版本

### 安装步骤

1. **克隆项目**
```bash
git clone <repository-url>
cd convex-demo
```

2. **安装依赖**
```bash
npm install
```

3. **配置环境变量**
```bash
cp .env.example .env.local
# 编辑 .env.local 文件，填入必要的配置
```

4. **启动开发服务器**
```bash
# 启动前端开发服务器
npm run dev

# 启动 Convex 开发服务器
npm run convex:dev
```

5. **访问应用**
- 前端应用: http://localhost:3000
- Convex Dashboard: http://localhost:3000/dashboard

### 数据库初始化

```bash
# 运行种子数据脚本
npm run db:seed
```

## 核心功能模块

### 用户管理
- 用户注册、登录、信息管理
- 会员等级、积分系统
- 用户偏好设置

### 服务管理
- 服务项目增删改查
- 服务分类管理
- 价格和时长设置

### 预约系统
- 实时时间段选择
- 时间冲突检查
- 预约状态管理
- 自动提醒功能

### 员工管理
- 员工信息管理
- 工作时间设置
- 技能标签匹配
- 业绩统计

### 数据分析
- 营业数据统计
- 客流量分析
- 员工业绩报表
- 服务热度分析

## API 接口

### 用户相关
- `getUser`: 获取用户信息
- `createUser`: 创建用户
- `updateUserProfile`: 更新用户信息

### 预约相关
- `createAppointment`: 创建预约
- `getAvailableTimeSlots`: 获取可用时间段
- `confirmAppointment`: 确认预约
- `cancelAppointment`: 取消预约

### 服务相关
- `getServices`: 获取服务列表
- `createService`: 创建服务
- `updateService`: 更新服务

详细 API 文档请参考 [后端API函数设计.md](docs/后端API函数设计.md)

## 部署指南

### 开发环境部署
1. 配置开发环境变量
2. 启动本地开发服务器
3. 运行数据库初始化脚本

### 生产环境部署
1. 配置生产环境变量
2. 部署 Convex 后端服务
3. 部署前端应用到 Vercel
4. 配置域名和 SSL 证书

详细部署指南请参考 [项目部署配置指南.md](docs/项目部署配置指南.md)

## 开发规范

### 代码规范
- 使用 TypeScript 进行类型安全开发
- 遵循 ESLint 和 Prettier 代码格式规范
- 组件采用函数式组件 + Hooks 模式
- 使用 Tailwind CSS 进行样式开发

### Git 工作流
- 采用 Git Flow 分支策略
- 提交信息遵循 Conventional Commits 规范
- 所有代码必须经过 Code Review
- 保持高测试覆盖率

详细开发规范请参考 [项目开发流程.md](docs/项目开发流程.md)

## 系统架构

```mermaid
graph TB
    A[客户端应用] --> B[React Frontend]
    B --> C[Convex Client SDK]
    C --> D[Convex Cloud]

    D --> E[数据库层]
    D --> F[认证服务]
    D --> G[实时同步]
    D --> H[云函数]

    E --> I[用户数据]
    E --> J[预约数据]
    E --> K[服务项目]
    E --> L[员工信息]
    E --> M[店铺设置]

    H --> N[预约管理函数]
    H --> O[用户管理函数]
    H --> P[通知服务]
    H --> Q[业务逻辑函数]
```

## 数据模型

### 核心数据表
- **users**: 用户信息表
- **services**: 服务项目表
- **staff**: 员工信息表
- **appointments**: 预约记录表
- **reviews**: 评价表
- **notifications**: 通知表

详细数据模型设计请参考 [数据库Schema设计.md](docs/数据库Schema设计.md)

## 测试

### 测试类型
- **单元测试**: Jest + React Testing Library
- **集成测试**: 测试组件交互
- **端到端测试**: Playwright
- **API 测试**: Convex 测试框架

### 运行测试
```bash
# 运行所有测试
npm test

# 运行测试并生成覆盖率报告
npm run test:coverage

# 运行端到端测试
npm run test:e2e
```

## 监控和维护

### 性能监控
- Convex 内置性能监控
- Vercel Analytics 前端监控
- 错误追踪和日志记录

### 数据备份
- 定期自动备份
- 手动备份脚本
- 数据恢复流程

## 安全性

### 数据安全
- 用户数据加密存储
- API 访问权限控制
- 输入验证和 XSS 防护

### 业务安全
- 预约时间冲突检查
- 用户身份验证
- 防重复提交机制

## 贡献指南

1. Fork 项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 许可证

本项目采用 MIT 许可证。详情请参考 [LICENSE](LICENSE) 文件。

## 联系方式

- 项目维护者: [Your Name]
- 邮箱: [your.email@example.com]
- 项目地址: [https://github.com/your-username/convex-demo]

## 更新日志

### v1.0.0 (2024-01-01)
- 初始版本发布
- 基础预约功能
- 用户管理系统
- 员工管理功能
- 服务管理系统

---

## 附录

### 相关文档
- [技术架构方案.md](docs/技术架构方案.md)
- [数据库Schema设计.md](docs/数据库Schema设计.md)
- [后端API函数设计.md](docs/后端API函数设计.md)
- [前端页面设计.md](docs/前端页面设计.md)
- [项目部署配置指南.md](docs/项目部署配置指南.md)
- [项目开发流程.md](docs/项目开发流程.md)

### 常见问题

**Q: 如何添加新的服务项目？**
A: 在管理后台的服务管理页面，点击"添加服务"按钮，填写服务信息即可。

**Q: 如何修改员工的工作时间？**
A: 在员工管理页面，选择对应员工，点击"编辑工作时间"，设置工作日和休息时间。

**Q: 预约冲突是如何处理的？**
A: 系统会自动检查时间冲突，当用户选择的时间段已被预约时，会提示用户选择其他时间。

**Q: 如何查看营业数据统计？**
A: 在管理后台的数据分析页面，可以查看详细的营业数据、客流量统计和员工业绩。