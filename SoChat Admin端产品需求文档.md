# SoChat Admin端产品需求文档 v3.0

## 📑 文档目录

### 1. 项目概述
- [1.1 产品定位](#📋-项目概述)
- [1.2 产品目标](#🎯-产品目标)
- [1.3 用户角色定义](#👥-用户角色定义)

### 2. 功能模块详细规范
- [2.1 管理员认证模块](#1-管理员认证模块)
  - [2.1.1 管理员登录功能](#11-管理员登录功能)
  - [2.1.2 权限验证功能](#12-权限验证功能)
- [2.2 用户管理模块](#2-用户管理模块)
  - [2.2.1 用户列表管理](#21-用户列表管理)
  - [2.2.2 用户详情管理](#22-用户详情管理)
  - [2.2.3 用户权限管理](#23-用户权限管理)
- [2.3 组织架构管理模块](#3-组织架构管理模块)
- [2.4 群组管理模块](#4-群组管理模块)
- [2.5 消息管理模块](#5-消息管理模块)
- [2.6 文件管理模块](#6-文件管理模块)
- [2.7 系统监控模块](#7-系统监控模块)
- [2.8 数据统计模块](#8-数据统计模块)
- [2.9 系统设置模块](#9-系统设置模块)
- [2.10 审计日志模块](#10-审计日志模块)

### 3. 技术实现
- [3.1 API接口调用](#api调用实现)
- [3.2 管理员API配置](#管理员api配置)
- [3.3 用户管理API](#用户管理api)
- [3.4 组件使用示例](#组件使用示例)

### 4. 界面设计规范
- [4.1 登录界面设计](#登录界面设计)
- [4.2 主界面布局](#主界面布局)
- [4.3 列表页面设计](#列表页面设计)
- [4.4 表单页面设计](#表单页面设计)

### 5. 测试规范
- [5.1 功能测试用例](#测试用例)
- [5.2 权限测试](#权限测试)
- [5.3 安全测试](#安全测试)
- [5.4 性能测试](#性能测试)

### 6. 安全和权限
- [6.1 安全策略](#安全策略)
- [6.2 权限控制](#权限控制)
- [6.3 数据保护](#数据保护)

### 7. 部署和运维
- [7.1 部署配置](#部署配置)
- [7.2 监控告警](#监控告警)
- [7.3 备份恢复](#备份恢复)

---

## 📋 项目概述

**产品名称**: SoChat Admin端 (溯言管理后台)
**产品定位**: 企业级即时通讯Web管理后台
**技术架构**: Vue 3 + Element Plus
**目标用户**: 企业管理员、系统管理员、IT运维人员
**核心价值**: 提供全面的企业通讯系统管理和监控功能

**开发状态**: 完全重新开始，所有代码归零
**文档版本**: v3.0
**最后更新**: 2025-10-02
**文档状态**: 产品需求分析完成，功能模块设计完成，企业级功能补充完成，可直接用于开发实施

## 🎯 产品目标

### 主要目标
1. 提供完整的用户和组织管理功能
2. 实现系统监控和数据统计分析
3. 支持企业级权限和安全管理
4. 提供灵活的系统配置和定制功能
5. 确保系统稳定性和可维护性

### 成功指标
- 页面加载时间 < 2秒
- 操作响应时间 < 500ms
- 系统可用性 > 99.9%
- 管理员操作效率提升 > 50%
- 用户满意度 > 4.5/5.0

## 👥 用户角色定义

### 1. 超级管理员 (Super Admin)
**核心权限**:
- 系统全局配置和管理
- 用户和权限管理
- 数据备份和恢复
- 系统监控和日志查看
- 企业信息管理

### 2. 企业管理员 (Enterprise Admin)
**核心权限**:
- 企业内用户管理
- 部门和群组管理
- 企业设置配置
- 数据统计查看
- 审计日志查看

### 3. 部门管理员 (Department Admin)
**核心权限**:
- 本部门用户管理
- 本部门群组管理
- 部门基础统计查看
- 部门设置配置

## 🏗️ 功能模块详细规范

## 1. 管理员认证模块

### 1.1 管理员登录功能

**功能描述**: 管理员通过用户名和密码登录Web管理后台

**登录界面设计**:
- 居中显示登录表单
- 企业Logo和管理后台标题
- 管理员账号输入框
- 密码输入框(支持显示/隐藏)
- 验证码输入框(安全策略)
- 记住登录复选框
- 登录按钮

**输入要求**:
- 管理员账号: 管理员用户名或邮箱
- 密码: 管理员密码
- 验证码: 图形验证码或短信验证码
- 记住登录: 可选，3天内免登录

**业务规则**:
1. 管理员账号独立于普通用户系统
2. 密码错误3次触发验证码
3. 密码错误5次锁定账户1小时
4. 登录成功记录操作日志
5. 支持双因素认证(2FA)

**安全策略**:
- IP白名单限制
- 登录时间段限制
- 异地登录邮件通知
- 会话超时自动退出
- 强制定期修改密码

**界面交互**:
1. 页面加载时焦点在账号输入框
2. 支持Tab键切换输入框
3. 支持Enter键提交登录
4. 登录中显示加载动画
5. 成功后跳转到仪表板

**测试用例**:
```
TC-ADMIN-LOGIN-001: 正常登录流程
前置条件: 管理员账号已创建并激活
测试步骤:
1. 输入正确的管理员账号和密码
2. 输入验证码
3. 点击登录按钮
预期结果: 登录成功，跳转到管理后台仪表板

TC-ADMIN-LOGIN-002: 密码错误处理
前置条件: 管理员在登录页面
测试步骤:
1. 输入正确账号和错误密码
2. 点击登录按钮
预期结果: 显示"账号或密码错误"提示，错误次数累计

TC-ADMIN-LOGIN-003: 账号锁定机制
前置条件: 管理员已连续输错4次密码
测试步骤:
1. 第5次输入错误密码
2. 点击登录按钮
预期结果: 显示"账号已被锁定1小时"提示，无法继续登录

TC-ADMIN-LOGIN-004: IP白名单验证
前置条件: 系统设置了IP白名单
测试步骤:
1. 从非白名单IP尝试登录
2. 输入正确登录信息
预期结果: 显示"IP地址未授权"提示，拒绝登录

TC-ADMIN-LOGIN-005: 双因素认证
前置条件: 管理员启用了2FA
测试步骤:
1. 输入正确账号密码
2. 输入2FA验证码
3. 提交登录
预期结果: 验证通过后成功登录
```

### 1.2 权限验证功能

**功能描述**: 验证管理员的操作权限，确保安全访问

**权限级别**:
- 页面访问权限: 控制可访问的页面
- 功能操作权限: 控制可执行的操作
- 数据查看权限: 控制可查看的数据范围
- 数据修改权限: 控制可修改的数据内容

**权限检查机制**:
- 登录时权限加载
- 页面跳转时权限验证
- 操作执行前权限确认
- 数据请求时权限过滤

**权限失效处理**:
- 权限不足时显示403页面
- 会话过期时自动跳转登录
- 权限变更时强制重新登录

## 2. 用户管理模块

### 2.1 用户列表管理

**功能描述**: 查看、搜索和管理企业内所有用户账号

**列表显示内容**:
- 用户头像: 显示用户头像缩略图 (40x40px)
- 用户姓名: 显示真实姓名
- 用户名: 显示登录用户名
- 邮箱地址: 显示企业邮箱
- 所属部门: 显示部门名称
- 职位信息: 显示职位名称
- 账号状态: 正常/待激活/已停用/已锁定
- 在线状态: 在线/离线/最后上线时间
- 注册时间: 显示账号创建时间
- 最后登录: 显示最后登录时间

**搜索和筛选**:
- 关键词搜索: 按姓名、用户名、邮箱搜索
- 部门筛选: 按部门筛选用户
- 状态筛选: 按账号状态筛选
- 注册时间: 按注册时间范围筛选
- 在线状态: 按在线状态筛选

**批量操作**:
- 批量激活: 批量激活待激活用户
- 批量停用: 批量停用选中用户
- 批量删除: 批量删除用户账号
- 批量导出: 导出用户信息到Excel
- 批量重置密码: 批量重置用户密码

**API调用实现**:
```javascript
// 管理员API配置 - src/api/config.js
import axios from 'axios';
import { ElMessage } from 'element-plus';
import router from '@/router';

const adminApiClient = axios.create({
  baseURL: process.env.VITE_ADMIN_API_URL || 'http://localhost:3001',
  timeout: 15000,
  headers: {
    'Content-Type': 'application/json'
  }
});

// 请求拦截器
adminApiClient.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('admin_token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// 响应拦截器
adminApiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('admin_token');
      localStorage.removeItem('admin_info');
      router.push('/admin/login');
      ElMessage.error('登录已过期，请重新登录');
    } else if (error.response?.status === 403) {
      ElMessage.error('权限不足，无法执行此操作');
    }
    return Promise.reject(error);
  }
);

export default adminApiClient;
```

```javascript
// 用户管理API - src/api/admin/user.js
import adminApiClient from '../config';

export const userAdminAPI = {
  // 获取用户列表
  async getUserList(params = {}) {
    try {
      const response = await adminApiClient.get('/api/admin/users', {
        params: {
          page: params.page || 1,
          limit: params.limit || 20,
          keyword: params.keyword || '',
          department: params.department || '',
          status: params.status || '',
          startDate: params.startDate || '',
          endDate: params.endDate || '',
          onlineStatus: params.onlineStatus || ''
        }
      });
      
      if (response.data.success) {
        return {
          success: true,
          data: response.data.data
        };
      }
    } catch (error) {
      return {
        success: false,
        message: this.getErrorMessage(error)
      };
    }
  },

  // 获取用户详情
  async getUserDetail(userId) {
    try {
      const response = await adminApiClient.get(`/api/admin/users/${userId}`);
      
      if (response.data.success) {
        return {
          success: true,
          data: response.data.data
        };
      }
    } catch (error) {
      return {
        success: false,
        message: this.getErrorMessage(error)
      };
    }
  },

  // 更新用户信息
  async updateUser(userId, userData) {
    try {
      const response = await adminApiClient.put(`/api/admin/users/${userId}`, userData);
      
      if (response.data.success) {
        return {
          success: true,
          data: response.data.data
        };
      }
    } catch (error) {
      return {
        success: false,
        message: this.getErrorMessage(error)
      };
    }
  },

  // 重置用户密码
  async resetUserPassword(userId, newPassword) {
    try {
      const response = await adminApiClient.post(`/api/admin/users/${userId}/reset-password`, {
        newPassword
      });
      
      if (response.data.success) {
        return {
          success: true,
          message: '密码重置成功'
        };
      }
    } catch (error) {
      return {
        success: false,
        message: this.getErrorMessage(error)
      };
    }
  },

  // 激活用户账号
  async activateUser(userId) {
    try {
      const response = await adminApiClient.post(`/api/admin/users/${userId}/activate`);
      
      if (response.data.success) {
        return {
          success: true,
          message: '用户激活成功'
        };
      }
    } catch (error) {
      return {
        success: false,
        message: this.getErrorMessage(error)
      };
    }
  },

  // 停用用户账号
  async deactivateUser(userId, reason = '') {
    try {
      const response = await adminApiClient.post(`/api/admin/users/${userId}/deactivate`, {
        reason
      });
      
      if (response.data.success) {
        return {
          success: true,
          message: '用户已停用'
        };
      }
    } catch (error) {
      return {
        success: false,
        message: this.getErrorMessage(error)
      };
    }
  },

  // 解锁用户账号
  async unlockUser(userId) {
    try {
      const response = await adminApiClient.post(`/api/admin/users/${userId}/unlock`);
      
      if (response.data.success) {
        return {
          success: true,
          message: '用户解锁成功'
        };
      }
    } catch (error) {
      return {
        success: false,
        message: this.getErrorMessage(error)
      };
    }
  },

  // 删除用户账号
  async deleteUser(userId) {
    try {
      const response = await adminApiClient.delete(`/api/admin/users/${userId}`);
      
      if (response.data.success) {
        return {
          success: true,
          message: '用户删除成功'
        };
      }
    } catch (error) {
      return {
        success: false,
        message: this.getErrorMessage(error)
      };
    }
  },

  // 批量操作用户
  async batchOperateUsers(userIds, operation, params = {}) {
    try {
      const response = await adminApiClient.post('/api/admin/users/batch', {
        userIds,
        operation, // activate, deactivate, delete, reset-password
        ...params
      });
      
      if (response.data.success) {
        return {
          success: true,
          data: response.data.data,
          message: `批量${operation}操作完成`
        };
      }
    } catch (error) {
      return {
        success: false,
        message: this.getErrorMessage(error)
      };
    }
  },

  // 导出用户数据
  async exportUsers(params = {}) {
    try {
      const response = await adminApiClient.get('/api/admin/users/export', {
        params,
        responseType: 'blob'
      });
      
      // 创建下载链接
      const blob = new Blob([response.data], {
        type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
      });
      const url = window.URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.href = url;
      link.download = `用户列表_${new Date().toISOString().split('T')[0]}.xlsx`;
      link.click();
      window.URL.revokeObjectURL(url);
      
      return {
        success: true,
        message: '用户数据导出成功'
      };
    } catch (error) {
      return {
        success: false,
        message: this.getErrorMessage(error)
      };
    }
  },

  // 统一错误处理
  getErrorMessage(error) {
    if (error.response) {
      const { status, data } = error.response;
      const errorCode = data.code;
      
      // 管理后台错误码映射
      const errorMessages = {
        // 认证相关错误
        'ADMIN_AUTH_001': '管理员登录已过期，请重新登录',
        'ADMIN_AUTH_002': '权限不足，无法执行此操作',
        'ADMIN_AUTH_003': '管理员账号已被锁定',
        'ADMIN_AUTH_004': 'IP地址未授权，无法访问',
        
        // 用户管理错误
        'USER_MGMT_001': '用户不存在或已被删除',
        'USER_MGMT_002': '用户名已存在，请使用其他用户名',
        'USER_MGMT_003': '邮箱已被使用，请使用其他邮箱',
        'USER_MGMT_004': '无法删除当前登录的管理员账号',
        'USER_MGMT_005': '用户正在使用中，无法删除',
        'USER_MGMT_006': '密码格式不符合要求',
        'USER_MGMT_007': '部门不存在，请选择有效部门',
        'USER_MGMT_008': '批量操作部分失败，请查看详细结果',
        
        // 系统相关错误
        'SYS_001': '系统繁忙，请稍后重试',
        'SYS_002': '数据导出失败，请重试',
        'SYS_003': '操作频率过高，请稍后重试'
      };
      
      if (errorCode && errorMessages[errorCode]) {
        return errorMessages[errorCode];
      }
      
      // HTTP状态码错误处理
      switch (status) {
        case 400:
          return data.message || '请求参数错误';
        case 401:
          return '登录已过期，请重新登录';
        case 403:
          return '权限不足，无法执行此操作';
        case 404:
          return '请求的资源不存在';
        case 409:
          return '数据冲突，请刷新后重试';
        case 422:
          return '数据验证失败，请检查输入';
        case 429:
          return '请求过于频繁，请稍后重试';
        case 500:
          return '服务器内部错误，请稍后重试';
        default:
          return data.message || '操作失败，请重试';
      }
    } else if (error.request) {
      return '网络连接失败，请检查网络设置';
    } else {
      return '操作失败，请重试';
    }
  }
};
```

**单个用户操作**:
- 查看详情: 查看用户详细信息
- 编辑信息: 修改用户基本信息
- 重置密码: 重置用户登录密码
- 激活账号: 激活待激活账号
- 停用账号: 停用用户账号
- 解锁账号: 解锁被锁定账号
- 删除账号: 彻底删除用户账号
- 查看日志: 查看用户操作日志

**分页和排序**:
- 分页显示: 每页20/50/100条记录
- 排序功能: 按姓名、注册时间、最后登录排序
- 快速跳转: 支持跳转到指定页码

**测试用例**:
```
TC-USER-LIST-001: 用户列表显示
前置条件: 系统中有多个用户
测试步骤:
1. 登录管理后台
2. 进入用户管理页面
预期结果: 正确显示用户列表，包含头像、姓名、部门、状态等信息

TC-USER-LIST-002: 用户搜索功能
前置条件: 用户在用户管理页面
测试步骤:
1. 在搜索框输入用户姓名"张三"
2. 点击搜索按钮
预期结果: 显示姓名包含"张三"的用户，其他用户隐藏

TC-USER-LIST-003: 部门筛选功能
前置条件: 用户在用户管理页面
测试步骤:
1. 选择"技术部"部门筛选
2. 观察列表变化
预期结果: 仅显示技术部的用户

TC-USER-LIST-004: 批量停用用户
前置条件: 用户列表中有多个正常状态用户
测试步骤:
1. 勾选多个用户复选框
2. 点击"批量停用"按钮
3. 确认操作
预期结果: 选中用户状态变为"已停用"，显示操作成功提示

TC-USER-LIST-005: 用户信息导出
前置条件: 用户在用户管理页面
测试步骤:
1. 设置筛选条件
2. 点击"导出Excel"按钮
预期结果: 下载包含筛选结果的Excel文件
```

### 2.2 用户详细信息管理

**功能描述**: 查看和编辑用户的详细信息

**基本信息编辑**:
- 用户头像: 上传和修改用户头像
- 真实姓名: 修改用户真实姓名
- 用户名: 修改登录用户名(唯一性检查)
- 企业邮箱: 修改企业邮箱地址
- 手机号码: 修改手机号码
- 性别: 选择性别
- 生日: 设置生日
- 入职时间: 设置入职日期

**组织信息编辑**:
- 所属部门: 选择或修改所属部门
- 职位名称: 设置职位
- 汇报对象: 设置直接上级
- 员工编号: 设置员工工号
- 办公地址: 设置办公室位置

**账号设置**:
- 账号状态: 正常/停用/锁定
- 密码重置: 重置登录密码
- 权限设置: 设置用户权限级别
- 登录限制: 设置登录IP限制
- 会话管理: 强制下线所有会话

**安全设置**:
- 双因素认证: 启用/禁用2FA
- 密码策略: 设置密码复杂度要求
- 登录通知: 设置异地登录通知
- 数据权限: 设置数据访问权限

**操作日志**:
- 登录记录: 显示登录历史
- 操作记录: 显示用户操作日志
- 权限变更: 显示权限变更记录
- 信息修改: 显示信息修改历史

**测试用例**:
```
TC-USER-DETAIL-001: 用户信息编辑
前置条件: 管理员在用户详情页面
测试步骤:
1. 修改用户姓名为"李四"
2. 修改所属部门为"市场部"
3. 点击保存按钮
预期结果: 用户信息更新成功，列表中显示新信息

TC-USER-DETAIL-002: 密码重置功能
前置条件: 管理员在用户详情页面
测试步骤:
1. 点击"重置密码"按钮
2. 设置新密码
3. 确认重置
预期结果: 密码重置成功，用户收到密码重置通知

TC-USER-DETAIL-003: 账号停用功能
前置条件: 用户账号状态为正常
测试步骤:
1. 将账号状态改为"停用"
2. 保存设置
预期结果: 用户无法登录，显示账号已停用

TC-USER-DETAIL-004: 权限设置功能
前置条件: 管理员在用户详情页面
测试步骤:
1. 修改用户权限级别
2. 保存设置
预期结果: 用户权限更新，下次登录生效
```

### 2.3 用户邀请功能

**功能描述**: 管理员可以邀请新用户加入企业通讯系统

**邀请方式**:
- 邮箱邀请: 通过邮箱发送邀请链接
- 批量邀请: 批量导入邮箱地址邀请
- 邀请码生成: 生成邀请码供用户注册
- 二维码邀请: 生成二维码邀请

**邀请信息设置**:
- 被邀请人邮箱: 必填，接收邀请的邮箱
- 被邀请人姓名: 可选，预设姓名
- 所属部门: 必选，指定加入的部门
- 职位信息: 可选，预设职位
- 邀请消息: 可选，自定义邀请消息
- 有效期设置: 设置邀请链接有效期

**邀请流程**:
1. 管理员填写邀请信息
2. 系统生成邀请链接
3. 发送邀请邮件
4. 被邀请人点击链接
5. 完成注册流程
6. 管理员审核激活

**邀请管理**:
- 邀请列表: 查看所有邀请记录
- 邀请状态: 已发送/已接受/已过期/已拒绝
- 重新发送: 重新发送邀请邮件
- 撤销邀请: 撤销未接受的邀请
- 邀请统计: 统计邀请成功率

**邀请邮件模板**:
- 邮件标题: 可自定义邮件标题
- 邮件内容: 包含企业信息和邀请链接
- 企业Logo: 在邮件中显示企业Logo
- 联系信息: 包含管理员联系方式

**批量邀请功能**:
- Excel导入: 支持Excel文件批量导入
- 模板下载: 提供标准导入模板
- 数据验证: 验证邮箱格式和重复性
- 进度显示: 显示批量邀请进度
- 结果报告: 显示邀请成功和失败统计

**邀请码管理**:
- 生成邀请码: 生成唯一邀请码
- 使用限制: 设置使用次数限制
- 有效期管理: 设置邀请码有效期
- 使用统计: 统计邀请码使用情况

**测试用例**:
```
TC-INVITE-001: 单个用户邀请
前置条件: 管理员在用户邀请页面
测试步骤:
1. 输入被邀请人邮箱"newuser@company.com"
2. 输入姓名"新用户"
3. 选择部门"技术部"
4. 点击"发送邀请"按钮
预期结果: 邀请邮件发送成功，邀请列表中显示新记录

TC-INVITE-002: 邀请邮箱格式验证
前置条件: 管理员在用户邀请页面
测试步骤:
1. 输入无效邮箱格式"invalid-email"
2. 点击"发送邀请"按钮
预期结果: 显示"邮箱格式不正确"错误提示

TC-INVITE-003: 重复邀请检查
前置条件: 已邀请过某个邮箱
测试步骤:
1. 再次邀请相同邮箱
2. 点击"发送邀请"按钮
预期结果: 显示"该邮箱已被邀请"提示

TC-INVITE-004: 批量邀请功能
前置条件: 管理员准备了包含10个邮箱的Excel文件
测试步骤:
1. 点击"批量邀请"按钮
2. 上传Excel文件
3. 确认导入
预期结果: 显示导入进度，完成后显示成功邀请数量

TC-INVITE-005: 邀请链接有效性
前置条件: 已发送邀请邮件
测试步骤:
1. 被邀请人点击邮件中的邀请链接
2. 观察页面跳转
预期结果: 跳转到注册页面，邀请信息自动填充

TC-INVITE-006: 邀请过期处理
前置条件: 邀请链接已过期
测试步骤:
1. 被邀请人点击过期的邀请链接
2. 观察页面显示
预期结果: 显示"邀请链接已过期"提示页面

TC-INVITE-007: 撤销邀请功能
前置条件: 有未接受的邀请记录
测试步骤:
1. 在邀请列表中选择某个邀请
2. 点击"撤销邀请"按钮
3. 确认撤销
预期结果: 邀请状态变为"已撤销"，邀请链接失效

TC-INVITE-008: 邀请码生成功能
前置条件: 管理员在邀请码管理页面
测试步骤:
1. 设置邀请码有效期为7天
2. 设置使用次数限制为10次
3. 点击"生成邀请码"按钮
预期结果: 生成唯一邀请码，显示二维码和分享链接

TC-INVITE-009: 邀请统计功能
前置条件: 系统中有多条邀请记录
测试步骤:
1. 进入邀请统计页面
2. 选择时间范围
3. 查看统计数据
预期结果: 显示邀请发送数、接受数、成功率等统计信息

TC-INVITE-010: 邀请邮件模板自定义
前置条件: 管理员在邮件模板设置页面
测试步骤:
1. 修改邮件标题模板
2. 修改邮件内容模板
3. 上传企业Logo
4. 保存设置
预期结果: 邮件模板更新成功，新邀请使用新模板
```

## 3. 部门管理模块

### 3.1 部门组织架构管理

**功能描述**: 管理企业的部门组织架构，支持多级部门结构

**组织架构显示**:
- 树形结构: 以树形结构显示部门层级
- 部门信息: 显示部门名称、描述、负责人
- 人员统计: 显示部门人数和在线人数
- 子部门: 显示下级部门数量
- 操作按钮: 添加、编辑、删除、移动部门

**部门基本信息**:
- 部门名称: 部门的正式名称
- 部门代码: 部门的唯一标识码
- 部门描述: 部门职能和业务描述
- 部门负责人: 指定部门主管
- 上级部门: 设置部门层级关系
- 部门类型: 正式部门/临时部门/虚拟部门
- 成立时间: 部门成立日期
- 办公地址: 部门办公位置

**部门操作功能**:
- 创建部门: 创建新的部门
- 编辑部门: 修改部门信息
- 删除部门: 删除空部门
- 移动部门: 调整部门层级关系
- 合并部门: 合并多个部门
- 拆分部门: 拆分大部门

**人员管理**:
- 部门成员: 查看部门所有成员
- 添加成员: 将用户加入部门
- 移除成员: 将用户移出部门
- 转移成员: 将成员转移到其他部门
- 设置主管: 指定部门负责人

**权限设置**:
- 部门权限: 设置部门级别权限
- 数据权限: 设置部门数据访问权限
- 管理权限: 设置部门管理员权限

**测试用例**:
```
TC-DEPT-001: 创建部门功能
前置条件: 管理员在部门管理页面
测试步骤:
1. 点击"创建部门"按钮
2. 输入部门名称"产品部"
3. 选择上级部门"技术中心"
4. 输入部门描述
5. 点击"保存"按钮
预期结果: 部门创建成功，在组织架构中显示新部门

TC-DEPT-002: 部门信息编辑
前置条件: 存在可编辑的部门
测试步骤:
1. 点击部门的"编辑"按钮
2. 修改部门名称和描述
3. 更换部门负责人
4. 保存修改
预期结果: 部门信息更新成功，显示修改后的信息

TC-DEPT-003: 部门删除功能
前置条件: 存在无成员的空部门
测试步骤:
1. 选择空部门
2. 点击"删除"按钮
3. 确认删除操作
预期结果: 部门删除成功，从组织架构中移除

TC-DEPT-004: 部门成员管理
前置条件: 部门存在且有成员
测试步骤:
1. 点击部门查看成员列表
2. 添加新成员到部门
3. 移除某个成员
预期结果: 成员变更成功，部门人数统计更新

TC-DEPT-005: 部门层级调整
前置条件: 存在多级部门结构
测试步骤:
1. 选择要移动的部门
2. 拖拽到新的上级部门
3. 确认移动操作
预期结果: 部门层级关系更新，组织架构重新显示
```

## 4. 群组管理模块

### 4.1 群组监控管理

**功能描述**: 监控和管理企业内所有群组的活动和设置

**群组列表显示**:
- 群组头像: 显示群组头像
- 群组名称: 显示群组名称
- 群组类型: 部门群/项目群/临时群/普通群
- 创建者: 显示群组创建者
- 群主信息: 显示当前群主
- 成员数量: 显示群组成员总数
- 活跃度: 显示群组活跃程度
- 创建时间: 显示群组创建时间
- 最后活跃: 显示最后消息时间
- 群组状态: 正常/已归档/已解散

**群组搜索筛选**:
- 关键词搜索: 按群组名称搜索
- 类型筛选: 按群组类型筛选
- 创建者筛选: 按创建者筛选
- 活跃度筛选: 按活跃程度筛选
- 时间筛选: 按创建时间筛选
- 状态筛选: 按群组状态筛选

**群组管理操作**:
- 查看详情: 查看群组详细信息
- 成员管理: 管理群组成员
- 设置管理: 修改群组设置
- 消息监控: 查看群组消息记录
- 归档群组: 归档不活跃群组
- 解散群组: 强制解散群组
- 转移群主: 转移群主权限

**群组统计分析**:
- 消息统计: 统计群组消息数量
- 活跃统计: 统计成员活跃度
- 文件统计: 统计群组文件数量
- 增长趋势: 显示群组增长趋势

**测试用例**:
```
TC-GROUP-MANAGE-001: 群组列表查看
前置条件: 系统中存在多个群组
测试步骤:
1. 进入群组管理页面
2. 查看群组列表
预期结果: 显示所有群组信息，包含名称、类型、成员数等

TC-GROUP-MANAGE-002: 群组搜索功能
前置条件: 管理员在群组管理页面
测试步骤:
1. 在搜索框输入群组名称
2. 点击搜索按钮
预期结果: 显示匹配的群组，其他群组隐藏

TC-GROUP-MANAGE-003: 群组解散功能
前置条件: 存在可解散的群组
测试步骤:
1. 选择要解散的群组
2. 点击"解散群组"按钮
3. 确认解散操作
预期结果: 群组解散成功，成员收到解散通知

TC-GROUP-MANAGE-004: 群主转移功能
前置条件: 群组存在且有多个成员
测试步骤:
1. 进入群组详情页面
2. 选择新的群主
3. 确认转移操作
预期结果: 群主权限转移成功，原群主和新群主收到通知
```

## 5. 系统设置模块

### 5.1 企业信息配置

**功能描述**: 配置企业的基本信息和系统参数

**企业基本信息**:
- 企业名称: 设置企业正式名称
- 企业Logo: 上传企业Logo图片
- 企业简介: 编写企业简介
- 联系地址: 设置企业地址
- 联系电话: 设置企业电话
- 企业邮箱: 设置企业邮箱
- 企业网站: 设置企业官网
- 统一社会信用代码: 设置企业代码

**系统参数配置**:
- 系统名称: 自定义系统名称
- 系统版本: 显示当前系统版本
- 时区设置: 设置系统时区
- 语言设置: 设置系统默认语言
- 日期格式: 设置日期显示格式
- 货币格式: 设置货币显示格式

**功能开关配置**:
- 用户注册: 开启/关闭用户注册
- 邮箱验证: 开启/关闭邮箱验证
- 手机验证: 开启/关闭手机验证
- 文件上传: 开启/关闭文件上传
- 存储策略配置:
  - 开发环境: 本地文件系统存储
  - 测试环境: MinIO对象存储
  - 生产环境: CDN存储服务（具体服务商待定）
- 存储路径配置: 通过环境变量 STORAGE_TYPE 控制
- 群组创建: 开启/关闭群组创建
- 外部分享: 开启/关闭外部分享

**安全策略配置**:
- 密码策略: 设置密码复杂度要求
- 登录策略: 设置登录安全策略
- 会话策略: 设置会话超时时间
- IP白名单: 设置IP访问白名单
- 操作日志: 开启/关闭操作日志

**测试用例**:
```
TC-SYSTEM-CONFIG-001: 企业信息设置
前置条件: 管理员在系统设置页面
测试步骤:
1. 修改企业名称
2. 上传新的企业Logo
3. 更新企业简介
4. 保存设置
预期结果: 企业信息更新成功，在系统各处显示新信息

TC-SYSTEM-CONFIG-002: 密码策略设置
前置条件: 管理员在安全策略页面
测试步骤:
1. 设置密码最小长度为8位
2. 要求包含大小写字母和数字
3. 保存策略
预期结果: 新用户注册和密码修改时应用新策略

TC-SYSTEM-CONFIG-003: 功能开关控制
前置条件: 管理员在功能配置页面
测试步骤:
1. 关闭用户注册功能
2. 保存设置
预期结果: 用户无法进行新用户注册
```

## 6. 数据统计模块

### 6.1 用户统计分析

**功能描述**: 统计和分析用户相关的数据指标

**用户概览统计**:
- 总用户数: 显示系统总用户数
- 活跃用户数: 显示活跃用户数量
- 新增用户数: 显示新注册用户数
- 在线用户数: 显示当前在线用户
- 用户增长率: 计算用户增长百分比

**用户活跃度分析**:
- 日活跃用户: 每日活跃用户统计
- 周活跃用户: 每周活跃用户统计
- 月活跃用户: 每月活跃用户统计
- 活跃度趋势: 显示活跃度变化趋势
- 用户留存率: 计算用户留存情况

**用户行为分析**:
- 登录频次: 统计用户登录频次
- 使用时长: 统计用户使用时长
- 功能使用: 统计各功能使用情况
- 设备分布: 统计用户设备类型
- 地域分布: 统计用户地域分布

**部门用户统计**:
- 部门用户数: 各部门用户数量
- 部门活跃度: 各部门活跃程度
- 部门增长: 各部门用户增长

### 6.2 消息统计分析

**功能描述**: 统计和分析消息相关的数据指标

**消息概览统计**:
- 总消息数: 显示系统总消息数
- 今日消息数: 显示今日消息数量
- 消息增长率: 计算消息增长百分比
- 平均消息长度: 计算平均消息长度

**消息类型统计**:
- 文本消息: 文本消息数量和占比
- 图片消息: 图片消息数量和占比
- 文件消息: 文件消息数量和占比
- 语音消息: 语音消息数量和占比
- 视频消息: 视频消息数量和占比

**消息趋势分析**:
- 消息时间分布: 按小时统计消息分布
- 消息日趋势: 显示每日消息趋势
- 消息周趋势: 显示每周消息趋势
- 消息月趋势: 显示每月消息趋势

**群组消息统计**:
- 群组消息数: 各群组消息数量
- 群组活跃度: 各群组活跃程度
- 热门群组: 最活跃的群组排行

### 6.3 存储统计分析

**功能描述**: 统计和分析存储相关的数据指标

**存储概览**:
- 总存储空间: 显示系统总存储空间
- 已用存储: 显示已使用存储空间
- 可用存储: 显示剩余存储空间
- 存储使用率: 计算存储使用百分比

**文件类型统计**:
- 图片文件: 图片文件数量和大小
- 文档文件: 文档文件数量和大小
- 音频文件: 音频文件数量和大小
- 视频文件: 视频文件数量和大小
- 其他文件: 其他文件数量和大小

**存储增长分析**:
- 存储增长趋势: 显示存储增长曲线
- 每日增长: 每日存储增长量
- 预测分析: 预测存储空间需求

**前端数据模型映射**:
```javascript
// 数据模型映射 - src/models/admin.js

// 用户数据模型映射
export const mapUserData = (apiResponse) => {
  return {
    // 基本信息映射
    id: apiResponse.id,
    username: apiResponse.username,
    email: apiResponse.email,
    name: apiResponse.name,
    avatar: apiResponse.avatar || '/default-avatar.png',
    phone: apiResponse.phone || '',
    
    // 状态信息映射
    status: {
      value: apiResponse.status,
      label: getStatusLabel(apiResponse.status),
      color: getStatusColor(apiResponse.status)
    },
    
    // 在线状态映射
    onlineStatus: {
      value: apiResponse.online_status,
      label: getOnlineStatusLabel(apiResponse.online_status),
      lastSeen: apiResponse.last_seen ? new Date(apiResponse.last_seen) : null
    },
    
    // 部门信息映射
    department: {
      id: apiResponse.department_id,
      name: apiResponse.department_name,
      path: apiResponse.department_path
    },
    
    // 权限信息映射
    permissions: apiResponse.permissions || [],
    role: {
      id: apiResponse.role_id,
      name: apiResponse.role_name,
      level: apiResponse.role_level
    },
    
    // 时间信息映射
    createdAt: new Date(apiResponse.created_at),
    updatedAt: new Date(apiResponse.updated_at),
    lastLoginAt: apiResponse.last_login_at ? new Date(apiResponse.last_login_at) : null,
    
    // 统计信息映射
    stats: {
      messageCount: apiResponse.message_count || 0,
      loginCount: apiResponse.login_count || 0,
      activeHours: apiResponse.active_hours || 0
    }
  };
};

// 用户列表数据映射
export const mapUserListData = (apiResponse) => {
  return {
    users: apiResponse.data.map(mapUserData),
    pagination: {
      current: apiResponse.current_page,
      total: apiResponse.total,
      pageSize: apiResponse.per_page,
      totalPages: apiResponse.last_page
    },
    filters: apiResponse.filters || {},
    summary: {
      totalUsers: apiResponse.total,
      activeUsers: apiResponse.active_count || 0,
      onlineUsers: apiResponse.online_count || 0,
      newUsers: apiResponse.new_count || 0
    }
  };
};

// 系统状态数据映射
export const mapSystemStatusData = (apiResponse) => {
  return {
    server: {
      status: apiResponse.server_status,
      uptime: apiResponse.server_uptime,
      version: apiResponse.server_version,
      lastRestart: apiResponse.last_restart ? new Date(apiResponse.last_restart) : null
    },
    database: {
      status: apiResponse.db_status,
      connections: apiResponse.db_connections,
      responseTime: apiResponse.db_response_time
    },
    websocket: {
      status: apiResponse.ws_status,
      connections: apiResponse.ws_connections,
      rooms: apiResponse.ws_rooms
    },
    performance: {
      cpuUsage: apiResponse.cpu_usage,
      memoryUsage: apiResponse.memory_usage,
      diskUsage: apiResponse.disk_usage
    }
  };
};

// 辅助函数
function getStatusLabel(status) {
  const statusMap = {
    'active': '正常',
    'inactive': '停用',
    'pending': '待激活',
    'locked': '锁定',
    'deleted': '已删除'
  };
  return statusMap[status] || '未知';
}

function getStatusColor(status) {
  const colorMap = {
    'active': 'success',
    'inactive': 'warning',
    'pending': 'info',
    'locked': 'danger',
    'deleted': 'danger'
  };
  return colorMap[status] || 'default';
}

function getOnlineStatusLabel(status) {
  const statusMap = {
    'online': '在线',
    'offline': '离线',
    'away': '离开',
    'busy': '忙碌'
  };
  return statusMap[status] || '未知';
}
```

**测试用例**:
```
TC-STATS-001: 用户统计查看
前置条件: 系统中有用户数据
测试步骤:
1. 进入数据统计页面
2. 查看用户统计模块
预期结果: 正确显示用户总数、活跃用户数等统计信息

TC-STATS-002: 统计时间筛选
前置条件: 管理员在统计页面
测试步骤:
1. 选择"最近7天"时间范围
2. 查看统计数据变化
预期结果: 统计数据更新为最近7天的数据

TC-STATS-003: 统计数据导出
前置条件: 管理员在统计页面
测试步骤:
1. 选择要导出的统计数据
2. 点击"导出报表"按钮
预期结果: 下载包含统计数据的Excel文件
```

## 7. 系统监控模块

### 7.1 系统状态监控

**功能描述**: 实时监控系统运行状态和性能指标

**系统概览**:
- 系统状态: 显示系统运行状态
- 运行时间: 显示系统运行时长
- 系统版本: 显示当前系统版本
- 最后重启: 显示最后重启时间

**性能监控**:
- CPU使用率: 实时显示CPU使用情况
- 内存使用率: 实时显示内存使用情况
- 磁盘使用率: 显示磁盘空间使用情况
- 网络流量: 显示网络流量统计

**服务状态**:
- 数据库状态: 显示数据库连接状态
- 缓存状态: 显示Redis缓存状态
- 文件服务: 显示文件存储服务状态
- WebSocket: 显示实时通讯服务状态

**WebSocket实时监控实现**:
```javascript
// WebSocket监控客户端 - src/utils/adminWebSocket.js
import io from 'socket.io-client';
import { ElMessage } from 'element-plus';

class AdminWebSocketClient {
  constructor() {
    this.socket = null;
    this.reconnectAttempts = 0;
    this.maxReconnectAttempts = 5;
    this.reconnectInterval = 3000;
    this.isConnected = false;
    this.listeners = new Map();
  }

  // 连接WebSocket
  connect() {
    const token = localStorage.getItem('admin_token');
    if (!token) {
      console.warn('Admin token not found, cannot connect to WebSocket');
      return;
    }

    this.socket = io(process.env.VITE_WEBSOCKET_URL || 'http://localhost:3002', {
      auth: {
        token,
        type: 'admin'
      },
      transports: ['websocket'],
      timeout: 10000
    });

    this.setupEventListeners();
  }

  // 设置事件监听
  setupEventListeners() {
    // 连接成功
    this.socket.on('connect', () => {
      console.log('Admin WebSocket connected');
      this.isConnected = true;
      this.reconnectAttempts = 0;
      this.emit('admin:connection:status', { connected: true });
    });

    // 连接断开
    this.socket.on('disconnect', (reason) => {
      console.log('Admin WebSocket disconnected:', reason);
      this.isConnected = false;
      this.emit('admin:connection:status', { connected: false, reason });
      
      if (reason === 'io server disconnect') {
        // 服务器主动断开，需要重新连接
        this.reconnect();
      }
    });

    // 连接错误
    this.socket.on('connect_error', (error) => {
      console.error('Admin WebSocket connection error:', error);
      this.emit('admin:connection:error', { error: error.message });
      this.reconnect();
    });

    // 系统状态更新
    this.socket.on('admin:system:status', (data) => {
      this.emit('admin:system:status', data);
    });

    // 在线用户统计
    this.socket.on('admin:users:online', (data) => {
      this.emit('admin:users:online', data);
    });

    // 消息统计
    this.socket.on('admin:messages:stats', (data) => {
      this.emit('admin:messages:stats', data);
    });

    // 用户操作日志
    this.socket.on('admin:user:activity', (data) => {
      this.emit('admin:user:activity', data);
    });

    // 系统告警
    this.socket.on('admin:system:alert', (data) => {
      this.emit('admin:system:alert', data);
      ElMessage.warning(`系统告警: ${data.message}`);
    });
  }

  // 重连机制
  reconnect() {
    if (this.reconnectAttempts >= this.maxReconnectAttempts) {
      console.error('Max reconnection attempts reached');
      ElMessage.error('WebSocket连接失败，请刷新页面重试');
      return;
    }

    this.reconnectAttempts++;
    console.log(`Attempting to reconnect... (${this.reconnectAttempts}/${this.maxReconnectAttempts})`);
    
    setTimeout(() => {
      this.connect();
    }, this.reconnectInterval * this.reconnectAttempts);
  }

  // 订阅事件
  on(event, callback) {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, []);
    }
    this.listeners.get(event).push(callback);
  }

  // 取消订阅
  off(event, callback) {
    if (this.listeners.has(event)) {
      const callbacks = this.listeners.get(event);
      const index = callbacks.indexOf(callback);
      if (index > -1) {
        callbacks.splice(index, 1);
      }
    }
  }

  // 触发事件
  emit(event, data) {
    if (this.listeners.has(event)) {
      this.listeners.get(event).forEach(callback => {
        try {
          callback(data);
        } catch (error) {
          console.error('Error in WebSocket event callback:', error);
        }
      });
    }
  }

  // 发送消息
  send(event, data) {
    if (this.socket && this.isConnected) {
      this.socket.emit(event, data);
    } else {
      console.warn('WebSocket not connected, cannot send message');
    }
  }

  // 断开连接
  disconnect() {
    if (this.socket) {
      this.socket.disconnect();
      this.socket = null;
      this.isConnected = false;
    }
  }

  // 获取连接状态
  getConnectionStatus() {
    return {
      connected: this.isConnected,
      reconnectAttempts: this.reconnectAttempts
    };
  }
}

// 创建全局实例
const adminWebSocket = new AdminWebSocketClient();
export default adminWebSocket;
```

**告警监控**:
- 系统告警: 显示系统告警信息
- 性能告警: 显示性能异常告警
- 错误告警: 显示系统错误告警
- 告警历史: 查看历史告警记录

### 7.2 操作日志管理

**功能描述**: 记录和管理系统操作日志

**日志类型**:
- 登录日志: 记录用户登录操作
- 操作日志: 记录用户操作行为
- 系统日志: 记录系统运行日志
- 错误日志: 记录系统错误信息
- 安全日志: 记录安全相关事件

**日志信息**:
- 操作时间: 记录操作发生时间
- 操作用户: 记录操作用户信息
- 操作类型: 记录操作类型
- 操作内容: 记录具体操作内容
- IP地址: 记录操作来源IP
- 用户代理: 记录浏览器信息
- 操作结果: 记录操作成功或失败

**日志查询**:
- 时间筛选: 按时间范围筛选日志
- 用户筛选: 按操作用户筛选
- 类型筛选: 按日志类型筛选
- 关键词搜索: 按关键词搜索日志
- 结果筛选: 按操作结果筛选

**日志管理**:
- 日志导出: 导出日志到文件
- 日志清理: 清理过期日志
- 日志备份: 备份重要日志
- 日志统计: 统计日志数据

## 8. 企业级功能管理

### 8.1 数据备份与恢复管理

**功能描述**: 管理系统数据备份和恢复操作

**备份管理**:
- 备份任务创建: 创建定时或手动备份任务
- 备份进度监控: 实时监控备份进度
- 备份历史查看: 查看历史备份记录
- 备份文件管理: 管理备份文件存储
- 备份策略配置: 配置备份策略和保留期

**恢复管理**:
- 数据恢复操作: 从备份恢复数据
- 恢复进度监控: 监控恢复进度
- 选择性恢复: 选择要恢复的数据类型
- 恢复验证: 验证恢复数据完整性

**API调用实现**:
```javascript
// 备份管理API - src/api/backup.js
import apiClient from './config';

// 创建备份任务
export const createBackupTask = async (backupData) => {
  try {
    const response = await apiClient.post('/api/admin/backup/create', {
      type: backupData.type, // 'full' | 'incremental'
      description: backupData.description,
      schedule: backupData.schedule
    });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '创建备份任务失败');
  }
};

// 获取备份列表
export const getBackupList = async (params) => {
  try {
    const response = await apiClient.get('/api/admin/backup/list', { params });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '获取备份列表失败');
  }
};

// 恢复数据
export const restoreData = async (restoreData) => {
  try {
    const response = await apiClient.post('/api/admin/backup/restore', {
      backupId: restoreData.backupId,
      targetTime: restoreData.targetTime,
      selective: restoreData.selective
    });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '数据恢复失败');
  }
};
```

### 8.2 多租户管理

**功能描述**: 管理多租户系统的租户信息和资源配额

**租户管理**:
- 租户创建: 创建新的租户
- 租户信息编辑: 编辑租户基本信息
- 租户状态管理: 启用/禁用租户
- 租户删除: 删除租户及其数据

**资源配额管理**:
- 用户数量限制: 设置租户最大用户数
- 存储空间限制: 设置存储空间配额
- 带宽限制: 设置网络带宽限制
- 功能权限控制: 控制租户可用功能

**API调用实现**:
```javascript
// 多租户管理API - src/api/tenant.js
import apiClient from './config';

// 创建租户
export const createTenant = async (tenantData) => {
  try {
    const response = await apiClient.post('/api/admin/tenants', {
      name: tenantData.name,
      domain: tenantData.domain,
      plan: tenantData.plan,
      maxUsers: tenantData.maxUsers,
      features: tenantData.features
    });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '创建租户失败');
  }
};

// 更新租户配额
export const updateTenantQuota = async (tenantId, quotaData) => {
  try {
    const response = await apiClient.put(`/api/admin/tenants/${tenantId}/quota`, {
      maxUsers: quotaData.maxUsers,
      maxStorage: quotaData.maxStorage,
      maxBandwidth: quotaData.maxBandwidth,
      features: quotaData.features
    });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '更新租户配额失败');
  }
};

// 获取租户列表
export const getTenantList = async (params) => {
  try {
    const response = await apiClient.get('/api/admin/tenants', { params });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '获取租户列表失败');
  }
};
```

### 8.3 错误码管理

#### 8.3.1 错误码列表页面

**页面功能**:
- 显示所有错误码及其多语言配置
- 支持按错误码、分类、语言筛选
- 支持批量导入/导出错误码配置
- 支持错误码启用/禁用状态管理

**页面布局**:
```vue
<template>
  <div class="error-code-management">
    <!-- 搜索筛选区域 -->
    <div class="filter-section">
      <el-form :inline="true">
        <el-form-item label="错误码">
          <el-input v-model="searchForm.code" placeholder="输入错误码" />
        </el-form-item>
        <el-form-item label="分类">
          <el-select v-model="searchForm.category" placeholder="选择分类">
            <el-option label="用户相关" value="user" />
            <el-option label="消息相关" value="message" />
            <el-option label="群组相关" value="group" />
            <el-option label="系统相关" value="system" />
          </el-select>
        </el-form-item>
        <el-form-item label="状态">
          <el-select v-model="searchForm.status" placeholder="选择状态">
            <el-option label="启用" value="active" />
            <el-option label="禁用" value="inactive" />
          </el-select>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="searchErrorCodes">搜索</el-button>
          <el-button @click="resetSearch">重置</el-button>
        </el-form-item>
      </el-form>
    </div>

    <!-- 操作按钮区域 -->
    <div class="action-section">
      <el-button type="primary" @click="showAddDialog">新增错误码</el-button>
      <el-button type="success" @click="exportErrorCodes">导出配置</el-button>
      <el-button type="warning" @click="showImportDialog">导入配置</el-button>
      <el-button type="info" @click="syncToCache">同步缓存</el-button>
    </div>

    <!-- 错误码列表 -->
    <el-table :data="errorCodes" stripe>
      <el-table-column prop="code" label="错误码" width="100" />
      <el-table-column prop="category" label="分类" width="120">
        <template #default="{ row }">
          <el-tag :type="getCategoryTagType(row.category)">{{ getCategoryName(row.category) }}</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="中文描述" width="200">
        <template #default="{ row }">
          {{ row.messages.zh || '-' }}
        </template>
      </el-table-column>
      <el-table-column label="英文描述" width="200">
        <template #default="{ row }">
          {{ row.messages.en || '-' }}
        </template>
      </el-table-column>
      <el-table-column prop="httpStatus" label="HTTP状态码" width="120" />
      <el-table-column label="状态" width="100">
        <template #default="{ row }">
          <el-switch 
            v-model="row.active" 
            @change="toggleErrorCodeStatus(row)"
            active-text="启用"
            inactive-text="禁用"
          />
        </template>
      </el-table-column>
      <el-table-column label="更新时间" width="180">
        <template #default="{ row }">
          {{ formatDate(row.updatedAt) }}
        </template>
      </el-table-column>
      <el-table-column label="操作" width="150" fixed="right">
        <template #default="{ row }">
          <el-button size="small" @click="editErrorCode(row)">编辑</el-button>
          <el-button size="small" type="danger" @click="deleteErrorCode(row)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <el-pagination
      v-model:current-page="pagination.page"
      v-model:page-size="pagination.size"
      :total="pagination.total"
      :page-sizes="[10, 20, 50, 100]"
      layout="total, sizes, prev, pager, next, jumper"
      @size-change="handleSizeChange"
      @current-change="handleCurrentChange"
    />
  </div>
</template>
```

#### 8.3.2 错误码编辑对话框

**功能特性**:
- 支持新增/编辑错误码
- 多语言文本配置（中文、英文、日文、韩文）
- 错误码分类管理
- HTTP状态码关联
- 实时预览错误信息格式

**对话框组件**:
```vue
<template>
  <el-dialog 
    v-model="dialogVisible" 
    :title="isEdit ? '编辑错误码' : '新增错误码'"
    width="800px"
    @close="resetForm"
  >
    <el-form :model="errorCodeForm" :rules="formRules" ref="formRef" label-width="120px">
      <el-row :gutter="20">
        <el-col :span="12">
          <el-form-item label="错误码" prop="code">
            <el-input 
              v-model="errorCodeForm.code" 
              placeholder="如: 10001"
              :disabled="isEdit"
            />
          </el-form-item>
        </el-col>
        <el-col :span="12">
          <el-form-item label="HTTP状态码" prop="httpStatus">
            <el-select v-model="errorCodeForm.httpStatus" placeholder="选择HTTP状态码">
              <el-option label="200 - 成功" :value="200" />
              <el-option label="400 - 请求错误" :value="400" />
              <el-option label="401 - 未授权" :value="401" />
              <el-option label="403 - 禁止访问" :value="403" />
              <el-option label="404 - 未找到" :value="404" />
              <el-option label="429 - 请求过多" :value="429" />
              <el-option label="500 - 服务器错误" :value="500" />
            </el-select>
          </el-form-item>
        </el-col>
      </el-row>
      
      <el-form-item label="错误分类" prop="category">
        <el-select v-model="errorCodeForm.category" placeholder="选择错误分类">
          <el-option label="用户相关 (10000-19999)" value="user" />
          <el-option label="消息相关 (20000-29999)" value="message" />
          <el-option label="群组相关 (30000-39999)" value="group" />
          <el-option label="文件相关 (40000-49999)" value="file" />
          <el-option label="系统相关 (90000-99999)" value="system" />
        </el-select>
      </el-form-item>

      <!-- 多语言配置 -->
      <el-divider content-position="left">多语言配置</el-divider>
      
      <el-form-item label="中文描述" prop="messages.zh">
        <el-input 
          v-model="errorCodeForm.messages.zh" 
          type="textarea" 
          :rows="2"
          placeholder="输入中文错误描述"
        />
      </el-form-item>
      
      <el-form-item label="英文描述" prop="messages.en">
        <el-input 
          v-model="errorCodeForm.messages.en" 
          type="textarea" 
          :rows="2"
          placeholder="Enter English error description"
        />
      </el-form-item>
      
      <el-form-item label="日文描述">
        <el-input 
          v-model="errorCodeForm.messages.ja" 
          type="textarea" 
          :rows="2"
          placeholder="日本語のエラー説明を入力"
        />
      </el-form-item>
      
      <el-form-item label="韩文描述">
        <el-input 
          v-model="errorCodeForm.messages.ko" 
          type="textarea" 
          :rows="2"
          placeholder="한국어 오류 설명 입력"
        />
      </el-form-item>

      <!-- 预览区域 -->
      <el-divider content-position="left">响应预览</el-divider>
      <el-form-item label="响应预览">
        <el-card class="preview-card">
          <pre>{{ getResponsePreview() }}</pre>
        </el-card>
      </el-form-item>
      
      <el-form-item label="启用状态">
        <el-switch 
          v-model="errorCodeForm.active" 
          active-text="启用"
          inactive-text="禁用"
        />
      </el-form-item>
    </el-form>
    
    <template #footer>
      <el-button @click="dialogVisible = false">取消</el-button>
      <el-button type="primary" @click="saveErrorCode" :loading="saving">保存</el-button>
    </template>
  </el-dialog>
</template>
```

#### 8.3.3 错误码管理API

**获取错误码列表**:
```javascript
// GET /api/admin/error-codes
const getErrorCodes = async (params) => {
  const response = await apiClient.get('/api/admin/error-codes', { params });
  return response.data;
};
```

**创建错误码**:
```javascript
// POST /api/admin/error-codes
const createErrorCode = async (errorCodeData) => {
  const response = await apiClient.post('/api/admin/error-codes', errorCodeData);
  return response.data;
};
```

**更新错误码**:
```javascript
// PUT /api/admin/error-codes/{code}
const updateErrorCode = async (code, errorCodeData) => {
  const response = await apiClient.put(`/api/admin/error-codes/${code}`, errorCodeData);
  return response.data;
};
```

**删除错误码**:
```javascript
// DELETE /api/admin/error-codes/{code}
const deleteErrorCode = async (code) => {
  const response = await apiClient.delete(`/api/admin/error-codes/${code}`);
  return response.data;
};
```

**同步缓存**:
```javascript
// POST /api/admin/error-codes/sync-cache
const syncErrorCodeCache = async () => {
  const response = await apiClient.post('/api/admin/error-codes/sync-cache');
  return response.data;
};
```

#### 8.3.4 批量导入导出功能

**导出错误码配置**:
```javascript
const exportErrorCodes = async () => {
  try {
    const response = await apiClient.get('/api/admin/error-codes/export', {
      responseType: 'blob'
    });
    
    const blob = new Blob([response.data], { 
      type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' 
    });
    const url = window.URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `error-codes-${new Date().toISOString().split('T')[0]}.xlsx`;
    link.click();
    window.URL.revokeObjectURL(url);
  } catch (error) {
    ElMessage.error('导出失败');
  }
};
```

**导入错误码配置**:
```javascript
const importErrorCodes = async (file) => {
  const formData = new FormData();
  formData.append('file', file);
  
  try {
    const response = await apiClient.post('/api/admin/error-codes/import', formData, {
      headers: {
        'Content-Type': 'multipart/form-data'
      }
    });
    
    ElMessage.success(`导入成功，共处理 ${response.data.total} 条记录`);
    return response.data;
  } catch (error) {
    ElMessage.error('导入失败: ' + error.message);
    throw error;
  }
};
```

### 8.4 国际化管理

**功能描述**: 管理系统多语言支持和本地化设置

**语言包管理**:
- 语言包上传: 上传新的语言包文件
- 翻译编辑: 在线编辑翻译内容
- 翻译审核: 审核翻译质量
- 语言包发布: 发布语言包到生产环境

**本地化配置**:
- 支持语言设置: 配置系统支持的语言
- 默认语言设置: 设置系统默认语言
- 时区配置: 配置支持的时区
- 日期格式配置: 配置日期显示格式

### 8.4 审计与合规管理

**功能描述**: 管理系统审计日志和合规性要求

**审计日志管理**:
- 审计日志查看: 查看详细的审计日志
- 审计报告生成: 生成审计报告
- 合规性检查: 检查系统合规性
- 数据保留策略: 配置数据保留策略

**合规性功能**:
- GDPR合规: 支持GDPR数据保护要求
- 数据删除权: 用户数据删除功能
- 数据导出权: 用户数据导出功能
- 隐私设置: 用户隐私设置管理

**API调用实现**:
```javascript
// 审计管理API - src/api/audit.js
import apiClient from './config';

// 获取审计日志
export const getAuditLogs = async (params) => {
  try {
    const response = await apiClient.get('/api/admin/audit/logs', { params });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '获取审计日志失败');
  }
};

// 生成审计报告
export const generateAuditReport = async (reportData) => {
  try {
    const response = await apiClient.post('/api/admin/audit/report', {
      startTime: reportData.startTime,
      endTime: reportData.endTime,
      reportType: reportData.reportType,
      format: reportData.format
    });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '生成审计报告失败');
  }
};

// 数据保留策略配置
export const updateRetentionPolicy = async (policyData) => {
  try {
    const response = await apiClient.put('/api/admin/retention/policy', {
      messageRetentionDays: policyData.messageRetentionDays,
      fileRetentionDays: policyData.fileRetentionDays,
      logRetentionDays: policyData.logRetentionDays,
      autoCleanup: policyData.autoCleanup
    });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '更新保留策略失败');
  }
};
```

### 8.5 企业集成管理

**功能描述**: 管理企业系统集成和第三方服务

**SSO集成管理**:
- SSO配置: 配置单点登录服务
- LDAP集成: 配置LDAP目录服务
- OAuth配置: 配置OAuth认证
- 认证测试: 测试认证配置

**Webhook管理**:
- Webhook创建: 创建Webhook配置
- 事件订阅: 配置订阅的事件类型
- 回调测试: 测试Webhook回调
- 日志查看: 查看Webhook调用日志

**API管理**:
- API密钥管理: 管理第三方API密钥
- 接口限流配置: 配置API调用限制
- 接口监控: 监控API调用情况
- 接口文档: 查看API接口文档

### 8.6 高级监控与告警

**功能描述**: 高级系统监控和智能告警管理

**性能监控**:
- 实时性能指标: 实时显示系统性能
- 历史趋势分析: 分析性能历史趋势
- 性能报告: 生成性能分析报告
- 瓶颈识别: 自动识别性能瓶颈

**智能告警**:
- 告警规则配置: 配置智能告警规则
- 告警级别设置: 设置告警严重级别
- 告警通知渠道: 配置多种通知方式
- 告警抑制: 配置告警抑制规则

**API调用实现**:
```javascript
// 监控告警API - src/api/monitoring.js
import apiClient from './config';

// 获取系统指标
export const getSystemMetrics = async (timeRange) => {
  try {
    const response = await apiClient.get('/api/admin/metrics/system', {
      params: { timeRange }
    });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '获取系统指标失败');
  }
};

// 获取应用指标
export const getApplicationMetrics = async (timeRange) => {
  try {
    const response = await apiClient.get('/api/admin/metrics/application', {
      params: { timeRange }
    });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '获取应用指标失败');
  }
};

// 配置告警规则
export const createAlertRule = async (ruleData) => {
  try {
    const response = await apiClient.post('/api/admin/alerts/rules', {
      name: ruleData.name,
      metric: ruleData.metric,
      condition: ruleData.condition,
      threshold: ruleData.threshold,
      severity: ruleData.severity,
      notifications: ruleData.notifications
    });
    return response.data;
  } catch (error) {
    throw new Error(error.response?.data?.message || '创建告警规则失败');
  }
};
```

**测试用例**:
```
TC-MONITOR-001: 系统状态查看
前置条件: 管理员在系统监控页面
测试步骤:
1. 查看系统概览信息
2. 观察性能监控数据
预期结果: 正确显示系统状态、CPU、内存等信息

TC-LOG-001: 操作日志查询
前置条件: 系统中有操作日志记录
测试步骤:
1. 进入操作日志页面
2. 设置时间筛选条件
3. 搜索特定用户的操作
预期结果: 显示符合条件的操作日志记录

TC-LOG-002: 日志导出功能
前置条件: 管理员在日志管理页面
测试步骤:
1. 设置导出条件
2. 点击"导出日志"按钮
预期结果: 下载包含日志数据的文件
```

## 📊 性能要求

### 响应时间要求
- 页面加载时间: ≤ 2秒
- 数据查询响应: ≤ 500ms
- 操作提交响应: ≤ 300ms
- 统计报表生成: ≤ 3秒
- 文件上传处理: ≤ 1秒

### 并发性能要求
- 同时在线管理员: ≥ 50人
- 并发操作处理: ≥ 100次/秒
- 数据库连接数: ≥ 200个
- 文件上传并发: ≥ 20个

### 数据处理要求
- 用户数据处理: ≥ 10万条记录
- 消息数据查询: ≥ 100万条记录
- 统计数据计算: ≤ 5秒
- 批量操作处理: ≥ 1000条/次

## 🔒 安全要求

### 访问安全
- 强制HTTPS: 所有访问必须使用HTTPS
- 会话管理: 安全的会话管理机制
- 权限控制: 严格的权限验证
- IP限制: 支持IP白名单限制

### 数据安全
- 数据加密: 敏感数据加密存储
- 传输加密: 数据传输加密
- 备份安全: 数据备份加密
- 日志安全: 操作日志完整记录

### 操作安全
- 双因素认证: 支持2FA认证
- 操作确认: 重要操作二次确认
- 权限分离: 关键权限分离
- 审计跟踪: 完整的审计跟踪

## 🎨 UI/UX设计规范

### 设计风格
- **主色调**: #1890FF (蓝色)
- **辅助色**: #52C41A (绿色), #FAAD14 (橙色), #FF4D4F (红色)
- **中性色**: #F0F0F0 (浅灰), #8C8C8C (中灰), #262626 (深灰)
- **背景色**: #FAFAFA (页面背景), #FFFFFF (内容背景)
- **字体**: 系统默认字体，优先使用苹方、微软雅黑
- **圆角**: 统一使用6px圆角
- **阴影**: 使用柔和阴影增强层次感

### 布局规范
- **侧边栏**: 固定宽度200px，深色背景
- **顶部导航**: 固定高度64px，白色背景
- **内容区域**: 自适应宽度，最小宽度1000px
- **卡片间距**: 统一使用16px间距
- **表格行高**: 统一使用48px行高

### 组件规范
- **按钮**: 主要按钮使用主色调，次要按钮使用中性色
- **表单**: 统一使用Element Plus组件
- **表格**: 统一样式和交互规范
- **弹窗**: 统一的弹窗样式和动画
- **图标**: 使用Element Plus图标库

### 交互规范
- **响应时间**: 所有交互响应时间 ≤ 100ms
- **反馈**: 所有操作提供明确的反馈
- **确认**: 危险操作需要二次确认
- **加载**: 超过1秒的操作显示加载状态
- **错误**: 友好的错误提示和处理

## 📱 浏览器兼容性

### 支持的浏览器
- **Chrome**: 90+ (推荐)
- **Firefox**: 88+
- **Safari**: 14+
- **Edge**: 90+

### 分辨率支持
- **最小分辨率**: 1366x768
- **推荐分辨率**: 1920x1080
- **最大分辨率**: 4K支持

### 响应式设计
- **桌面端**: 主要适配目标
- **平板端**: 基本功能支持
- **移动端**: 不作为主要目标

---

**文档版本**: v1.0  
**最后更新**: 2025年10月  
**文档状态**: 开发就绪