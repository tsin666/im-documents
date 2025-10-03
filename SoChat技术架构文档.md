# SoChat 技术架构文档 v3.3

## 文档信息
- **版本**: v3.3
- **更新时间**: 2025年10月
- **状态**: 技术架构设计完成，可直接用于开发实施
- **维护者**: SoChat开发团队

---

## 1. 架构设计

### 1.1 整体架构图

```mermaid
graph TD
    A[客户端层] --> B[API网关层]
    B --> C[微服务层]
    C --> D[数据层]
    C --> E[缓存层]
    C --> F[消息队列层]

    subgraph "客户端层"
        A1[App端 - Tauri+Vue3]
        A2[Admin端 - Vue3]
        A3[Web端 - Vue3]
    end

    subgraph "API网关层"
        B1[Nginx网关]
        B2[Gateway验证]
        B3[负载均衡]
        B4[SSL终端]
    end

    subgraph "微服务层"
        C1[用户服务 - Node.js]
        C2[消息服务 - Node.js ✅]
        C3[群组服务 - Node.js]
        C4[文件服务 - Node.js]
        C5[通知服务 - Node.js]
        C6[管理服务 - Node.js]
    end

    subgraph "数据层"
        D1[(MongoDB - 统一数据库)]
        D2[(文件存储 - MinIO)]
    end

    subgraph "缓存层"
        E1[Redis - 会话缓存]
        E2[Redis - 消息缓存]
    end

    subgraph "消息队列层"
        F1[WebSocket服务]
        F2[消息推送队列]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B1
    B1 --> B2
    B2 --> C1
    B2 --> C2
    B2 --> C3
    B2 --> C4
    B2 --> C5
    B2 --> C6
    C1 --> D1
    C2 --> D1
    C3 --> D1
    C4 --> D2
    C1 --> E1
    C2 --> E2
    C2 --> F1
    C5 --> F2
```

### 1.2 开发状态说明

**已完成模块** ✅
- 消息服务核心功能（conversationController.js）
- Gateway安全验证机制
- 统一响应格式和错误处理
- WebSocket实时通信基础架构

**开发中模块** 🚧
- 用户服务（用户管理、认证授权）
- 群组服务（群组管理、权限控制）
- 文件服务（文件上传、存储管理）

**规划中模块** 📋
- 通知服务（推送通知、邮件通知）
- 管理服务（系统管理、数据统计）
- 前端应用（App端、Admin端、Web端）

---

## 2. 技术描述

### 2.1 前端技术栈

**App端（桌面应用）**
- **框架**: Tauri + Vue 3 + TypeScript
- **UI库**: Element Plus / Ant Design Vue
- **状态管理**: Pinia
- **路由**: Vue Router 4
- **构建工具**: Vite
- **样式**: Tailwind CSS / SCSS

**Admin端（管理后台）**
- **框架**: Vue 3 + TypeScript
- **UI库**: Element Plus
- **状态管理**: Pinia
- **路由**: Vue Router 4
- **构建工具**: Vite
- **图表**: ECharts

**Web端（浏览器版本）**
- **框架**: Vue 3 + TypeScript
- **UI库**: Element Plus
- **PWA**: 支持离线使用
- **响应式**: 移动端适配

### 2.2 后端技术栈

**微服务架构**
- **运行时**: Node.js 18+
- **框架**: Express.js
- **语言**: JavaScript (ES6+)
- **API网关**: Nginx + 自定义Gateway验证
- **认证**: JWT + 自定义中间件

**数据存储**
- **主数据库**: MongoDB 6.0+
- **缓存**: Redis 7.0+
- **文件存储**: MinIO (S3兼容)
- **消息队列**: WebSocket + Redis Pub/Sub

**开发工具**
- **包管理**: npm/yarn
- **代码规范**: ESLint + Prettier
- **测试**: Jest + Supertest
- **文档**: JSDoc
- **容器化**: Docker + Docker Compose

---

## 3. 路由定义

### 3.1 前端路由规划

**App端路由**
| 路由 | 页面 | 功能描述 |
|------|------|----------|
| `/` | 主页 | 聊天列表、最近对话 |
| `/chat/:id` | 聊天页面 | 具体对话界面 |
| `/contacts` | 联系人 | 好友列表、群组列表 |
| `/profile` | 个人资料 | 用户信息、设置 |
| `/settings` | 系统设置 | 应用配置、主题设置 |

**Admin端路由**
| 路由 | 页面 | 功能描述 |
|------|------|----------|
| `/dashboard` | 仪表板 | 系统概览、数据统计 |
| `/users` | 用户管理 | 用户列表、权限管理 |
| `/groups` | 群组管理 | 群组列表、群组设置 |
| `/messages` | 消息管理 | 消息监控、内容审核 |
| `/system` | 系统管理 | 系统配置、日志查看 |

### 3.2 后端API路由

**消息服务路由** ✅
| 路由 | 方法 | 功能描述 |
|------|------|----------|
| `/api/conversations` | GET | 获取对话列表 |
| `/api/conversations/:id` | GET | 获取对话详情 |
| `/api/conversations/private` | POST | 创建私聊 |
| `/api/conversations/group` | POST | 创建群聊 |
| `/api/conversations/:id/members` | GET/POST/DELETE | 管理群成员 |
| `/api/conversations/:id/messages` | GET | 获取消息历史 |
| `/api/conversations/:id/read` | POST | 标记已读 |
| `/api/conversations/:id/pin` | POST | 置顶对话 |
| `/api/conversations/:id/mute` | POST | 静音对话 |

---

## 4. 微服务实现状态

### 4.1 消息服务 ✅ (已完成)

**conversationController.js 核心功能**

已实现15个核心接口：

1. **getConversations** - 获取对话列表（支持分页、筛选）
2. **getConversationById** - 获取对话详情
3. **createPrivateConversation** - 创建私聊
4. **createGroupConversation** - 创建群聊
5. **updateConversation** - 更新对话信息
6. **deleteConversation** - 删除对话
7. **getConversationMembers** - 获取群成员列表
8. **addParticipant** - 添加群成员
9. **removeParticipant** - 移除群成员
10. **leaveConversation** - 退出群聊
11. **clearMessages** - 清空消息记录
12. **pinConversation** - 置顶对话
13. **muteConversation** - 静音对话
14. **getUnreadCount** - 获取未读数量
15. **markAsRead** - 标记已读

**技术亮点**：
- ✅ Gateway安全验证集成
- ✅ JWT身份认证
- ✅ WebSocket实时通知
- ✅ 统一响应格式
- ✅ 完善的错误处理
- ✅ 详细的操作日志
- ✅ 权限控制机制

**代码示例**：
```javascript
// conversationController.js 核心方法示例
const conversationController = {
  // 获取对话列表
  async getConversations(req, res) {
    try {
      const { page = 1, limit = 20, type } = req.query;
      const userId = req.user.id;
      
      const query = {
        participants: userId,
        'participantSettings.isActive': true
      };
      
      if (type) query.type = type;
      
      const conversations = await Conversation.find(query)
        .populate('participants', 'username realName avatar status')
        .populate('lastMessage')
        .sort({ updatedAt: -1 })
        .limit(limit * 1)
        .skip((page - 1) * limit);
        
      return ResponseUtils.success(res, {
        conversations: processedConversations,
        pagination: { page, limit, total }
      });
    } catch (error) {
      logger.error('获取对话列表失败:', error);
      return ResponseUtils.error(res, '获取对话列表失败');
    }
  }
};
```

### 4.2 其他微服务状态

**用户服务** 🚧 (开发中)
- 用户注册、登录、认证
- 用户信息管理
- 好友关系管理
- 在线状态管理

**群组服务** 📋 (规划中)
- 群组创建、管理
- 群组权限控制
- 群组设置管理

**文件服务** 📋 (规划中)
- 文件上传、下载
- 图片、视频处理
- 文件存储管理

---

## 5. 安全架构

### 5.1 Gateway验证机制

**验证流程**：
```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Gateway as API网关
    participant Service as 微服务
    
    Client->>Gateway: 发送请求
    Gateway->>Gateway: 验证请求头
    Gateway->>Gateway: 添加Gateway标识
    Gateway->>Service: 转发请求
    Service->>Service: 验证Gateway来源
    Service->>Gateway: 返回响应
    Gateway->>Client: 返回结果
```

**安全特性**：
- ✅ `X-Gateway-Source` 来源验证
- ✅ `X-Gateway-Timestamp` 时间戳防重放
- ✅ 网络隔离（微服务仅接受Gateway请求）
- ✅ 统一入口控制
- ✅ 403错误处理

**配置参数**：
```javascript
// Gateway安全配置
const GATEWAY_CONFIG = {
  SECRET: process.env.GATEWAY_SECRET || 'your-gateway-secret',
  TIMESTAMP_TOLERANCE: 300, // 5分钟时间窗口
  EXCLUDED_PATHS: ['/health', '/metrics'], // 排除路径
  REQUIRED_HEADERS: ['X-Gateway-Source', 'X-Gateway-Timestamp']
};
```

### 5.2 JWT认证机制

**认证流程**：
- 用户登录获取JWT Token
- 请求携带Authorization头
- 中间件验证Token有效性
- 解析用户信息注入req.user

---

## 6. 数据模型

### 6.1 数据模型定义

```mermaid
erDiagram
    USER ||--o{ CONVERSATION_PARTICIPANT : participates
    CONVERSATION ||--o{ CONVERSATION_PARTICIPANT : has
    CONVERSATION ||--o{ MESSAGE : contains
    USER ||--o{ MESSAGE : sends
    
    USER {
        ObjectId id PK
        string username UK
        string email UK
        string password
        string realName
        string avatar
        string status
        datetime createdAt
        datetime updatedAt
    }
    
    CONVERSATION {
        ObjectId id PK
        string type
        string name
        string description
        string avatar
        ObjectId createdBy FK
        ObjectId lastMessage FK
        datetime createdAt
        datetime updatedAt
    }
    
    CONVERSATION_PARTICIPANT {
        ObjectId conversationId FK
        ObjectId userId FK
        string role
        boolean isActive
        boolean isPinned
        boolean isMuted
        datetime joinedAt
        datetime lastReadAt
    }
    
    MESSAGE {
        ObjectId id PK
        ObjectId conversationId FK
        ObjectId senderId FK
        string type
        string content
        object metadata
        boolean isDeleted
        datetime createdAt
        datetime updatedAt
    }
```

### 6.2 数据定义语言

**用户表 (users)**
```javascript
// 用户模型
const userSchema = new mongoose.Schema({
  username: {
    type: String,
    required: true,
    unique: true,
    trim: true,
    minlength: 3,
    maxlength: 20,
  },
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    trim: true,
  },
  password: {
    type: String,
    required: true,
    minlength: 8,
  },
  realName: {
    type: String,
    required: true,
    trim: true,
  },
  avatar: {
    type: String,
    default: null,
  },
  status: {
    type: String,
    enum: ['active', 'inactive', 'pending', 'suspended'],
    default: 'pending',
  },
}, schemaOptions);

// 索引
userSchema.index({ username: 1 });
userSchema.index({ email: 1 });
userSchema.index({ status: 1 });
```

**对话表 (conversations)**
```javascript
// 对话模型
const conversationSchema = new mongoose.Schema({
  type: {
    type: String,
    enum: ['private', 'group'],
    required: true,
  },
  name: {
    type: String,
    trim: true,
  },
  description: {
    type: String,
    trim: true,
  },
  avatar: {
    type: String,
    default: null,
  },
  createdBy: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true,
  },
  lastMessage: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Message',
  },
  participants: [{
    user: {
      type: mongoose.Schema.Types.ObjectId,
      ref: 'User',
      required: true,
    },
    role: {
      type: String,
      enum: ['owner', 'admin', 'member'],
      default: 'member',
    },
    isActive: {
      type: Boolean,
      default: true,
    },
    isPinned: {
      type: Boolean,
      default: false,
    },
    isMuted: {
      type: Boolean,
      default: false,
    },
    joinedAt: {
      type: Date,
      default: Date.now,
    },
    lastReadAt: {
      type: Date,
      default: Date.now,
    },
  }],
}, schemaOptions);

// 索引
conversationSchema.index({ 'participants.user': 1 });
conversationSchema.index({ type: 1 });
conversationSchema.index({ updatedAt: -1 });
```

---

## 7. 前端组件架构设计

### 7.1 组件层级结构

```mermaid
graph TD
    A[App.vue] --> B[Layout组件]
    B --> C[Header组件]
    B --> D[Sidebar组件]
    B --> E[Main组件]
    
    E --> F[ChatList组件]
    E --> G[ChatWindow组件]
    E --> H[ContactList组件]
    
    G --> I[MessageList组件]
    G --> J[MessageInput组件]
    G --> K[MessageItem组件]
    
    subgraph "基础组件层"
        L[Button组件]
        M[Input组件]
        N[Modal组件]
        O[Loading组件]
    end
    
    subgraph "业务组件层"
        F
        G
        H
        I
        J
        K
    end
    
    subgraph "布局组件层"
        B
        C
        D
        E
    end
```

### 7.2 状态管理架构

**Pinia Store结构**：
```javascript
// stores/conversation.js
export const useConversationStore = defineStore('conversation', {
  state: () => ({
    conversations: [],
    currentConversation: null,
    unreadCounts: {},
    loading: false,
  }),
  
  getters: {
    getConversationById: (state) => (id) => {
      return state.conversations.find(conv => conv.id === id);
    },
    getTotalUnreadCount: (state) => {
      return Object.values(state.unreadCounts).reduce((sum, count) => sum + count, 0);
    },
  },
  
  actions: {
    async fetchConversations() {
      this.loading = true;
      try {
        const response = await conversationAPI.getConversations();
        this.conversations = response.data.conversations;
      } catch (error) {
        console.error('获取对话列表失败:', error);
      } finally {
        this.loading = false;
      }
    },
  },
});
```

---

## 8. API规范

### 8.1 统一响应格式

**成功响应**：
```javascript
{
  "success": true,
  "data": {
    // 具体数据
  },
  "message": "操作成功",
  "timestamp": "2025-10-01T12:00:00.000Z"
}
```

**错误响应**：
```javascript
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "参数验证失败",
    "details": {
      "field": "username",
      "reason": "用户名长度必须在3-20个字符之间"
    }
  },
  "timestamp": "2025-10-01T12:00:00.000Z"
}
```

### 8.2 分页响应格式

```javascript
{
  "success": true,
  "data": {
    "items": [...], // 数据列表
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 100,
      "totalPages": 5,
      "hasNext": true,
      "hasPrev": false
    }
  }
}
```

---

## 9. 代码规范

### 9.1 JavaScript代码规范

**文件命名**：
- 控制器：`xxxController.js`
- 路由：`xxxRoutes.js`
- 模型：`xxxModel.js`
- 中间件：`xxxMiddleware.js`
- 工具类：`xxxUtils.js`

**函数命名**：
- 获取数据：`getXxx`、`fetchXxx`
- 创建数据：`createXxx`、`addXxx`
- 更新数据：`updateXxx`、`modifyXxx`
- 删除数据：`deleteXxx`、`removeXxx`

**JSDoc注释规范**：
```javascript
/**
 * 获取对话列表
 * @param {Object} req - Express请求对象
 * @param {Object} res - Express响应对象
 * @returns {Promise<Object>} 返回对话列表数据
 * @throws {Error} 当数据库查询失败时抛出错误
 */
async function getConversations(req, res) {
  // 实现代码
}
```

### 9.2 Vue组件规范

**组件命名**：
- 使用PascalCase：`ChatWindow.vue`
- 组件文件夹：`components/chat/ChatWindow.vue`

**组件结构**：
```vue
<template>
  <!-- 模板内容 -->
</template>

<script setup>
// 导入
import { ref, computed, onMounted } from 'vue';

// Props定义
const props = defineProps({
  conversationId: {
    type: String,
    required: true,
  },
});

// 响应式数据
const messages = ref([]);

// 计算属性
const unreadCount = computed(() => {
  // 计算逻辑
});

// 生命周期
onMounted(() => {
  // 初始化逻辑
});
</script>

<style scoped>
/* 样式定义 */
</style>
```

---

## 10. 部署架构

### 10.1 容器化部署

**Docker Compose配置**：
```yaml
version: '3.8'
services:
  # API网关
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - message-service
      - user-service

  # 消息服务
  message-service:
    build: ./server/services/message
    environment:
      - NODE_ENV=production
      - MONGODB_URI=mongodb://mongodb:27017/sochat
      - REDIS_URI=redis://redis:6379
    depends_on:
      - mongodb
      - redis

  # 数据库
  mongodb:
    image: mongo:6.0
    volumes:
      - mongodb_data:/data/db
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=password

  # 缓存
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  mongodb_data:
  redis_data:
```

### 10.2 生产环境配置

**环境变量**：
```bash
# 应用配置
NODE_ENV=production
PORT=3000

# 数据库配置
MONGODB_URI=mongodb://localhost:27017/sochat
REDIS_URI=redis://localhost:6379

# 安全配置
JWT_SECRET=your-jwt-secret-key
GATEWAY_SECRET=your-gateway-secret-key

# 文件存储
MINIO_ENDPOINT=localhost
MINIO_PORT=9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
```

---

## 11. 监控和日志

### 11.1 日志规范

**日志级别**：
- `ERROR`: 系统错误、异常情况
- `WARN`: 警告信息、潜在问题
- `INFO`: 一般信息、业务流程
- `DEBUG`: 调试信息、详细日志

**日志格式**：
```javascript
// 使用winston日志库
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' }),
  ],
});
```

### 11.2 性能监控

**监控指标**：
- API响应时间
- 数据库查询性能
- 内存使用情况
- CPU使用率
- 错误率统计

---

## 12. 企业级功能扩展

### 12.1 高级通信功能

**音视频通话**：
- WebRTC点对点通话
- 多人视频会议
- 屏幕共享功能
- 录音录像功能

**协作工具**：
- 在线文档编辑
- 白板协作
- 文件共享
- 任务管理

### 12.2 企业集成

**第三方集成**：
- 企业邮箱集成
- 日历系统集成
- CRM系统集成
- 单点登录(SSO)

**开放API**：
- RESTful API接口
- WebHook事件通知
- SDK开发包
- API文档和测试工具

---

## 13. 版本信息

### 13.1 技术栈版本

**前端技术栈**：
- Vue.js: 3.3+
- Tauri: 1.5+
- TypeScript: 5.0+
- Vite: 4.0+
- Element Plus: 2.4+

**后端技术栈**：
- Node.js: 18.0+
- Express.js: 4.18+
- MongoDB: 6.0+
- Redis: 7.0+
- WebSocket: ws 8.0+

### 13.2 文档更新记录

**v3.3 (2025-10-01)**：
- ✅ 完成conversationController.js实现
- ✅ 添加Gateway安全验证机制
- ✅ 更新微服务实现状态
- ✅ 完善API接口文档
- ✅ 添加代码示例和最佳实践

**v3.2 (2025-09-28)**：
- 🚧 完善前端组件架构设计
- 🚧 添加状态管理规范
- 🚧 更新部署配置

**v3.1 (2025-09-25)**：
- 📋 初始技术架构设计
- 📋 确定技术选型
- 📋 制定开发规范

---

## 结语

SoChat技术架构文档v3.3已完成，涵盖了从前端到后端的完整技术栈设计。当前消息服务的conversationController.js已完成实现，包含15个核心接口和完善的安全机制。

**下一步开发重点**：
1. 完成用户服务开发
2. 实现群组服务功能
3. 开发文件服务
4. 启动前端应用开发

本文档将持续更新，确保与实际开发进度保持同步。