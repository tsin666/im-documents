# SoChat Server端产品需求文档 v1.0

## 📑 文档目录

### 1. 项目概述
- [1.1 产品定位](#📋-项目概述)
- [1.2 产品目标](#🎯-产品目标)
- [1.3 技术指标](#技术指标)

### 2. 微服务架构设计
- [2.1 服务拆分策略](#🏗️-微服务架构设计)
- [2.2 API网关服务](#0-api网关服务-api-gateway)
- [2.3 用户认证服务](#1-用户认证服务-auth-service)
- [2.4 用户管理服务](#2-用户管理服务-user-service)
- [2.5 消息服务](#3-消息服务-message-service)
- [2.6 群组服务](#4-群组服务-group-service)
- [2.7 文件服务](#5-文件服务-file-service)
- [2.8 通知服务](#6-通知服务-notification-service)
- [2.9 实时通讯服务](#7-实时通讯服务-websocket-service)


### 3. API接口规范
- [3.1 接口设计原则](#📡-api接口规范)
- [3.2 统一响应格式](#统一响应格式)
- [3.3 错误码规范](#错误码规范)
  - [3.3.1 基础错误码](#基础错误码)
  - [3.3.2 业务错误码](#业务错误码10000-99999)

### 4. 核心API接口定义
- [4.1 用户认证API](#🔐-用户认证api)
- [4.2 消息管理API](#💬-消息管理api)
- [4.3 群组管理API](#👥-群组管理api)
- [4.4 文件管理API](#📁-文件管理api)
- [4.5 通知管理API](#🔔-通知管理api)


### 5. WebSocket实时通讯
- [5.1 连接管理](#websocket连接管理)
- [5.2 消息推送](#实时消息推送)
- [5.3 在线状态](#在线状态管理)
- [5.4 心跳机制](#心跳检测机制)

### 6. 数据库设计
- [6.1 数据库架构](#数据库架构)
- [6.2 核心数据表](#核心数据表设计)
- [6.3 索引优化](#索引优化策略)

### 7. 缓存和存储
- [7.1 Redis缓存策略](#redis缓存策略)
- [7.2 文件存储方案](#文件存储方案)
- [7.3 数据备份](#数据备份策略)

### 8. 安全和权限
- [8.1 身份认证](#身份认证机制)
- [8.2 权限控制](#权限控制系统)
- [8.3 数据加密](#数据加密方案)
- [8.4 安全防护](#安全防护措施)

### 9. 性能和监控
- [9.1 性能优化](#性能优化策略)
- [9.2 监控指标](#监控指标体系)
- [9.3 日志管理](#日志管理系统)
- [9.4 告警机制](#告警机制设计)

### 10. 部署和运维
- [10.1 部署方案](#部署方案)
- [10.2 负载均衡](#负载均衡配置)
- [10.3 自动扩缩容](#自动扩缩容)
- [10.4 灾备方案](#灾备方案设计)

### 11. 测试规范
- [11.1 单元测试](#单元测试规范)
- [11.2 集成测试](#集成测试方案)
- [11.3 压力测试](#压力测试计划)
- [11.4 安全测试](#安全测试用例)

---

## 📋 项目概述

**产品名称**: SoChat Server端 (溯言后端服务)
**产品定位**: 企业级即时通讯后端服务系统
**技术架构**: Node.js + Koa + MongoDB + Redis
**服务类型**: 微服务架构，RESTful API + WebSocket
**核心价值**: 提供稳定、高性能、可扩展的后端服务支撑

**开发状态**: 正在开发中，基础架构已搭建完成

## 🎯 产品目标

### 主要目标
1. 构建高性能的微服务架构
2. 提供完整的RESTful API接口
3. 实现实时通讯WebSocket服务
4. 确保数据安全和系统稳定性
5. 支持水平扩展和负载均衡

### 技术指标
- API响应时间 < 200ms
- WebSocket连接数 > 10000
- 数据库查询性能 < 100ms
- 系统可用性 > 99.9%
- 并发处理能力 > 1000 QPS

## 🏗️ 微服务架构设计

### 服务拆分策略

#### 0. API网关服务 (api-gateway)
**端口**: 3000  
**职责**: 请求路由、负载均衡、认证授权、监控

**核心功能**:
- 请求路由转发
- 负载均衡
- 服务发现
- 健康检查
- 熔断机制
- 统一认证
- 跨域处理
- 速率限制

#### 1. 用户认证服务 (auth-service)
**端口**: 3001  
**职责**: 用户注册、登录、权限验证、JWT管理

**核心功能**:
- 用户注册和邮箱验证
- 用户登录和密码验证
- JWT Token生成和验证
- 权限管理和角色控制
- 双因素认证(2FA)
- 密码重置和修改

**数据库表**:
- users: 用户基本信息
- user_profiles: 用户详细资料
- user_roles: 用户角色关系
- auth_tokens: 认证令牌
- login_logs: 登录日志

#### 2. 用户管理服务 (user-service)
**端口**: 3002  
**职责**: 用户信息管理、用户关系管理

**核心功能**:
- 用户信息管理
- 用户资料更新
- 用户关系管理
- 用户搜索
- 用户状态管理

**数据库表**:
- users: 用户基本信息
- user_profiles: 用户详细资料
- user_relationships: 用户关系

#### 3. 消息服务 (message-service)
**端口**: 3003  
**职责**: 消息发送、接收、存储、推送

**核心功能**:
- 消息发送和接收
- 消息持久化存储
- 消息状态管理
- 消息推送通知
- 消息搜索和查询
- 消息撤回和删除

**数据库表**:
- messages: 消息主表
- message_recipients: 消息接收者
- message_status: 消息状态
- message_attachments: 消息附件

#### 4. 群组服务 (group-service)
**端口**: 3004  
**职责**: 群组管理、成员管理、权限控制

**核心功能**:
- 群组创建和管理
- 群组成员管理
- 群组权限控制
- 群组设置管理
- 群组统计分析

**数据库表**:
- groups: 群组基本信息
- group_members: 群组成员关系
- group_settings: 群组设置
- group_invitations: 群组邀请

#### 5. 文件服务 (file-service)
**端口**: 3005  
**职责**: 文件上传、下载、存储、管理

**核心功能**:
- 文件上传和下载
- 文件存储管理
- 文件预览生成
- 文件权限控制
- 文件统计分析

**存储方案**:
- 本地文件系统存储
- 文件元数据存储在MongoDB
- Redis缓存热点文件

#### 6. 通知服务 (notification-service)
**端口**: 3006  
**职责**: 系统通知、推送通知、邮件通知

**核心功能**:
- 系统通知管理
- 推送通知发送
- 邮件通知发送
- 通知模板管理
- 通知统计分析

#### 7. 实时通讯服务 (websocket-service)
**端口**: 3007  
**职责**: WebSocket连接管理、实时消息推送

**核心功能**:
- WebSocket连接管理
- 实时消息推送
- 在线状态管理
- 心跳检测机制
- 连接负载均衡



## 📡 API接口规范

### 接口设计原则
- RESTful设计风格
- 统一的响应格式
- 完整的错误处理
- 详细的接口文档
- 版本控制管理

### 统一响应格式
```json
{
  "code": 200,
  "message": "success",
  "data": {},
  "timestamp": 1640995200000,
  "requestId": "uuid"
}
```

### 错误码规范

#### 基础错误码
- 200: 成功
- 400: 请求参数错误
- 401: 未授权
- 403: 权限不足
- 404: 资源不存在
- 500: 服务器内部错误

#### 业务错误码（10000-99999）

**用户相关错误码（10000-19999）**:
- 10001: 用户名已存在
- 10002: 邮箱已存在
- 10003: 密码强度不足
- 10004: 验证码错误
- 10005: 账户未激活
- 10006: 账户已被锁定
- 10007: 用户不存在
- 10008: 密码错误
- 10009: 登录会话已过期
- 10010: 权限不足

**消息相关错误码（20000-29999）**:
- 20001: 消息内容为空
- 20002: 消息长度超限
- 20003: 不支持的消息类型
- 20004: 消息发送失败
- 20005: 消息不存在
- 20006: 无权限访问该消息
- 20007: 消息已被撤回
- 20008: 文件上传失败
- 20009: 文件格式不支持
- 20010: 文件大小超限

**群组相关错误码（30000-39999）**:
- 30001: 群组名称已存在
- 30002: 群组不存在
- 30003: 不是群组成员
- 30004: 群组人数已满
- 30005: 无权限操作群组
- 30006: 群组已解散
- 30007: 邀请码无效
- 30008: 已是群组成员

**系统相关错误码（90000-99999）**:
- 90001: 系统维护中
- 90002: 服务暂不可用
- 90003: 请求频率过高
- 90004: 数据库连接失败
- 90005: 外部服务调用失败

#### 国际化错误信息设计

**请求头语言参数**:
- 前端在请求头中设置 `Accept-Language: zh-CN` 或 `Accept-Language: en-US`
- 或使用自定义头 `X-Language: zh` 或 `X-Language: en`

**响应格式**:
```json
{
  "code": 10001,
  "message": "用户名已存在",
  "message_en": "Username already exists",
  "data": null,
  "timestamp": 1640995200000,
  "requestId": "uuid"
}
```

**错误信息映射表**:
```javascript
const ERROR_MESSAGES = {
  // 中文错误信息
  'zh': {
    200: '操作成功',
    400: '请求参数错误',
    401: '未授权访问',
    403: '权限不足',
    404: '资源不存在',
    500: '服务器内部错误',
    10001: '用户名已存在',
    10002: '邮箱已存在',
    10003: '密码强度不足，至少8位且包含字母、数字、特殊字符',
    10004: '验证码错误或已过期',
    10005: '账户未激活，请查收激活邮件',
    10006: '账户已被锁定，请联系管理员',
    10007: '用户不存在',
    10008: '密码错误',
    10009: '登录会话已过期，请重新登录',
    10010: '权限不足，无法执行此操作',
    20001: '消息内容不能为空',
    20002: '消息长度超过限制（最大5000字符）',
    20003: '不支持的消息类型',
    20004: '消息发送失败，请重试',
    20005: '消息不存在或已被删除',
    20006: '无权限访问该消息',
    20007: '消息已被撤回',
    20008: '文件上传失败',
    20009: '不支持的文件格式',
    20010: '文件大小超过限制（最大100MB）',
    30001: '群组名称已存在',
    30002: '群组不存在',
    30003: '您不是该群组成员',
    30004: '群组人数已达上限',
    30005: '无权限操作该群组',
    30006: '群组已解散',
    30007: '邀请码无效或已过期',
    30008: '您已是该群组成员',
    90001: '系统正在维护中，请稍后再试',
    90002: '服务暂时不可用',
    90003: '请求过于频繁，请稍后再试',
    90004: '数据库连接失败',
    90005: '外部服务调用失败'
  },
  // 英文错误信息
  'en': {
    200: 'Success',
    400: 'Bad Request',
    401: 'Unauthorized',
    403: 'Forbidden',
    404: 'Not Found',
    500: 'Internal Server Error',
    10001: 'Username already exists',
    10002: 'Email already exists',
    10003: 'Password too weak, must be at least 8 characters with letters, numbers and special characters',
    10004: 'Invalid or expired verification code',
    10005: 'Account not activated, please check your email',
    10006: 'Account has been locked, please contact administrator',
    10007: 'User not found',
    10008: 'Incorrect password',
    10009: 'Login session expired, please login again',
    10010: 'Insufficient permissions',
    20001: 'Message content cannot be empty',
    20002: 'Message length exceeds limit (max 5000 characters)',
    20003: 'Unsupported message type',
    20004: 'Failed to send message, please try again',
    20005: 'Message not found or has been deleted',
    20006: 'No permission to access this message',
    20007: 'Message has been recalled',
    20008: 'File upload failed',
    20009: 'Unsupported file format',
    20010: 'File size exceeds limit (max 100MB)',
    30001: 'Group name already exists',
    30002: 'Group not found',
    30003: 'You are not a member of this group',
    30004: 'Group member limit reached',
    30005: 'No permission to operate this group',
    30006: 'Group has been disbanded',
    30007: 'Invalid or expired invitation code',
    30008: 'You are already a member of this group',
    90001: 'System is under maintenance, please try again later',
    90002: 'Service temporarily unavailable',
    90003: 'Too many requests, please try again later',
    90004: 'Database connection failed',
    90005: 'External service call failed'
  }
};
```

### 1. 用户认证服务API

#### 1.1 用户注册
```
POST /api/v1/auth/register
```

**请求参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| username | string | 是 | 用户名 |
| email | string | 是 | 邮箱地址 |
| password | string | 是 | 密码 |
| fullName | string | 是 | 真实姓名 |
| departmentId | string | 否 | 部门ID |
| inviteCode | string | 否 | 邀请码 |

**响应数据**:
```json
{
  "code": 200,
  "message": "注册成功，请查收验证邮件",
  "data": {
    "userId": "user_id",
    "email": "user@company.com",
    "status": "pending_verification"
  }
}
```

#### 2.3 获取单条消息
```
GET /api/v1/messages/{messageId}
```

**路径参数**:
- messageId: 消息ID

**响应数据**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "id": "msg_id",
    "type": "text",
    "content": "消息内容",
    "sender": {
      "id": "user_id",
      "username": "sender",
      "fullName": "发送者",
      "avatar": "avatar_url"
    },
    "conversation": {
      "type": "user",
      "id": "conversation_id"
    },
    "timestamp": 1640995200000,
    "status": "read",
    "attachments": [],
    "replyTo": null
  }
}
```

#### 2.4 更新消息
```
PUT /api/v1/messages/{messageId}
```

**路径参数**:
- messageId: 消息ID

**请求参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| content | string | 是 | 新的消息内容 |

**响应数据**:
```json
{
  "code": 200,
  "message": "消息更新成功",
  "data": {
    "messageId": "msg_id",
    "updatedAt": 1640995200000
  }
}
```

#### 2.5 删除消息
```
DELETE /api/v1/messages/{messageId}
```

**路径参数**:
- messageId: 消息ID

**响应数据**:
```json
{
  "code": 200,
  "message": "消息删除成功",
  "data": {
    "messageId": "msg_id",
    "deletedAt": 1640995200000
  }
}
```

#### 2.6 标记消息已读
```
PATCH /api/v1/messages/{messageId}/read
```

**路径参数**:
- messageId: 消息ID

**响应数据**:
```json
{
  "code": 200,
  "message": "标记已读成功",
  "data": {
    "messageId": "msg_id",
    "readAt": 1640995200000
  }
}
```

**业务规则**:
1. 用户名必须唯一，3-20个字符
2. 邮箱必须是有效格式且唯一
3. 密码必须符合安全策略
4. 注册后发送验证邮件
5. 邀请码验证(如果提供)

**测试用例**:
```
TC-API-REGISTER-001: 正常注册流程
请求数据:
{
  "username": "testuser",
  "email": "test@company.com",
  "password": "Test123456!",
  "fullName": "测试用户"
}
预期响应: 200状态码，返回用户ID和待验证状态

TC-API-REGISTER-002: 用户名重复
请求数据:
{
  "username": "existinguser",
  "email": "new@company.com",
  "password": "Test123456!",
  "fullName": "新用户"
}
预期响应: 400状态码，提示用户名已存在

TC-API-REGISTER-003: 邮箱格式错误
请求数据:
{
  "username": "testuser2",
  "email": "invalid-email",
  "password": "Test123456!",
  "fullName": "测试用户2"
}
预期响应: 400状态码，提示邮箱格式错误

TC-API-REGISTER-004: 密码强度不足
请求数据:
{
  "username": "testuser3",
  "email": "test3@company.com",
  "password": "123",
  "fullName": "测试用户3"
}
预期响应: 400状态码，提示密码不符合安全要求
```

#### 1.2 用户登录
```
POST /api/v1/auth/login
```

**请求参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| username | string | 是 | 用户名或邮箱 |
| password | string | 是 | 密码 |
| captcha | string | 否 | 验证码 |
| remember | boolean | 否 | 记住登录 |

**响应数据**:
```json
{
  "code": 200,
  "message": "登录成功",
  "data": {
    "token": "jwt_token",
    "refreshToken": "refresh_token",
    "user": {
      "id": "user_id",
      "username": "testuser",
      "email": "test@company.com",
      "fullName": "测试用户",
      "avatar": "avatar_url",
      "department": {
        "id": "dept_id",
        "name": "技术部"
      },
      "role": "user",
      "permissions": ["chat", "file_upload"]
    },
    "expiresIn": 3600
  }
}
```

**业务规则**:
1. 支持用户名或邮箱登录
2. 密码错误3次后需要验证码
3. 密码错误5次后锁定账户
4. 登录成功返回JWT Token
5. 记录登录日志

#### 1.4 获取用户信息
```
GET /api/v1/users/{userId}
```

**路径参数**:
- userId: 用户ID

**响应数据**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "id": "user_id",
    "username": "testuser",
    "email": "test@company.com",
    "fullName": "测试用户",
    "avatar": "avatar_url",
    "department": {
      "id": "dept_id",
      "name": "技术部"
    },
    "position": "软件工程师",
    "status": "active",
    "lastActiveAt": 1640995200000,
    "createdAt": 1640995200000
  }
}
```

#### 1.5 更新用户信息
```
PUT /api/v1/users/{userId}
```

**路径参数**:
- userId: 用户ID

**请求参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| fullName | string | 否 | 真实姓名 |
| avatar | string | 否 | 头像URL |
| phone | string | 否 | 手机号 |
| position | string | 否 | 职位 |
| departmentId | string | 否 | 部门ID |

**响应数据**:
```json
{
  "code": 200,
  "message": "更新成功",
  "data": {
    "userId": "user_id",
    "updatedAt": 1640995200000
  }
}
```

#### 1.6 删除用户
```
DELETE /api/v1/users/{userId}
```

**路径参数**:
- userId: 用户ID

**响应数据**:
```json
{
  "code": 200,
  "message": "用户删除成功",
  "data": {
    "userId": "user_id",
    "deletedAt": 1640995200000
  }
}
```

#### 1.7 获取用户列表
```
GET /api/v1/users
```

**查询参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| page | number | 否 | 页码，默认1 |
| limit | number | 否 | 每页数量，默认20 |
| departmentId | string | 否 | 部门ID筛选 |
| status | string | 否 | 状态筛选: active/inactive/banned |
| keyword | string | 否 | 关键词搜索(用户名/姓名) |

**响应数据**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "users": [
      {
        "id": "user_id",
        "username": "testuser",
        "fullName": "测试用户",
        "avatar": "avatar_url",
        "department": {
          "id": "dept_id",
          "name": "技术部"
        },
        "position": "软件工程师",
        "status": "active",
        "lastActiveAt": 1640995200000
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 100,
      "hasMore": true
    }
  }
}
```

**测试用例**:
```
TC-API-LOGIN-001: 正常登录流程
请求数据:
{
  "username": "testuser",
  "password": "Test123456!"
}
预期响应: 200状态码，返回JWT Token和用户信息

TC-API-LOGIN-002: 密码错误
请求数据:
{
  "username": "testuser",
  "password": "wrongpassword"
}
预期响应: 401状态码，提示用户名或密码错误

TC-API-LOGIN-003: 账户被锁定
前置条件: 账户已被锁定
请求数据:
{
  "username": "lockeduser",
  "password": "Test123456!"
}
预期响应: 403状态码，提示账户已被锁定

TC-API-LOGIN-004: 需要验证码
前置条件: 密码已错误3次
请求数据:
{
  "username": "testuser",
  "password": "Test123456!"
}
预期响应: 400状态码，提示需要验证码
```

#### 1.3 Token验证
```
GET /api/v1/auth/verify
```

**请求头**:
```
Authorization: Bearer <jwt_token>
```

**响应数据**:
```json
{
  "code": 200,
  "message": "Token有效",
  "data": {
    "valid": true,
    "user": {
      "id": "user_id",
      "username": "testuser",
      "role": "user",
      "permissions": ["chat", "file_upload"]
    },
    "expiresIn": 1800
  }
}
```

### 2. 消息服务API

#### 2.1 发送消息
```
POST /api/v1/messages
```

**请求参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| type | string | 是 | 消息类型: text/image/file/voice |
| content | string | 是 | 消息内容 |
| recipientType | string | 是 | 接收者类型: user/group |
| recipientId | string | 是 | 接收者ID |
| attachments | array | 否 | 附件列表 |
| replyTo | string | 否 | 回复消息ID |

**响应数据**:
```json
{
  "code": 200,
  "message": "消息发送成功",
  "data": {
    "messageId": "msg_id",
    "timestamp": 1640995200000,
    "status": "sent"
  }
}
```

**业务规则**:
1. 验证发送者权限
2. 验证接收者存在性
3. 消息内容安全检查
4. 文件类型和大小限制
5. 实时推送给接收者

**测试用例**:
```
TC-API-MESSAGE-001: 发送文本消息
请求数据:
{
  "type": "text",
  "content": "Hello, World!",
  "recipientType": "user",
  "recipientId": "user_123"
}
预期响应: 200状态码，返回消息ID和发送状态

TC-API-MESSAGE-002: 发送群组消息
请求数据:
{
  "type": "text",
  "content": "群组消息测试",
  "recipientType": "group",
  "recipientId": "group_456"
}
预期响应: 200状态码，消息发送到群组所有成员

TC-API-MESSAGE-003: 发送文件消息
请求数据:
{
  "type": "file",
  "content": "文件描述",
  "recipientType": "user",
  "recipientId": "user_123",
  "attachments": [{
    "fileId": "file_789",
    "fileName": "document.pdf",
    "fileSize": 1024000
  }]
}
预期响应: 200状态码，文件消息发送成功

TC-API-MESSAGE-004: 权限不足
前置条件: 用户无权限发送消息给目标
请求数据:
{
  "type": "text",
  "content": "测试消息",
  "recipientType": "user",
  "recipientId": "restricted_user"
}
预期响应: 403状态码，提示权限不足
```

#### 2.2 获取消息历史
```
GET /api/v1/messages
```

**查询参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| conversationType | string | 是 | 会话类型: user/group |
| conversationId | string | 是 | 会话ID |
| page | number | 否 | 页码，默认1 |
| limit | number | 否 | 每页数量，默认20 |
| before | string | 否 | 获取指定消息之前的消息 |
| after | string | 否 | 获取指定消息之后的消息 |

**响应数据**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "messages": [
      {
        "id": "msg_id",
        "type": "text",
        "content": "消息内容",
        "sender": {
          "id": "user_id",
          "username": "sender",
          "fullName": "发送者",
          "avatar": "avatar_url"
        },
        "timestamp": 1640995200000,
        "status": "read",
        "attachments": [],
        "replyTo": null
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 100,
      "hasMore": true
    }
  }
}
```

### 3. 群组服务API

#### 3.1 创建群组
```
POST /api/v1/groups/create
```

**请求参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| name | string | 是 | 群组名称 |
| description | string | 否 | 群组描述 |
| type | string | 是 | 群组类型: department/project/temporary/normal |
| avatar | string | 否 | 群组头像URL |
| isPublic | boolean | 否 | 是否公开，默认false |
| maxMembers | number | 否 | 最大成员数，默认500 |
| initialMembers | array | 否 | 初始成员ID列表 |

**响应数据**:
```json
{
  "code": 200,
  "message": "群组创建成功",
  "data": {
    "groupId": "group_id",
    "name": "技术讨论组",
    "type": "normal",
    "owner": {
      "id": "user_id",
      "username": "creator",
      "fullName": "创建者"
    },
    "memberCount": 1,
    "createdAt": 1640995200000
  }
}
```

**业务规则**:
1. 验证创建者权限
2. 群组名称唯一性检查
3. 初始成员权限验证
4. 群组类型权限控制
5. 创建者自动成为群主

**测试用例**:
```
TC-API-GROUP-001: 创建普通群组
请求数据:
{
  "name": "技术讨论组",
  "description": "技术相关讨论",
  "type": "normal",
  "isPublic": false,
  "maxMembers": 100
}
预期响应: 200状态码，返回群组ID和基本信息

TC-API-GROUP-002: 群组名称重复
请求数据:
{
  "name": "已存在的群组",
  "type": "normal"
}
预期响应: 400状态码，提示群组名称已存在**测试用例**:
```
TC-API-GROUP-003: 权限不足创建部门群组
请求数据:
{
  "name": "部门群组",
  "type": "department"
}
预期响应: 403状态码，提示权限不足
```

#### 3.3 获取群组信息
```
GET /api/v1/groups/{groupId}
```

**路径参数**:
- groupId: 群组ID

**响应数据**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "id": "group_id",
    "name": "技术讨论组",
    "description": "技术相关讨论",
    "type": "normal",
    "avatar": "avatar_url",
    "owner": {
      "id": "user_id",
      "username": "creator",
      "fullName": "创建者"
    },
    "memberCount": 15,
    "maxMembers": 100,
    "isPublic": false,
    "createdAt": 1640995200000
  }
}
```

#### 3.4 更新群组信息
```
PUT /api/v1/groups/{groupId}
```

**路径参数**:
- groupId: 群组ID

**请求参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| name | string | 否 | 群组名称 |
| description | string | 否 | 群组描述 |
| avatar | string | 否 | 群组头像URL |
| maxMembers | number | 否 | 最大成员数 |

**响应数据**:
```json
{
  "code": 200,
  "message": "更新成功",
  "data": {
    "groupId": "group_id",
    "updatedAt": 1640995200000
  }
}
```

#### 3.5 删除群组
```
DELETE /api/v1/groups/{groupId}
```

**路径参数**:
- groupId: 群组ID

**响应数据**:
```json
{
  "code": 200,
  "message": "群组删除成功",
  "data": {
    "groupId": "group_id",
    "deletedAt": 1640995200000
  }
}
```

#### 3.6 获取群组成员列表
```
GET /api/v1/groups/{groupId}/members
```

**路径参数**:
- groupId: 群组ID

**查询参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| page | number | 否 | 页码，默认1 |
| limit | number | 否 | 每页数量，默认20 |
| role | string | 否 | 角色筛选: owner/admin/member |

**响应数据**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "members": [
      {
        "id": "user_id",
        "username": "member1",
        "fullName": "成员1",
        "avatar": "avatar_url",
        "role": "member",
        "nickname": "群昵称",
        "joinedAt": 1640995200000
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 15,
      "hasMore": false
    }
  }
}
```

#### 3.7 移除群组成员
```
DELETE /api/v1/groups/{groupId}/members/{userId}
```

**路径参数**:
- groupId: 群组ID
- userId: 用户ID

**响应数据**:
```json
{
  "code": 200,
  "message": "成员移除成功",
  "data": {
    "groupId": "group_id",
    "userId": "user_id",
    "removedAt": 1640995200000
  }
}
```

#### 3.2 加入群组
```
POST /api/v1/groups/{groupId}/members
```

**路径参数**:
- groupId: 群组ID

**请求参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| inviteCode | string | 否 | 邀请码 |
| message | string | 否 | 申请消息 |

**响应数据**:
```json
{
  "code": 200,
  "message": "加入群组成功",
  "data": {
    "groupId": "group_id",
    "status": "joined",
    "joinedAt": 1640995200000
  }
}
```

**业务规则**:
1. 验证群组存在性
2. 检查群组是否已满
3. 验证邀请码(如果需要)
4. 公开群组直接加入
5. 私有群组需要审核

### 4. 文件服务API

#### 4.1 文件上传
```
POST /api/v1/files
```

**请求参数**:
- Content-Type: multipart/form-data
- file: 文件数据
- category: 文件分类(avatar/document/image/video/audio)
- description: 文件描述(可选)

**响应数据**:
```json
{
  "code": 200,
  "message": "文件上传成功",
  "data": {
    "fileId": "file_id",
    "fileName": "document.pdf",
    "fileSize": 1024000,
    "mimeType": "application/pdf",
    "url": "https://files.company.com/file_id",
    "thumbnailUrl": "https://files.company.com/thumb_file_id",
    "uploadedAt": 1640995200000
  }
}
```

**业务规则**:
1. 文件大小限制检查
2. 文件类型白名单验证
3. 病毒扫描检查
4. 自动生成缩略图
5. **存储策略**（根据环境配置）:
   - 开发环境: 存储到本地文件系统 `./uploads/`
   - 测试环境: 存储到MinIO对象存储
   - 生产环境: 存储到CDN存储服务（具体服务商待定）
6. 文件URL生成规则:
   - 本地存储: `http://localhost:3000/files/{fileId}`
   - MinIO存储: `http://minio:9000/sochat/{fileId}`
   - CDN存储: `https://cdn.company.com/files/{fileId}`

**测试用例**:
```
TC-API-FILE-001: 上传图片文件
请求: 上传一个2MB的PNG图片
预期响应: 200状态码，返回文件ID和访问URL

TC-API-FILE-002: 文件大小超限
请求: 上传一个100MB的文件
预期响应: 400状态码，提示文件大小超出限制

TC-API-FILE-003: 不支持的文件类型
请求: 上传一个.exe文件
预期响应: 400状态码，提示文件类型不支持
```

#### 4.2 文件下载
```
GET /api/v1/files/{fileId}
```

**路径参数**:
- fileId: 文件ID

**查询参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| thumbnail | boolean | 否 | 是否下载缩略图 |
| inline | boolean | 否 | 是否内联显示 |

**响应**:
- 成功: 返回文件流
- 失败: 返回JSON错误信息

**业务规则**:
1. 验证文件访问权限
2. 检查文件是否存在
3. 记录下载日志
4. 支持断点续传
5. 设置适当的缓存头

#### 4.3 获取文件信息
```
GET /api/v1/files/{fileId}/info
```

**路径参数**:
- fileId: 文件ID

**响应数据**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "id": "file_id",
    "originalName": "document.pdf",
    "fileName": "stored_name.pdf",
    "fileSize": 1024000,
    "mimeType": "application/pdf",
    "category": "document",
    "uploader": {
      "id": "user_id",
      "username": "uploader",
      "fullName": "上传者"
    },
    "url": "https://files.company.com/file_id",
    "thumbnailUrl": "https://files.company.com/thumb_file_id",
    "downloadCount": 15,
    "isPublic": false,
    "uploadedAt": 1640995200000,
    "expiresAt": null
  }
}
```

#### 4.4 获取文件列表
```
GET /api/v1/files
```

**查询参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| page | number | 否 | 页码，默认1 |
| limit | number | 否 | 每页数量，默认20 |
| category | string | 否 | 文件分类筛选 |
| uploaderId | string | 否 | 上传者ID筛选 |
| keyword | string | 否 | 文件名关键词搜索 |

**响应数据**:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "files": [
      {
        "id": "file_id",
        "originalName": "document.pdf",
        "fileSize": 1024000,
        "mimeType": "application/pdf",
        "category": "document",
        "uploader": {
          "id": "user_id",
          "username": "uploader",
          "fullName": "上传者"
        },
        "uploadedAt": 1640995200000
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 50,
      "hasMore": true
    }
  }
}
```

#### 4.5 更新文件信息
```
PUT /api/v1/files/{fileId}
```

**路径参数**:
- fileId: 文件ID

**请求参数**:
| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| originalName | string | 否 | 文件名 |
| category | string | 否 | 文件分类 |
| isPublic | boolean | 否 | 是否公开 |
| expiresAt | string | 否 | 过期时间 |

**响应数据**:
```json
{
  "code": 200,
  "message": "文件信息更新成功",
  "data": {
    "fileId": "file_id",
    "updatedAt": 1640995200000
  }
}
```

#### 4.6 删除文件
```
DELETE /api/v1/files/{fileId}
```

**路径参数**:
- fileId: 文件ID

**响应数据**:
```json
{
  "code": 200,
  "message": "文件删除成功",
  "data": {
    "fileId": "file_id",
    "deletedAt": 1640995200000
  }
}
```

## 🔌 WebSocket事件规范

### 连接管理

#### 连接建立
```javascript
// 客户端连接
const socket = io('ws://localhost:3006', {
  auth: {
    token: 'jwt_token'
  }
});

// 服务端响应
socket.emit('connected', {
  userId: 'user_id',
  sessionId: 'session_id',
  timestamp: 1640995200000
});
```

#### 心跳检测
```javascript
// 客户端发送心跳
socket.emit('ping', { timestamp: Date.now() });

// 服务端响应心跳
socket.emit('pong', { timestamp: Date.now() });
```

### 消息事件

#### 接收消息
```javascript
socket.on('message', (data) => {
  console.log('收到新消息:', data);
  /*
  data = {
    messageId: 'msg_id',
    type: 'text',
    content: '消息内容',
    sender: {
      id: 'user_id',
      username: 'sender',
      fullName: '发送者',
      avatar: 'avatar_url'
    },
    conversation: {
      type: 'user', // or 'group'
      id: 'conversation_id'
    },
    timestamp: 1640995200000,
    attachments: []
  }
  */
});
```

#### 消息状态更新
```javascript
socket.on('message_status', (data) => {
  console.log('消息状态更新:', data);
  /*
  data = {
    messageId: 'msg_id',
    status: 'delivered', // sent/delivered/read
    timestamp: 1640995200000
  }
  */
});
```

#### 用户状态事件
```javascript
// 用户上线
socket.on('user_online', (data) => {
  /*
  data = {
    userId: 'user_id',
    username: 'user',
    timestamp: 1640995200000
  }
  */
});

// 用户下线
socket.on('user_offline', (data) => {
  /*
  data = {
    userId: 'user_id',
    username: 'user',
    lastSeen: 1640995200000
  }
  */
});

// 用户正在输入
socket.on('typing', (data) => {
  /*
  data = {
    userId: 'user_id',
    conversationType: 'user',
    conversationId: 'conversation_id',
    isTyping: true
  }
  */
});
```

### 群组事件
```javascript
// 群组成员加入
socket.on('group_member_joined', (data) => {
  /*
  data = {
    groupId: 'group_id',
    member: {
      id: 'user_id',
      username: 'user',
      fullName: '用户'
    },
    timestamp: 1640995200000
  }
  */
});

// 群组成员离开
socket.on('group_member_left', (data) => {
  /*
  data = {
    groupId: 'group_id',
    memberId: 'user_id',
    reason: 'left', // left/kicked/banned
    timestamp: 1640995200000
  }
  */
});
```

## 🗄️ 数据模型设计

### 用户相关表结构

#### users 表
```javascript
{
  _id: ObjectId,
  username: String, // 用户名，唯一
  email: String, // 邮箱，唯一
  passwordHash: String, // 密码哈希
  fullName: String, // 真实姓名
  avatar: String, // 头像URL
  phone: String, // 手机号
  status: String, // 账户状态: active/inactive/banned/pending
  role: String, // 用户角色: user/admin/super_admin
  departmentId: ObjectId, // 所属部门ID
  position: String, // 职位
  employeeId: String, // 员工编号
  lastLoginAt: Date, // 最后登录时间
  lastActiveAt: Date, // 最后活跃时间
  loginCount: Number, // 登录次数
  failedLoginAttempts: Number, // 失败登录次数
  lockedUntil: Date, // 锁定到期时间
  emailVerified: Boolean, // 邮箱是否验证
  phoneVerified: Boolean, // 手机是否验证
  twoFactorEnabled: Boolean, // 是否启用2FA
  settings: {
    language: String, // 语言设置
    timezone: String, // 时区设置
    notifications: {
      email: Boolean,
      push: Boolean,
      desktop: Boolean
    },
    privacy: {
      showOnlineStatus: Boolean,
      allowDirectMessage: Boolean
    }
  },
  createdAt: Date,
  updatedAt: Date
}
```

#### departments 表
```javascript
{
  _id: ObjectId,
  name: String, // 部门名称
  code: String, // 部门代码
  description: String, // 部门描述
  parentId: ObjectId, // 上级部门ID
  managerId: ObjectId, // 部门经理ID
  level: Number, // 部门层级
  path: String, // 部门路径
  type: String, // 部门类型: formal/temporary/virtual
  status: String, // 部门状态: active/inactive
  memberCount: Number, // 成员数量
  establishedAt: Date, // 成立时间
  createdAt: Date,
  updatedAt: Date
}
```

### 消息相关表结构

#### messages 表
```javascript
{
  _id: ObjectId,
  type: String, // 消息类型: text/image/file/voice/video/system
  content: String, // 消息内容
  senderId: ObjectId, // 发送者ID
  conversationType: String, // 会话类型: user/group
  conversationId: ObjectId, // 会话ID
  replyToId: ObjectId, // 回复消息ID
  forwardFromId: ObjectId, // 转发消息ID
  attachments: [{
    fileId: ObjectId,
    fileName: String,
    fileSize: Number,
    mimeType: String,
    url: String,
    thumbnailUrl: String
  }],
  mentions: [ObjectId], // @用户ID列表
  status: String, // 消息状态: sent/delivered/read/failed
  editedAt: Date, // 编辑时间
  deletedAt: Date, // 删除时间
  createdAt: Date,
  updatedAt: Date
}
```

#### message_recipients 表
```javascript
{
  _id: ObjectId,
  messageId: ObjectId, // 消息ID
  recipientId: ObjectId, // 接收者ID
  status: String, // 状态: sent/delivered/read
  readAt: Date, // 已读时间
  deliveredAt: Date, // 送达时间
  createdAt: Date
}
```

### 群组相关表结构

#### groups 表
```javascript
{
  _id: ObjectId,
  name: String, // 群组名称
  description: String, // 群组描述
  avatar: String, // 群组头像
  type: String, // 群组类型: department/project/temporary/normal
  ownerId: ObjectId, // 群主ID
  isPublic: Boolean, // 是否公开
  inviteCode: String, // 邀请码
  maxMembers: Number, // 最大成员数
  memberCount: Number, // 当前成员数
  settings: {
    allowMemberInvite: Boolean, // 允许成员邀请
    requireApproval: Boolean, // 需要审批
    muteAll: Boolean, // 全员禁言
    allowFileUpload: Boolean, // 允许文件上传
    messageRetentionDays: Number // 消息保留天数
  },
  status: String, // 群组状态: active/archived/disbanded
  lastMessageAt: Date, // 最后消息时间
  createdAt: Date,
  updatedAt: Date
}
```

#### group_members 表
```javascript
{
  _id: ObjectId,
  groupId: ObjectId, // 群组ID
  userId: ObjectId, // 用户ID
  role: String, // 角色: owner/admin/member
  nickname: String, // 群昵称
  joinedAt: Date, // 加入时间
  invitedBy: ObjectId, // 邀请人ID
  status: String, // 状态: active/muted/banned
  mutedUntil: Date, // 禁言到期时间
  lastReadMessageId: ObjectId, // 最后已读消息ID
  unreadCount: Number, // 未读消息数
  createdAt: Date,
  updatedAt: Date
}
```

### 文件相关表结构

#### files 表
```javascript
{
  _id: ObjectId,
  originalName: String, // 原始文件名
  fileName: String, // 存储文件名
  fileSize: Number, // 文件大小
  mimeType: String, // MIME类型
  category: String, // 文件分类: avatar/document/image/video/audio
  uploaderId: ObjectId, // 上传者ID
  path: String, // 存储路径
  url: String, // 访问URL
  thumbnailUrl: String, // 缩略图URL
  hash: String, // 文件哈希
  downloadCount: Number, // 下载次数
  isPublic: Boolean, // 是否公开
  expiresAt: Date, // 过期时间
  metadata: {
    width: Number, // 图片宽度
    height: Number, // 图片高度
    duration: Number, // 音视频时长
    pages: Number // 文档页数
  },
  createdAt: Date,
  updatedAt: Date
}
```

## 📊 性能要求

### API性能指标
- 平均响应时间: < 200ms
- 95%响应时间: < 500ms
- 99%响应时间: < 1000ms
- QPS处理能力: > 1000
- 并发连接数: > 10000

### 数据库性能
- 查询响应时间: < 100ms
- 写入响应时间: < 50ms
- 连接池大小: 100-200
- 索引覆盖率: > 95%

### WebSocket性能
- 连接建立时间: < 100ms
- 消息推送延迟: < 50ms
- 同时在线用户: > 10000
- 消息吞吐量: > 10000条/秒

### 文件服务性能
- 文件上传速度: > 10MB/s
- 文件下载速度: > 50MB/s
- 并发上传数: > 100
- 存储容量: > 10TB

## 🔒 安全要求

### 认证安全
- JWT Token过期时间: 1小时
- Refresh Token过期时间: 7天
- 密码加密: bcrypt + salt
- 双因素认证: TOTP算法

### 数据安全
- 数据传输: 强制HTTPS/WSS
- 数据存储: 敏感数据加密
- 数据备份: 定期加密备份
- 数据销毁: 安全删除机制

### 接口安全
- 请求频率限制: 100次/分钟
- IP白名单: 支持IP访问控制
- 参数验证: 严格的输入验证
- SQL注入防护: 使用参数化查询

### 文件安全
- 文件类型检查: 白名单机制
- 病毒扫描: 集成杀毒引擎
- 文件大小限制: 单文件100MB
- 访问权限控制: 基于角色的访问控制

## 📈 监控和日志

### 系统监控
- CPU使用率监控
- 内存使用率监控
- 磁盘空间监控
- 网络流量监控
- 数据库性能监控

### 应用监控
- API响应时间监控
- 错误率监控
- 用户活跃度监控
- 消息发送量监控
- 文件上传量监控

### 日志管理
- 访问日志: 记录所有API访问
- 错误日志: 记录系统错误信息
- 操作日志: 记录用户操作行为
- 安全日志: 记录安全相关事件
- 性能日志: 记录性能指标数据

### 告警机制
- 系统异常告警
- 性能指标告警
- 安全事件告警
- 业务指标告警
- 自动恢复机制

## 🏢 企业级功能API

### 8.1 数据备份与恢复服务

#### 创建备份任务
```
POST /api/admin/backup/create
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| type | string | 是 | 备份类型: full/incremental |
| description | string | 否 | 备份描述 |
| schedule | object | 否 | 定时备份配置 |

响应数据:
```json
{
  "success": true,
  "data": {
    "backupId": "backup_123",
    "status": "running",
    "progress": 0,
    "estimatedTime": 1800
  }
}
```

#### 恢复数据
```
POST /api/admin/backup/restore
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| backupId | string | 是 | 备份ID |
| targetTime | string | 否 | 恢复到指定时间点 |
| selective | array | 否 | 选择性恢复的数据类型 |

### 8.2 错误码管理服务

#### 获取错误码列表
```
GET /api/admin/error-codes
```

查询参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| page | number | 否 | 页码，默认1 |
| limit | number | 否 | 每页数量，默认20 |
| code | string | 否 | 错误码筛选 |
| category | string | 否 | 分类筛选 |
| active | boolean | 否 | 状态筛选 |

响应数据:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "list": [
      {
        "code": 10001,
        "category": "user",
        "httpStatus": 400,
        "messages": {
          "zh": "用户名已存在",
          "en": "Username already exists",
          "ja": "ユーザー名は既に存在します",
          "ko": "사용자 이름이 이미 존재합니다"
        },
        "active": true,
        "createdAt": "2025-01-01T00:00:00Z",
"updatedAt": "2025-01-01T00:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 100,
      "pages": 5
    }
  }
}
```

#### 创建错误码
```
POST /api/admin/error-codes
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| code | number | 是 | 错误码 |
| category | string | 是 | 分类 |
| httpStatus | number | 是 | HTTP状态码 |
| messages | object | 是 | 多语言消息 |
| active | boolean | 否 | 是否启用，默认true |

请求示例:
```json
{
  "code": 10001,
  "category": "user",
  "httpStatus": 400,
  "messages": {
    "zh": "用户名已存在",
    "en": "Username already exists"
  },
  "active": true
}
```

#### 更新错误码
```
PUT /api/admin/error-codes/{code}
```

路径参数:
- code: 错误码

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| category | string | 否 | 分类 |
| httpStatus | number | 否 | HTTP状态码 |
| messages | object | 否 | 多语言消息 |
| active | boolean | 否 | 是否启用 |

#### 删除错误码
```
DELETE /api/admin/error-codes/{code}
```

路径参数:
- code: 错误码

#### 获取错误码详情
```
GET /api/admin/error-codes/{code}
```

路径参数:
- code: 错误码

#### 批量更新错误码状态
```
PATCH /api/admin/error-codes/batch-status
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| codes | array | 是 | 错误码列表 |
| active | boolean | 是 | 启用状态 |

#### 同步错误码缓存
```
POST /api/admin/error-codes/sync-cache
```

响应数据:
```json
{
  "code": 200,
  "message": "缓存同步成功",
  "data": {
    "syncedCount": 150,
    "syncTime": "2025-01-01T00:00:00Z"
  }
}
```

#### 导出错误码配置
```
GET /api/admin/error-codes/export
```

查询参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| format | string | 否 | 导出格式：excel/json，默认excel |
| category | string | 否 | 分类筛选 |

#### 导入错误码配置
```
POST /api/admin/error-codes/import
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| file | file | 是 | Excel文件 |
| overwrite | boolean | 否 | 是否覆盖已存在的错误码 |

响应数据:
```json
{
  "code": 200,
  "message": "导入成功",
  "data": {
    "total": 50,
    "success": 45,
    "failed": 5,
    "errors": [
      {
        "row": 10,
        "code": 10001,
        "error": "错误码已存在"
      }
    ]
  }
}
```

#### 获取错误码统计
```
GET /api/admin/error-codes/statistics
```

响应数据:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "total": 150,
    "active": 140,
    "inactive": 10,
    "categories": {
      "user": 30,
      "message": 25,
      "group": 20,
      "file": 15,
      "system": 10
    },
    "httpStatusDistribution": {
      "200": 1,
      "400": 80,
      "401": 20,
      "403": 15,
      "404": 10,
      "500": 24
    }
  }
}
```

### 8.3 国际化服务

#### 获取语言包
```
GET /api/i18n/locale/{locale}
```

响应数据:
```json
{
  "success": true,
  "data": {
    "locale": "zh-CN",
    "messages": {
      "common.save": "保存",
      "common.cancel": "取消",
      "user.profile": "个人资料"
    },
    "dateFormat": "YYYY-MM-DD",
    "timeFormat": "HH:mm:ss"
  }
}
```

#### 获取错误码消息（支持国际化）
```
GET /api/i18n/error-message/{code}
```

路径参数:
- code: 错误码

请求头:
- Accept-Language: zh-CN 或 X-Language: zh

响应数据:
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "errorCode": 10001,
    "message": "用户名已存在",
    "httpStatus": 400,
    "locale": "zh"
  }
}
```

#### 更新翻译
```
PUT /api/admin/i18n/translation
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| locale | string | 是 | 语言代码 |
| key | string | 是 | 翻译键 |
| value | string | 是 | 翻译值 |

### 8.3 审计日志服务

#### 记录审计日志
```
POST /api/v1/audit/logs
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| action | string | 是 | 操作类型 |
| resource | string | 是 | 资源类型 |
| resourceId | string | 否 | 资源ID |
| details | object | 否 | 详细信息 |
| ipAddress | string | 是 | IP地址 |
| userAgent | string | 是 | 用户代理 |

#### 查询审计日志
```
GET /api/v1/admin/audit/logs
```

查询参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| startTime | string | 否 | 开始时间 |
| endTime | string | 否 | 结束时间 |
| userId | string | 否 | 用户ID |
| action | string | 否 | 操作类型 |
| page | number | 否 | 页码 |
| limit | number | 否 | 每页数量 |

### 8.4 多租户管理服务

#### 创建租户
```
POST /api/v1/admin/tenants
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| name | string | 是 | 租户名称 |
| domain | string | 是 | 租户域名 |
| plan | string | 是 | 套餐类型 |
| maxUsers | number | 是 | 最大用户数 |
| features | array | 否 | 启用的功能列表 |

#### 更新租户资源配额
```
PUT /api/v1/admin/tenants/{tenantId}/quota
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| maxUsers | number | 否 | 最大用户数 |
| maxStorage | number | 否 | 最大存储空间(MB) |
| maxBandwidth | number | 否 | 最大带宽(Mbps) |
| features | array | 否 | 功能权限列表 |

### 8.5 音视频通话服务

#### 创建通话房间
```
POST /api/call/room/create
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| type | string | 是 | 通话类型: audio/video |
| participants | array | 是 | 参与者ID列表 |
| maxParticipants | number | 否 | 最大参与者数量 |
| recordEnabled | boolean | 否 | 是否启用录制 |

响应数据:
```json
{
  "success": true,
  "data": {
    "roomId": "room_123",
    "token": "webrtc_token",
    "iceServers": [
      {
        "urls": "stun:stun.example.com:3478"
      }
    ],
    "expiresAt": "2025-12-31T23:59:59Z"
  }
}
```

#### 加入通话
```
POST /api/call/room/{roomId}/join
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| userId | string | 是 | 用户ID |
| mediaType | string | 是 | 媒体类型: audio/video/screen |

### 8.6 企业集成服务

#### 创建Webhook
```
POST /api/admin/webhooks
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| url | string | 是 | 回调URL |
| events | array | 是 | 监听的事件类型 |
| secret | string | 否 | 签名密钥 |
| active | boolean | 否 | 是否启用 |

#### SSO认证集成
```
POST /api/auth/sso/login
```

请求参数:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| provider | string | 是 | SSO提供商: ldap/saml/oauth |
| token | string | 是 | SSO令牌 |
| redirectUrl | string | 否 | 登录后重定向URL |

### 8.7 性能监控API

#### 获取系统指标
```
GET /api/admin/metrics/system
```

响应数据:
```json
{
  "success": true,
  "data": {
    "cpu": {
      "usage": 45.2,
      "cores": 8
    },
    "memory": {
      "used": 2048,
      "total": 8192,
      "usage": 25.0
    },
    "disk": {
      "used": 102400,
      "total": 512000,
      "usage": 20.0
    },
    "network": {
      "inbound": 1024,
      "outbound": 2048
    }
  }
}
```

#### 获取应用指标
```
GET /api/admin/metrics/application
```

响应数据:
```json
{
  "success": true,
  "data": {
    "api": {
      "qps": 150,
      "avgResponseTime": 120,
      "errorRate": 0.5
    },
    "websocket": {
      "connections": 1500,
      "messagesPerSecond": 500
    },
    "database": {
      "connections": 50,
      "queryTime": 25
    }
  }
}
```

## 🚀 部署方案

### 开发环境（当前状态）
- **部署方式**: 本地开发环境，多进程启动
- **数据库**: 本地MongoDB服务（统一数据库：sochat）
- **缓存**: 本地Redis服务
- **文件存储**: 本地文件系统存储
  - 存储路径: `./uploads/`
  - 访问URL: `http://localhost:3000/files/{fileId}`
  - 配置变量: `STORAGE_TYPE=local`
- **服务启动**: 通过pnpm dev分别启动各微服务

### 测试环境（规划中）
- **部署方式**: 云服务器部署
- **数据库**: 独立MongoDB服务（统一数据库：sochat）
- **缓存**: 独立Redis服务
- **文件存储**: 本地文件系统存储
  - 存储路径: `./uploads/`
  - 访问URL: `http://test-server:3000/files/{fileId}`
  - 配置变量: `STORAGE_TYPE=local`

### 生产环境（规划中）
- **部署方式**: 微服务集群（具体方案待定）
- **数据库**: MongoDB集群（统一数据库：sochat）
- **缓存**: Redis集群
- **负载均衡**: Nginx或云负载均衡
- **文件存储**: CDN存储服务
  - 存储服务: 云存储 + CDN加速（具体服务商待定）
  - 访问URL: `https://cdn.company.com/files/{fileId}`
  - 配置变量: `STORAGE_TYPE=cdn`

### 容灾备份（规划中）
- 数据库主从复制
- 文件异地备份
- 服务多地部署
- 自动故障转移

> **注意**: Docker相关配置已移除，部署方案将在开发完成后重新规划

---

**文档版本**: v1.2  
**最后更新**: 2025年10月  
**文档状态**: 开发就绪 - 已补充企业级功能API接口，已完成RESTful规范检查和修正

## 📝 RESTful API规范说明

本文档中的所有API接口严格遵循RESTful设计规范：

### HTTP方法使用规范
- **GET**: 用于查询操作，获取资源信息
  - `GET /api/v1/users` - 获取用户列表
  - `GET /api/v1/users/{userId}` - 获取单个用户信息
  - `GET /api/v1/messages` - 获取消息列表
  - `GET /api/v1/groups/{groupId}` - 获取群组信息

- **POST**: 用于创建操作，新增资源
  - `POST /api/v1/users` - 创建用户(注册)
  - `POST /api/v1/messages` - 发送消息
  - `POST /api/v1/groups` - 创建群组
  - `POST /api/v1/files` - 上传文件

- **PUT**: 用于全量更新操作，完整替换资源
  - `PUT /api/v1/users/{userId}` - 更新用户完整信息
  - `PUT /api/v1/groups/{groupId}` - 更新群组完整信息
  - `PUT /api/v1/files/{fileId}` - 更新文件完整信息

- **PATCH**: 用于部分更新操作，修改资源的部分字段
  - `PATCH /api/v1/messages/{messageId}/read` - 标记消息已读
  - `PATCH /api/v1/users/{userId}/status` - 更新用户状态

- **DELETE**: 用于删除操作，移除资源
  - `DELETE /api/v1/users/{userId}` - 删除用户
  - `DELETE /api/v1/messages/{messageId}` - 删除消息
  - `DELETE /api/v1/groups/{groupId}` - 删除群组
  - `DELETE /api/v1/files/{fileId}` - 删除文件

### 资源命名规范
- 使用名词复数形式作为资源路径: `/users`, `/messages`, `/groups`, `/files`
- 使用层级结构表示资源关系: `/groups/{groupId}/members`
- 使用查询参数进行筛选和分页: `?page=1&limit=20&status=active`

### 响应状态码规范
- 200: 请求成功
- 201: 资源创建成功
- 204: 请求成功但无返回内容
- 400: 请求参数错误
- 401: 未授权访问
- 403: 权限不足
- 404: 资源不存在
- 409: 资源冲突
- 500: 服务器内部错误