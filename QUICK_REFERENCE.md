# Book 项目快速参考手册

## 一、快速启动指南

### 1.1 环境准备
```bash
# 安装 HBuilderX
# 下载地址: https://www.dcloud.io/hbuilderx.html

# 安装依赖（如果有 package.json）
npm install
# 或
yarn install
```

### 1.2 配置修改
编辑 `common/config.js`:
```javascript
// 修改为你的服务器地址
export const SocketUrl = 'ws://your-server:8202'
export const BaseUrl = 'http://your-server'
```

### 1.3 运行项目
```bash
# H5 开发
HBuilderX: 运行 → 运行到浏览器 → Chrome

# APP 开发
HBuilderX: 运行 → 运行到手机或模拟器

# 微信小程序
HBuilderX: 运行 → 运行到小程序模拟器 → 微信开发者工具
```

### 1.4 快速测试账号
登录页面使用用户名密码登录，具体账号需要在后台注册。

---

## 二、核心 API 速查

### 2.1 WebSocket 消息类型

#### 发送消息（客户端 → 服务器）
```javascript
{
  module: 'ChatNewService',  // 固定模块名
  action: 'xxx',             // 操作类型，见下表
  data: { ... }              // 数据
}
```

| Action 类型 | 说明 | 数据结构 |
|------------|------|---------|
| `onOpen` | 登录聊天服务器 | `{ user_info, token, exp }` |
| `sendPrivate` | 发送私聊消息 | `{ receive_id, content, type }` |
| `getPrivateList` | 获取私聊历史 | `{ receive_id }` |
| `requestRelation` | 请求添加好友 | `{ receive_id, message }` |
| `manageRelation` | 处理好友请求 | `{ send_id, handle: 'agree/refuse' }` |
| `getRelation` | 获取好友列表 | `{}` |
| `getUserList` | 获取在线用户 | `{}` |

#### 接收消息（服务器 → 客户端）
```javascript
{
  type: 'xxx',  // 消息类型，见下表
  ...data       // 其他数据
}
```

| Type 类型 | 说明 | 处理方法 |
|----------|------|---------|
| `receiveChatOnOpen` | 用户上线广播 | 记录在线用户 |
| `receiveChatOnLine` | 当前用户上线成功 | 设置 isOnline=true |
| `receiveChatOffLine` | 当前用户下线 | 设置 isOnline=false |
| `receiveChatUserList` | 在线用户列表 | 更新 userListObject |
| `receiveChatPrivate` | 收到私聊消息 | 添加到消息列表 |
| `receiveChatPrivateList` | 私聊历史记录 | 刷新消息列表 |
| `receiveRequestRelation` | 收到好友请求 | 添加到请求列表 |
| `receiveRequestRelationList` | 好友请求列表 | 刷新请求列表 |
| `receiveManageRelation` | 好友请求处理结果 | 更新好友列表 |
| `receiveGetRelation` | 好友列表 | 更新 relationList |
| `receiveErrorMessage` | 错误消息 | 记录到日志 |

### 2.2 HTTP API 端点

| API | 方法 | 说明 | 参数 |
|-----|------|------|------|
| `/index/Chat/chatWebUser` | POST | 用户登录 | `username, password` |
| `/index/Chat/register` | POST | 用户注册 | `username, password, nickname` |
| `/index/Chat/checkUserName` | POST | 检查用户名 | `username` |
| `/index/Chat/updataUserInfo` | POST | 更新用户信息 | `token, nickname, figureurl, ...` |
| `/index/Chat/uploadFile` | POST | 文件上传 | `file` (multipart) |
| `/index/Chat/buildChatRoom` | POST | 创建群聊 | `room_name, members` |
| `/index/Chat/getChatRooms` | POST | 获取群聊列表 | `token` |
| `/index/chat/chatMiniProgramUser` | GET | 小程序登录 | `code` |

### 2.3 Vuex Store API

#### Chat 模块
```javascript
// State
this.$store.state.chat.isOnline           // 是否在线
this.$store.state.chat.isSocketOpen       // WebSocket 连接状态
this.$store.state.chat.user_info          // 当前用户信息
this.$store.state.chat.token              // 用户 Token
this.$store.state.chat.privateMassagerObject // 私聊消息对象
this.$store.state.chat.relationList       // 好友列表

// Mutations
this.$store.commit('setChatUserInfo', userInfo)
this.$store.commit('setToken', token)
this.$store.commit('changeSocket', true/false)
this.$store.commit('changPrivateiUser', { id, nickname, figureurl })
this.$store.commit('cancelMassagerTips', userId)
```

#### App 模块
```javascript
// State
this.$store.state.app.bottomNavList       // 底部导航配置
this.$store.state.app.bottomNavCurrent    // 当前导航索引
this.$store.state.app.chatRecord          // 聊天记录缓存

// Mutations
this.$store.commit('setBottomNavCurrent', index)
this.$store.commit('setChatRecord', data)
```

---

## 三、常用代码片段

### 3.1 发送文本消息
```javascript
// 在混入了 chat_send 的组件中
this.sendText('你好，这是一条消息')
```

### 3.2 发送图片消息
```javascript
// 选择图片并发送
this.getImage().then(() => {
  // 自动发送，无需手动调用
})

// 或手动调用
this.sendImage('http://example.com/image.jpg')
```

### 3.3 进入私聊
```javascript
// 跳转到聊天页面
this.goChat({
  id: 123,
  nickname: '张三',
  figureurl: 'http://example.com/avatar.jpg'
})
```

### 3.4 添加好友
```javascript
// 发送好友请求
this.sendSocketMessage({
  action: 'requestRelation',
  data: {
    receive_id: 123,
    message: '你好，我想加你为好友'
  }
})
```

### 3.5 处理好友请求
```javascript
// 同意好友请求
this.sendSocketMessage({
  action: 'manageRelation',
  data: {
    send_id: 123,      // 请求者ID
    handle: 'agree'    // 'agree' 或 'refuse'
  }
})
```

### 3.6 获取好友列表
```javascript
// 请求好友列表
this.sendSocketMessage({
  action: 'getRelation',
  data: {}
})

// 监听好友列表更新
computed: {
  relationList() {
    return this.$store.state.chat.relationList
  }
}
```

### 3.7 上传文件
```javascript
// 通用文件上传
this.uploadFile(filePath).then(res => {
  let url = res.data.data.url
  console.log('上传成功:', url)
})
```

### 3.8 录音和发送语音
```javascript
// 开始录音（touchstart）
this.voiceBegin()

// 结束录音并发送（touchend）
this.voiceEnd()

// 取消录音（touchcancel）
this.voiceCancel()
```

### 3.9 播放语音
```javascript
// 在模板中
<view @click="playVoice(row)">
  <text>语音消息 {{ row.voice_length }}秒</text>
</view>

// 在 chat_voice 混入中已实现
```

### 3.10 监听 WebSocket 连接状态
```javascript
computed: {
  isSocketOpen() {
    return this.$store.state.chat.isSocketOpen
  }
},
watch: {
  isSocketOpen(value) {
    if (value) {
      console.log('WebSocket 已连接')
      // 执行需要连接的操作
    } else {
      console.log('WebSocket 已断开')
    }
  }
}
```

---

## 四、Mixin 使用指南

### 4.1 app_init_chat.js
**用途**: 全局 WebSocket 管理（App.vue 中使用）

**提供功能**:
- WebSocket 连接和心跳
- 消息接收和分发
- 错误日志记录

**不需要在页面中引入**，已在 App.vue 全局引入。

### 4.2 chat_init.js
**用途**: 聊天页面初始化

**使用方法**:
```javascript
import chatInit from '@/common/mixins/chat/chat_init.js'

export default {
  mixins: [chatInit],
  methods: {
    // 可选：页面初始化完成后执行
    pageInit() {
      console.log('页面已初始化，可以加载数据')
      // 例如：加载聊天历史
      this.sendSocketMessage({
        action: 'getPrivateList',
        data: { receive_id: this.private_id }
      })
    }
  }
}
```

**提供方法**:
- `initUserInfo()`: 初始化用户信息
- `loginChat()`: 登录聊天服务器
- `sendSocketMessage(str)`: 发送 WebSocket 消息

**提供计算属性**:
- `isSocketOpen`: WebSocket 连接状态
- `ischatOnline`: 是否在线
- `user_info`: 当前用户信息
- `token`: 用户 Token

### 4.3 chat_send.js
**用途**: 消息发送功能

**使用方法**:
```javascript
import chatSend from '@/common/mixins/chat/chat_send.js'

export default {
  mixins: [chatSend],
  // 自动获得消息发送相关方法
}
```

**提供方法**:
- `goChat(user)`: 进入私聊
- `sendText(text)`: 发送文本消息
- `getImage()`: 选择并发送图片
- `sendImage(url)`: 发送图片消息
- `uploadFile(filePath)`: 上传文件

**依赖**: 需要同时混入 `chat_init.js`

### 4.4 chat_voice.js
**用途**: 语音消息功能

**使用方法**:
```javascript
import chatVoice from '@/common/mixins/chat/chat_voice.js'

export default {
  mixins: [chatVoice],
  // 在模板中绑定事件
}
```

**模板示例**:
```html
<view 
  class="voice-btn"
  @touchstart="voiceBegin" 
  @touchend="voiceEnd" 
  @touchcancel="voiceCancel">
  按住说话
</view>
```

**提供方法**:
- `voiceBegin()`: 开始录音
- `voiceIng(e)`: 录音进行中（监听手势）
- `voiceEnd()`: 结束录音并发送
- `voiceCancel()`: 取消录音
- `playVoice(row)`: 播放语音

**依赖**: 需要同时混入 `chat_init.js` 和 `chat_send.js`

### 4.5 bottom-nav.js
**用途**: 底部导航栏逻辑

**使用方法**:
```javascript
import bottomNav from '@/common/mixins/bottom-nav.js'

export default {
  mixins: [bottomNav],
  // 自动获得导航栏配置和方法
}
```

**提供计算属性**:
- `bottomNavList`: 导航栏配置
- `bottomNavCurrent`: 当前导航索引

**提供方法**:
- `changeNav(index)`: 切换导航

---

## 五、组件使用指南

### 5.1 bottom-nav（底部导航栏）
```html
<bottom-nav :list='bottomNavList' @on-click='changeNav'></bottom-nav>
```

**Props**:
- `list`: 导航配置数组（来自 Vuex）

**Events**:
- `on-click`: 点击导航时触发，参数为索引

### 5.2 chat-message（消息渲染器）
```html
<chat-message :row="messageObject"></chat-message>
```

**Props**:
- `row`: 消息对象
  ```javascript
  {
    send_id: 1,
    receive_id: 2,
    content: '消息内容',
    type: 'text|image|voice',  // 消息类型
    voice_length: 10,          // 语音时长（秒）
    time: '12:30'
  }
  ```

**支持类型**:
- `text`: 文本消息（支持表情）
- `image`: 图片消息
- `voice`: 语音消息

### 5.3 fa-icon（图标组件）
```html
<fa-icon type="home" size="24"></fa-icon>
```

**Props**:
- `type`: 图标类型（FontAwesome 图标名）
- `size`: 图标大小（数字，单位 px）

**常用图标**:
- `home`: 首页
- `user`: 用户
- `comment`: 消息
- `microphone`: 麦克风
- `image`: 图片
- `smile-o`: 表情

### 5.4 uni-popup（弹出层）
```html
<uni-popup ref="popup" type="bottom">
  <view>弹出层内容</view>
</uni-popup>

<!-- 打开弹出层 -->
<button @click="$refs.popup.open()">打开</button>
```

**Props**:
- `type`: 弹出类型（`center`, `bottom`, `top`）

**Methods**:
- `open()`: 打开弹出层
- `close()`: 关闭弹出层

---

## 六、平台条件编译

### 6.1 条件编译语法
```javascript
// #ifdef 平台名
// 只在指定平台编译的代码
// #endif

// #ifndef 平台名
// 除了指定平台外都编译的代码
// #endif
```

### 6.2 平台名称对照表
| 平台名 | 说明 |
|--------|------|
| `APP-PLUS` | App（iOS、Android） |
| `H5` | H5 |
| `MP-WEIXIN` | 微信小程序 |
| `MP-ALIPAY` | 支付宝小程序 |
| `MP-BAIDU` | 百度小程序 |
| `MP-TOUTIAO` | 头条小程序 |
| `MP` | 所有小程序 |

### 6.3 常见用法示例

#### 只在 APP 端执行
```javascript
// #ifdef APP-PLUS
let clientId = plus.push.getClientInfo().clientid
// #endif
```

#### 只在 H5 端执行
```javascript
// #ifdef H5
import Idb from '@/common/Idb.js'
// #endif
```

#### 除了 H5 外都执行
```javascript
// #ifndef H5
uni.getRecorderManager().start()
// #endif
```

#### 模板中使用
```html
<!-- #ifdef APP-PLUS -->
<view>只在APP显示</view>
<!-- #endif -->

<!-- #ifdef H5 -->
<view>只在H5显示</view>
<!-- #endif -->
```

---

## 七、调试技巧

### 7.1 查看 Vuex 状态
```javascript
// 在任意方法中
console.log('当前用户:', this.$store.state.chat.user_info)
console.log('在线状态:', this.$store.state.chat.isOnline)
console.log('消息列表:', this.$store.state.chat.privateMassagerObject)
```

### 7.2 查看 WebSocket 消息
在 `app_init_chat.js` 的 `uni.onSocketMessage` 中已有日志：
```javascript
console.log('聊天室收到消息《《《《', obj)
```

浏览器控制台会显示所有收到的消息。

### 7.3 查看本地存储
```javascript
// 获取用户信息
uni.getStorage({
  key: 'chat_user_info',
  success: (res) => {
    console.log('本地用户信息:', res.data)
  }
})

// 清除本地存储（测试用）
uni.removeStorage({ key: 'chat_user_info' })
```

### 7.4 H5 端查看 IndexedDB
1. 打开 Chrome DevTools
2. Application → IndexedDB
3. 查看 `chat_db` 数据库
4. 展开 `chat_record` 和 `err` 表

### 7.5 测试 WebSocket 连接
```javascript
// 在控制台手动发送消息
uni.sendSocketMessage({
  data: JSON.stringify({
    module: 'ChatNewService',
    action: 'getUserList',
    data: {}
  })
})
```

---

## 八、常见问题 FAQ

### 8.1 WebSocket 连接失败
**症状**: 无法连接到聊天服务器

**解决方法**:
1. 检查 `common/config.js` 中的 `SocketUrl` 是否正确
2. 确认服务器 WebSocket 服务已启动
3. 检查网络连接
4. 查看控制台错误信息

### 8.2 消息发送失败
**症状**: 消息发送后没有反应

**解决方法**:
1. 确认 WebSocket 已连接（`isSocketOpen === true`）
2. 确认已登录聊天服务器（`isOnline === true`）
3. 检查消息格式是否正确
4. 查看控制台错误信息

### 8.3 Token 过期
**症状**: 登录后一段时间无法操作

**解决方法**:
- Token 续期功能待完善
- 当前解决方案：重新登录

### 8.4 图片上传失败
**症状**: 选择图片后上传失败

**解决方法**:
1. 检查图片大小（限制 100KB）
2. 确认 `BaseUrl` 和 `UploadFile` 配置正确
3. 检查服务器上传接口是否正常
4. 查看网络请求响应

### 8.5 语音功能不可用
**症状**: 录音按钮无反应

**解决方法**:
1. H5 端不支持录音，使用简化布局
2. APP 端检查录音权限
3. 小程序端检查授权

### 8.6 好友列表不更新
**症状**: 同意好友请求后，列表没有刷新

**解决方法**:
1. 等待 WebSocket 推送（通常很快）
2. 手动刷新：调用 `getRelation` 接口
3. 检查 Vuex 状态是否正确更新

### 8.7 聊天记录丢失
**症状**: 刷新页面后聊天记录消失

**解决方法**:
- H5 端：检查 IndexedDB 是否正常
- 其他平台：需要从服务器重新加载历史记录
- 调用 `getPrivateList` 接口加载历史

---

## 九、性能优化建议

### 9.1 消息列表优化
```javascript
// 避免一次加载过多消息
// 使用分页加载
loadMoreMessages() {
  this.sendSocketMessage({
    action: 'getPrivateList',
    data: {
      receive_id: this.private_id,
      offset: this.messageList.length,
      limit: 20
    }
  })
}
```

### 9.2 图片懒加载
```html
<!-- 使用 uni-app 的 lazy-load -->
<image :src="imgUrl" lazy-load="true"></image>
```

### 9.3 避免频繁更新
```javascript
// 使用防抖处理输入
import { debounce } from '@/common/utils.js'

data() {
  return {
    textMsg: '',
    debouncedUpdate: null
  }
},
created() {
  this.debouncedUpdate = debounce(() => {
    // 更新操作
  }, 300)
}
```

### 9.4 清理无用数据
```javascript
// 定期清理过期的聊天记录（IndexedDB）
clearExpiredRecords() {
  const expiredTime = Date.now() - 30 * 24 * 60 * 60 * 1000 // 30天前
  // 删除过期记录
}
```

---

## 十、扩展开发指南

### 10.1 添加新的消息类型
1. 定义消息类型（如 `video`）
2. 在 `chat-message.vue` 添加渲染逻辑
3. 在 `chat_send.js` 添加发送方法
4. 服务器端添加相应处理

### 10.2 添加新的页面
1. 在 `pages/` 下创建目录和 `.vue` 文件
2. 在 `pages.json` 注册页面路由
3. 根据需要混入相应的 Mixin

### 10.3 集成到现有项目
1. 复制 `common/mixins/chat/` 目录
2. 复制 `store/module/chat.js`
3. 复制 `components/chat-message/` 和 `components/fa-icon/`
4. 在 App.vue 引入 `app_init_chat` 混入
5. 修改配置文件适配你的服务器

### 10.4 自定义主题
编辑 `static/css/style.scss`:
```scss
// 修改主色调
$primary-color: #aedcae;
$text-color: #333;
$bg-color: #f8f8f8;

// 应用到组件
.my-component {
  background-color: $primary-color;
}
```

---

## 十一、安全注意事项

### 11.1 Token 安全
- 不要在 URL 中传递 Token
- 定期更新 Token（待实现）
- 使用 HTTPS/WSS 传输

### 11.2 输入验证
- 防止 XSS 攻击：对用户输入进行转义
- 限制消息长度
- 过滤敏感词

### 11.3 权限控制
- 验证好友关系后才能聊天
- 文件上传需要鉴权
- 敏感操作需要二次验证

---

## 十二、资源链接

### 官方文档
- **uni-app 文档**: https://uniapp.dcloud.io/
- **Vue 2 文档**: https://v2.cn.vuejs.org/
- **Vuex 文档**: https://v3.vuex.vuejs.org/zh/

### 相关技术
- **Workerman**: http://doc.workerman.net/
- **WebSocket**: https://developer.mozilla.org/zh-CN/docs/Web/API/WebSocket
- **IndexedDB**: https://developer.mozilla.org/zh-CN/docs/Web/API/IndexedDB_API

### 工具
- **HBuilderX**: https://www.dcloud.io/hbuilderx.html
- **微信开发者工具**: https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html

---

## 十三、版本更新记录

参考项目根目录的 `UpdateLog.md` 文件，记录了详细的更新历史。

**最新更新 (1018)**:
- 重新规划目录和文件
- 分离混入文件功能
- 完成好友列表自动更新

**重要更新**:
- 1014: 多端消息同步
- 1012: 用户信息修改
- 1008: 消息列表优化
- 1004: 好友功能完成
- 0913: 表情包完成
- 0912: 语音和图片功能

---

## 附录：配置文件完整说明

### common/config.js
```javascript
// WebSocket 配置
export const SocketUrl = 'ws://服务器IP:端口'
export const SocketModul = 'ChatNewService'  // 服务模块名

// HTTP API 配置
export const BaseUrl = 'http://服务器IP'
export const ModuleUrl = '/'                 // 应用路径

// API 端点（自动拼接 BaseUrl + ModuleUrl）
export const MpWeiXinAuth = BaseUrl+ModuleUrl+'index/chat/chatMiniProgramUser?id=2'
export const AdminUserLogin = BaseUrl+ModuleUrl+'index/Chat/chatWebUser'
export const AdminUserRegister = BaseUrl+ModuleUrl+'index/Chat/register'
export const CheckUserName = BaseUrl+ModuleUrl+'index/Chat/checkUserName'
export const updataUserInfo = BaseUrl+ModuleUrl+'index/Chat/updataUserInfo'
export const UploadFile = BaseUrl+ModuleUrl+'index/Chat/uploadFile'
export const BuildChatRoom = BaseUrl+ModuleUrl+'index/Chat/buildChatRoom'
export const GetChatRooms = BaseUrl+ModuleUrl+'index/Chat/getChatRooms'
```

---

**说明**: 本快速参考手册涵盖了项目的核心 API、常用代码片段、调试技巧和常见问题，适合开发者快速查阅和使用。
