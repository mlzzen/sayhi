# SayHi 聊天应用 - Todo List

> 最后更新：2026-02-09

## 项目结构
```
sayhi/
├── backend-kotlin/    # 主后端：用户系统、业务逻辑、WebSocket 消息
├── backend-go/        # 辅助后端：文件服务（头像/图片上传下载）
├── web/               # Web 前端：React + TypeScript
└── android/           # 安卓客户端（后续）
```

## 技术栈
- **Kotlin 后端：** Spring Boot 3 + WebSocket + Spring Security + JPA
- **Go 后端：** Gin + 文件存储
- **数据库：** PostgreSQL（主存储）+ Redis（缓存/在线状态/近期消息）
- **Web 前端：** React 19 + TypeScript + Vite

---

## Todo

### Phase 1: 用户系统（注册/登录/JWT） ✅ DONE
- [x] 后端：添加 Spring Security, JPA, PostgreSQL, JWT 依赖
- [x] 后端：创建 users 数据表
- [x] 后端：实现用户注册 API
- [x] 后端：实现用户登录 API
- [x] 后端：实现 JWT 认证过滤器
- [x] 前端：创建登录页面
- [x] 前端：创建注册页面
- [x] 前端：实现 AuthContext 状态管理
- [x] 前端：配置路由保护

---

### Phase 2: 好友系统
- [ ] 后端：创建 friendships 数据表
- [ ] 后端：创建 Friendship 实体
- [ ] 后端：创建 FriendshipRepository
- [ ] 后端：实现好友请求 API (POST /api/friends/request)
- [ ] 后端：实现接受/拒绝好友请求 API
- [ ] 后端：实现好友列表 API (GET /api/friends)
- [ ] 后端：实现删除好友 API
- [ ] 前端：创建通讯录页面
- [ ] 前端：创建搜索用户页面
- [ ] 前端：创建好友请求通知组件

---

### Phase 3: 单聊消息（WebSocket） ⭐ 核心
- [ ] 后端：添加 WebSocket, Redis 依赖
- [ ] 后端：创建 messages 数据表
- [ ] 后端：创建 Message 实体
- [ ] 后端：实现 WebSocket STOMP 端点 (/ws/chat)
- [ ] 后端：实现 Redis 在线状态管理
- [ ] 后端：实现消息缓存逻辑
- [ ] 后端：实现历史消息 API
- [ ] 前端：创建聊天列表页面
- [ ] 前端：实现 WebSocket 连接管理
- [ ] 前端：创建聊天窗口组件
- [ ] 前端：实现消息实时渲染

---

### Phase 4: 群聊
- [ ] 后端：创建 groups 数据表
- [ ] 后端：创建 group_members 数据表
- [ ] 后端：修改 messages 表添加 group_id
- [ ] 后端：实现创建群组 API
- [ ] 后端：实现邀请成员 API
- [ ] 后端：实现群消息广播
- [ ] 前端：创建群聊管理页面
- [ ] 前端：复用聊天窗口支持群聊模式

---

### Phase 5: 文件服务（backend-go）
- [ ] 后端 Go：搭建 Gin 框架项目
- [ ] 后端 Go：实现文件上传 API
- [ ] 后端 Go：实现文件下载 API
- [ ] 后端 Go：实现本地文件存储
- [ ] 后端 Kotlin：集成文件服务 URL
- [ ] 前端：实现头像上传功能
- [ ] 前端：实现图片消息发送

---

### Phase 6: Android 客户端
- [ ] 后续单独规划

---

## 服务端口
| 服务 | 端口 |
|------|------|
| backend-kotlin | 8080 |
| backend-go | 8081 |
| web | 5173 |
| PostgreSQL | 5432 |
| Redis | 6379 |

---

## 变更记录
| 日期 | 内容 |
|------|------|
| 2026-02-09 | 初始规划制定 |
| 2026-02-09 | 第一阶段完成 |
| 2026-02-09 | 改为 Todo 格式 |
