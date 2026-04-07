# 🚀 Render 部署指南（推荐替代方案）

**更新时间**: 2026-04-07 18:16

---

## ✅ 为什么选择 Render

- ✅ 免费额度充足
- ✅ 支持 Node.js 后端
- ✅ 自动 HTTPS
- ✅ 部署简单
- ✅ 访问稳定

---

## 📝 部署步骤

### 步骤 1: 访问 Render

**网址**: https://render.com

**备用网址**（如果打不开）:
- https://dashboard.render.com

---

### 步骤 2: 注册/登录

1. 点击 **"Get Started for Free"**
2. 选择 **"Sign up with GitHub"**（推荐）
3. 授权 Render 访问 GitHub

---

### 步骤 3: 创建 Web Service

1. 登录后，点击 **"New +"**
2. 选择 **"Web Service"**
3. 选择你的仓库：`kliu21132-rgb/openclaw-dashboard`
4. 点击 **"Connect"**

---

### 步骤 4: 配置部署

填写以下配置：

| 字段 | 值 |
|------|-----|
| **Name** | `openclaw-dashboard` |
| **Region** | `Singapore` (新加坡，离中国近) |
| **Branch** | `main` |
| **Root Directory** | (留空) |
| **Runtime** | `Node` |
| **Build Command** | `npm install` |
| **Start Command** | `node api/server.js` |
| **Instance Type** | `Free` |

---

### 步骤 5: 添加环境变量

点击 **"Advanced"** → **"Add Environment Variable"**：

| Key | Value |
|-----|-------|
| `PORT` | `3000` |
| `NODE_ENV` | `production` |

---

### 步骤 6: 开始部署

点击 **"Create Web Service"**

等待 2-3 分钟，部署完成后你会看到：
- ✅ 绿色状态指示器
- ✅ 外网 URL：`https://openclaw-dashboard.onrender.com`

---

## 🌐 访问你的应用

部署成功后，访问：
```
https://openclaw-dashboard.onrender.com
```

测试 API：
```bash
curl https://openclaw-dashboard.onrender.com/api/status
```

---

## 💰 免费额度

Render 免费计划：
- ✅ 每月 750 小时运行时间
- ✅ 512MB RAM
- ✅ 足够个人项目使用
- ✅ 无需信用卡

---

## 📊 部署检查清单

- [ ] 访问 render.com
- [ ] GitHub 登录
- [ ] 创建 Web Service
- [ ] 选择仓库
- [ ] 配置构建命令
- [ ] 添加环境变量
- [ ] 开始部署

---

## 🔍 其他替代平台

如果 Render 也打不开，还可以尝试：

### 1. Vercel
- 网址：https://vercel.com
- 适合：前端 + Serverless

### 2. Railway
- 网址：https://railway.app
- 适合：Node.js 后端

### 3. Koyeb
- 网址：https://www.koyeb.com
- 适合：全球部署

### 4. Zeabur
- 网址：https://zeabur.com
- 适合：中文用户

---

## 📝 Render 部署配置摘要

```json
{
  "name": "openclaw-dashboard",
  "region": "singapore",
  "branch": "main",
  "buildCommand": "npm install",
  "startCommand": "node api/server.js",
  "env": {
    "PORT": "3000",
    "NODE_ENV": "production"
  }
}
```

---

**下一步**: 访问 https://render.com 开始部署！
