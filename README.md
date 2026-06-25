# 海啦通信 AI营销视频平台

## 项目简介

一个"懂抖音本地生活流量密码"的AI营销视频导演，自动生成节奏快、文案亲切、有感染力的营销视频。

支持三种视频生成模式：火山引擎一键成片、CapCut-Mate专业剪辑、图生视频，以及爆款仿写功能。

## 已完成功能

### ✅ 第一步：基础架构与认证系统
- 数据库设计与初始化（11张表）
- 用户登录系统（手机号+密码）
- 白名单机制
- 三种角色权限体系（超级管理员、管理员、普通用户）
- 密码管理（自主修改、后台重置）
- JWT Token认证

### ✅ 第二步：后台管理系统
- 用户管理（重置密码、增加次数、开通订阅）
- 白名单管理（添加/删除）
- 订单管理（确认/拒绝订阅订单）
- 使用日志查看
- **系统配置管理（7个配置组，28+字段）**
  - volcano 火山引擎配置
  - TOS 对象存储配置
  - CapCut-Mate 配置
  - image2video 图生视频配置
  - copywriter 爆款仿写配置
  - billing 计费配置
  - payment 支付配置

### ✅ 第三步：前端页面与核心功能
- **index.html** - 工作台页面
  - 四个功能卡片展示
  - 用户信息显示
  - 免费次数和订阅状态显示
  - 动态功能开关（从system_configs读取）
  
- **create.html** - 视频创作页面
  - 支持三种模式：volcano/capcut/image2video
  - 文件上传（视频/图片）
  - 文案输入
  - 视频比例选择（火山引擎模式）
  - 模板选择（CapCut-Mate模式）
  - 实时进度显示
  - 视频预览和下载
  
- **copywriter.html** - 爆款仿写页面
  - 左文案右视频布局
  - 抖音视频链接提取
  - LLM智能仿写
  - 每日使用配额管理
  - 生成视频功能

- **admin.html** - 后台管理页面
  - 完整的7个配置组表单
  - 所有系统配置管理
  - 收款二维码上传

### ✅ 第四步：后端API接口
- **routes/auth.js** - 认证接口
- **routes/admin.js** - 后台管理接口
  - 用户管理
  - 白名单管理
  - 订单管理
  - 系统配置管理（/configs 和 /system-configs）
- **routes/generate.js** - 视频生成接口
  - POST /api/generate/video - 生成视频
  - POST /api/generate/upload - 上传文件
  - 支持三种模式：volcano/capcut/image2video
  - 用户配额检查
  - 使用统计更新
- **routes/copywriter.js** - 爆款仿写接口
  - Puppeteer网页提取
  - LLM智能仿写
  - 每日配额管理
  - 视频生成

## 环境要求

- Node.js >= 16.x
- MySQL >= 5.7
- npm 或 yarn

## 安装步骤

### 1. 安装依赖

```bash
# 安装根目录依赖（可选，用于统一管理）
npm install

# 安装后端依赖
cd backend
npm install
```

### 2. 配置环境变量

复制 `.env.example` 为 `.env` 并修改配置：

```bash
cd backend
cp .env.example .env
```

编辑 `backend/.env` 文件，配置数据库连接信息：

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=你的数据库密码
DB_NAME=video_platform
JWT_SECRET=你的JWT密钥
PORT=5000
NODE_ENV=development
```

### 3. 初始化数据库

确保MySQL服务已启动，然后运行：

```bash
cd backend
mysql -u root -p < database.sql
```

这将创建所有必要的表和初始数据。

**默认超级管理员账号：**
- 手机号：13800138000
- 密码：haila123

⚠️ **重要：请在生产环境中修改默认密码！**

### 4. 启动服务

```bash
# 启动后端服务（在 backend 目录下）
cd backend
npm start

# 或者从根目录启动
npm run server
```

后端服务将在 `http://localhost:5000` 运行。

### 5. 访问前端

直接用浏览器打开 `frontend/index.html` 文件，或使用本地服务器：

```bash
# 安装 serve
npm install -g serve

# 启动前端服务（在项目根目录）
serve frontend -l 3000
```

然后在浏览器中访问 `http://localhost:3000`

## 功能使用说明

### 首次登录流程

1. **添加白名单**：管理员先在后台将手机号添加到白名单
2. **首次登录**：用户输入手机号和密码（任意密码会提示首次登录）
3. **设置密码**：首次登录需要设置密码
4. **后续登录**：使用设置的密码登录

### 角色权限

#### 超级管理员（super_admin）
- 所有后台功能
- 管理员管理（增删改）
- 系统配置

#### 普通管理员（admin）
- 用户管理
- 白名单管理
- 订阅管理
- 订单管理
- 使用日志
- ❌ 不能操作系统配置和管理员管理

#### 普通用户（user）
- 使用前端视频生成功能
- 访问工作台
- 生成视频（受配额限制）
- 爆款仿写（每日1次）

### 后台管理功能

1. **概览仪表盘**：查看统计数据
2. **用户管理**：重置密码、增加次数、开通订阅
3. **白名单管理**：添加/删除白名单手机号
4. **订单管理**：确认/拒绝订阅订单
5. **系统配置**：7个配置组管理
6. **使用日志**：查看所有操作记录

## 数据库表结构

1. `whitelist` - 白名单表
2. `users` - 用户表
3. `usage_logs` - 使用日志表
4. `mode3_subscriptions` - 订阅记录表
5. `videos` - 视频生成记录表
6. `system_configs` - 系统配置表（7个配置组，28+字段）
7. `orders` - 订单表
8. `bgm_library` - BGM库表
9. `copywriter_usage` - 爆款仿写使用记录表
10. `uploaded_files` - 上传文件记录表
11. `generation_history` - 视频生成历史表

## 项目结构

```
AI_cut/
├── backend/
│   ├── config/
│   │   └── database.js          # 数据库连接配置
│   ├── middleware/
│   │   └── auth.js              # JWT认证中间件
│   ├── routes/
│   │   ├── auth.js              # 认证路由
│   │   ├── admin.js             # 后台管理路由
│   │   ├── generate.js          # 视频生成路由
│   │   └── copywriter.js        # 爆款仿写路由
│   ├── uploads/                 # 上传文件存储目录
│   ├── database.sql             # 数据库初始化脚本
│   ├── package.json             # 后端依赖
│   └── server.js                # 服务器入口
├── frontend/
│   ├── index.html               # 工作台页面
│   ├── create.html              # 视频创作页面
│   ├── copywriter.html          # 爆款仿写页面
│   └── admin.html               # 后台管理页面
├── package.json                 # 根目录依赖
└── README.md                    # 项目文档
```

## API接口文档

### 认证相关

- `POST /api/auth/login` - 登录
- `POST /api/auth/first-login-setup` - 首次登录设置密码
- `POST /api/auth/change-password` - 修改密码（需token）
- `GET /api/auth/me` - 获取当前用户信息（需token）

### 后台管理（需要token和admin角色）

- `GET /api/admin/dashboard` - 获取仪表盘数据
- `GET /api/admin/users` - 获取用户列表
- `POST /api/admin/users/:id/reset-password` - 重置用户密码
- `POST /api/admin/users/:id/add-free-usage` - 增加免费次数
- `POST /api/admin/users/:id/activate-subscription` - 开通订阅
- `GET /api/admin/whitelist` - 获取白名单
- `POST /api/admin/whitelist` - 添加白名单
- `DELETE /api/admin/whitelist/:id` - 删除白名单
- `GET /api/admin/orders` - 获取订单列表
- `POST /api/admin/orders/:id/confirm` - 确认订单
- `POST /api/admin/orders/:id/reject` - 拒绝订单
- `GET /api/admin/logs` - 获取使用日志
- `GET /api/admin/system-configs` - 获取系统配置
- `PUT /api/admin/system-configs` - 更新系统配置

### 视频生成（需要token）

- `POST /api/generate/video` - 生成视频
  ```json
  {
    "mode": "volcano|capcut|image2video",
    "script": "营销文案内容",
    "files": ["文件URL数组"],
    "ratio": "16:9", // 仅volcano模式
    "template": "default" // 仅capcut模式
  }
  ```
  
- `POST /api/generate/upload` - 上传文件（multipart/form-data）

### 爆款仿写（需要token）

- `POST /api/copywriter/extract` - 提取抖音视频文案
  ```json
  {
    "douyin_url": "抖音短视频链接"
  }
  ```
  
- `POST /api/copywriter/regenerate` - 重新生成文案
- `POST /api/copywriter/generate-video` - 生成仿写视频

## 系统配置说明

### 1. volcano 火山引擎配置组
- `volcano_access_key_id` - 火山引擎AccessKey ID
- `volcano_secret_access_key` - 火山引擎Secret Access Key
- `volcano_region` - 区域（默认cn-beijing）
- `vod_space_name` - VOD点播空间名称

### 2. TOS 对象存储配置组
- `tos_access_key_id` - TOS AccessKey ID
- `tos_secret_access_key` - TOS Secret Access Key
- `tos_bucket` - 存储桶名称
- `tos_region` - TOS区域

### 3. CapCut-Mate 配置组
- `capcut_mate_enabled` - 是否启用（true/false）
- `capcut_mate_api_key` - API Key（公钥）
- `capcut_mate_api_secret` - API Secret（私钥）
- `capcut_mate_api_url` - API地址

### 4. image2video 图生视频配置组
- `image2video_enabled` - 是否启用（true/false）
- `image2video_api_key` - API密钥
- `image2video_api_url` - API地址

### 5. copywriter 爆款仿写配置组
- `copywriter_enabled` - 是否启用（true/false）
- `llm_api_key` - 通义千问LLM API密钥
- `llm_api_url` - LLM API地址
- `llm_model_name` - LLM模型名称
- `puppeteer_timeout` - Puppeteer超时时间

### 6. billing 计费配置组
- `free_usage_monthly` - 每月免费次数
- `mode3_limit` - 订阅模式周期限制（天）
- `monthly_price` - 月付价格
- `quarterly_price` - 季付价格

### 7. payment 支付配置组
- `payment_qr_code` - 收款二维码URL
- `payment_method` - 支付方式
- `payment_instructions` - 支付说明

## 技术栈

**后端：**
- Node.js + Express
- MySQL
- JWT认证
- bcryptjs密码加密
- Puppeteer网页提取
- 通义千问LLM集成
- @volcengine/openapi SDK

**前端：**
- 原生HTML/CSS/JavaScript
- 响应式设计
- 拖拽上传
- 实时进度显示

## 注意事项

1. 本项目仅供学习和演示使用
2. 生产环境请使用HTTPS
3. 请妥善保管API密钥和数据库密码
4. 定期备份数据库
5. 建议启用密码复杂度要求和登录失败限制
6. 火山引擎SDK需要根据实际API版本调整

## 许可证

MIT
