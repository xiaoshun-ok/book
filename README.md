# 顺小站 - uni-app 社交聊天应用

> 一个基于 uni-app 的跨平台即时通讯和社交内容应用

## 📖 项目文档

本项目提供了完整的分析文档，帮助您快速理解和使用：

- **[PROJECT_ANALYSIS.md](./PROJECT_ANALYSIS.md)** - 📋 项目完整分析报告
  - 技术栈和框架详解
  - 目录结构说明
  - 核心功能和业务逻辑
  - 主要代码文件解析
  - 整体架构设计

- **[ARCHITECTURE_DIAGRAM.md](./ARCHITECTURE_DIAGRAM.md)** - 🏗️ 架构图和流程图
  - 整体架构图
  - WebSocket 消息流程
  - 用户认证流程
  - 好友添加流程
  - 数据存储结构

- **[QUICK_REFERENCE.md](./QUICK_REFERENCE.md)** - ⚡ 快速参考手册
  - 快速启动指南
  - 核心 API 速查
  - 常用代码片段
  - 调试技巧
  - 常见问题 FAQ

## ✨ 核心功能

- 💬 **实时聊天** - 基于 WebSocket 的私聊和群聊
- 👥 **好友系统** - 添加好友、好友请求管理
- 🎤 **语音消息** - 录音、发送、播放语音
- 📷 **图片分享** - 选择、压缩、发送图片
- 📱 **内容动态** - Soul 风格的社交内容流
- 💾 **离线存储** - IndexedDB 本地聊天记录（H5/APP）
- 🔐 **用户认证** - 登录、注册、密码找回
- 👤 **个人中心** - 用户信息修改、头像上传

## 🚀 快速开始

### 环境要求
- HBuilderX（推荐最新版本）
- Node.js（可选，如有 npm 依赖）

### 安装运行

1. **克隆项目**
```bash
git clone [repository-url]
cd book
```

2. **配置服务器地址**

编辑 `common/config.js`：
```javascript
export const SocketUrl = 'ws://your-server:8202'
export const BaseUrl = 'http://your-server'
```

3. **运行项目**

使用 HBuilderX 打开项目：
- **H5**: 运行 → 运行到浏览器 → Chrome
- **APP**: 运行 → 运行到手机或模拟器
- **小程序**: 运行 → 运行到小程序模拟器

## 📦 技术栈

- **前端框架**: uni-app (Vue 2)
- **状态管理**: Vuex
- **实时通信**: WebSocket
- **本地存储**: IndexedDB (H5/APP)
- **跨平台**: APP / H5 / 微信小程序 / 支付宝小程序 / 百度小程序 / 头条小程序

## 📁 项目结构

```
project/
├── common/           # 公共资源（配置、混入、工具）
├── components/       # 组件库
├── pages/           # 页面文件
├── store/           # Vuex 状态管理
├── static/          # 静态资源
├── App.vue          # 应用入口
├── main.js          # 应用启动脚本
└── pages.json       # 页面路由配置
```

详细结构请查看 [PROJECT_ANALYSIS.md](./PROJECT_ANALYSIS.md)

## 🔧 核心模块

### WebSocket 通信
- 连接管理和心跳机制
- 消息接收和分发
- 断线自动重连

### 混入架构（Mixin）
- `app_init_chat.js` - 全局 WebSocket 管理
- `chat_init.js` - 聊天初始化
- `chat_send.js` - 消息发送
- `chat_voice.js` - 语音消息
- `chat_record.js` - 聊天记录

### Vuex Store
- `chat` 模块 - 聊天状态管理
- `app` 模块 - 应用状态管理

## 📝 API 示例

### 发送文本消息
```javascript
this.sendText('你好，这是一条消息')
```

### 进入私聊
```javascript
this.goChat({
  id: 123,
  nickname: '张三',
  figureurl: 'http://example.com/avatar.jpg'
})
```

### 添加好友
```javascript
this.sendSocketMessage({
  action: 'requestRelation',
  data: {
    receive_id: 123,
    message: '你好，我想加你为好友'
  }
})
```

更多示例请查看 [QUICK_REFERENCE.md](./QUICK_REFERENCE.md)

## 🎯 适用场景

- ✅ 社交应用
- ✅ 即时通讯应用
- ✅ 商城客服系统
- ✅ 企业内部沟通工具
- ✅ 在线教育平台

## 🔄 更新日志

详见 [UpdateLog.md](./UpdateLog.md)

**最新更新 (1018)**:
- 重新规划目录和文件
- 分离混入文件功能
- 完成好友列表自动更新

## 📚 学习资源

- [uni-app 官方文档](https://uniapp.dcloud.io/)
- [Vue 2 文档](https://v2.cn.vuejs.org/)
- [Vuex 文档](https://v3.vuex.vuejs.org/zh/)
- [Workerman 文档](http://doc.workerman.net/)

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

本项目遵循相关开源协议。

## 🙏 致谢

感谢所有贡献者和使用者的支持！

---

**提示**: 建议先阅读 [PROJECT_ANALYSIS.md](./PROJECT_ANALYSIS.md) 了解项目全貌，再通过 [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) 进行实际开发。
