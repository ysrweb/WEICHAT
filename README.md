# 微聊 - 个人动态网页聊天应用

一个基于 Node.js + Express + Socket.IO 的实时聊天应用，支持用户注册、登录和实时聊天功能。

## 功能特性

- ✅ 用户注册和登录
- ✅ 实时聊天（WebSocket）
- ✅ 选择已注册用户进行聊天
- ✅ 聊天记录持久化存储
- ✅ 现代化UI设计

## 技术栈

- **后端**: Node.js + Express + Socket.IO
- **前端**: HTML + CSS + JavaScript
- **数据存储**: JSON文件（users.json, messages.json）
- **密码加密**: bcrypt

## 安装和运行

### 1. 安装依赖

```bash
   cd /Users/domi/Desktop/微聊
   npm install
```

### 2. 启动服务器

```bash
    npm start
```

服务器将在 `http://localhost:3001` 启动

### 3. 访问应用

在浏览器中打开 `http://localhost:3001`

## 使用说明

1. **注册账号**: 在登录页面点击"注册"标签，输入用户名和密码完成注册
2. **登录**: 使用注册的用户名和密码登录
3. **开始聊天**: 登录后，从左侧用户列表中选择一个用户开始聊天
4. **发送消息**: 在输入框中输入消息，点击"发送"按钮或按Enter键发送

## 文件结构

```
微聊/
├── server.js          # 后端服务器主文件
├── package.json       # 项目依赖配置
├── users.json         # 用户数据存储（自动生成）
├── messages.json      # 消息数据存储（自动生成）
├── public/            # 前端静态文件
│   ├── index.html     # 登录/注册页面
│   ├── chat.html      # 聊天页面
│   ├── style.css      # 样式文件
│   ├── login.js       # 登录/注册逻辑
│   └── chat.js        # 聊天功能逻辑
└── README.md          # 项目说明文档
```

## API接口

### POST /api/register
注册新用户
- 请求体: `{ username: string, password: string }`
- 响应: `{ success: boolean, message: string }`

### POST /api/login
用户登录
- 请求体: `{ username: string, password: string }`
- 响应: `{ success: boolean, message: string, user: { id, username } }`

### GET /api/users
获取所有用户列表
- 响应: `{ success: boolean, users: Array }`

### GET /api/messages/:userId/:targetId
获取两个用户之间的聊天记录
- 响应: `{ success: boolean, messages: Array }`

## WebSocket事件

### 客户端发送
- `login`: 用户登录
- `sendMessage`: 发送消息

### 服务器推送
- `receiveMessage`: 接收新消息
- `messageSent`: 消息发送确认
- `onlineUsers`: 在线用户列表更新

## 注意事项

- 用户数据存储在 `users.json` 文件中
- 消息数据存储在 `messages.json` 文件中
- 密码使用 bcrypt 进行加密存储
- 使用 sessionStorage 保存当前登录用户信息

## 开发说明

本项目使用文件存储作为数据持久化方案，适合小型应用和个人项目。如需扩展，可以考虑：
- 使用数据库（如 MongoDB、MySQL）替代文件存储
- 添加消息已读/未读状态
- 添加文件传输功能
- 添加群聊功能
