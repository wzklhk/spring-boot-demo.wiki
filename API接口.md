# API 接口

所有接口返回统一包装：

```json
{ "code": 200, "message": "success", "data": ... }
```

- `code`：`200` 成功 / `201` 创建成功 / `400` 业务或参数错误 / `401` 未登录或 token 失效 / `403` 无权访问
- 参数校验失败时带 `errors` 字段：`{ "code": 400, "message": "参数校验失败", "errors": { "email": "邮箱格式不正确" } }`
- 除登录/登出与文档/静态资源外，`/api/**` 均需 `Authorization: Bearer <token>`
- 时间字段为 **UTC ISO-8601 带 Z**（如 `2026-09-04T04:00:00Z`）；密码永不出现在任何响应中

## 通用约定：统一分页查询

查询类接口合并为**一个 API**：`POST /api/{resource}/query`——请求体传实体 VO，**非空字段作为等值查询条件**，传 `{}` 即普通分页查询。分页参数走 query string：`page` 从 1 起（缺省 1）、`size` 每页条数（缺省 10）。

响应 `data` 为分页结构：

```json
{
  "list": [ ... ],
  "total": 12,
  "page": 1,
  "size": 10,
  "pages": 2
}
```

## 用户接口 `/api/user`

> 统一 CRUD 由 BaseController 提供；Service 面向接口多态（默认 MyBatis 实现），前端无感知。查询返回 UserVO（无密码，含 createdBy）。

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/api/user/query?page=&size=` | 登录 | 统一分页查询：body 传 UserVO（`{}` 即普通分页） |
| GET | `/api/user/{id}` | 登录 | 按 ID 查询 |
| GET | `/api/user/username/{username}` | 登录 | 按用户名精确查询（单条） |
| POST | `/api/user` | **ADMIN** | 创建用户 `{username, email, password?}`（密码缺省 123456，201） |
| PUT | `/api/user/{id}` | **ADMIN** | 更新 `{username, email}`（密码不可经此修改） |
| DELETE | `/api/user/{id}` | **ADMIN** | 删除用户（级联清理用户-角色 + 缓存失效） |

示例——创建用户：

```bash
curl -X POST http://localhost:9090/api/user \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","email":"alice@example.com","password":"alice123"}'
```

```json
{ "code": 201, "message": "创建成功", "data": { "id": 3, "username": "alice", "email": "alice@example.com", "createdBy": "admin", "createdAt": "2026-09-04T04:00:00Z", "updatedAt": "2026-09-04T04:00:00Z" } }
```

## 角色 / 权限接口 `/api/role`、`/api/permission`

结构与用户接口相同（BaseController 统一 CRUD）：

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/api/role/query`、`/api/permission/query` | 登录 | 统一分页查询（RoleVO/PermissionVO） |
| GET | `/api/role/{id}`、`/api/permission/{id}` | 登录 | 按 ID 查询 |
| POST | `/api/role`、`/api/permission` | **ADMIN** | 创建 `{code, name, description?}`（code 唯一） |
| PUT | `/api/role/{id}`、`/api/permission/{id}` | **ADMIN** | 更新（code/name 唯一校验） |
| DELETE | `/api/role/{id}`、`/api/permission/{id}` | **ADMIN** | 删除（级联清理关联 + 缓存失效） |

权限编码约定：`资源:动作`，如 `user:create` / `role:manage`。种子数据只含 ADMIN 角色，permission 初始为空，由管理员创建。

## 认证接口 `/api/auth`

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/api/auth/login` | 公开 | 登录 `{username, password}` → 返回 JWT + 用户摘要（含 roles） |
| POST | `/api/auth/password` | 登录 | 修改自己密码 `{oldPassword, newPassword}`（新密码 6-64 位） |
| POST | `/api/auth/logout` | 公开 | 当前 token 的 jti 进黑名单立即失效（无 token 为 no-op） |
| DELETE | `/api/auth/account` | 登录 | 注销当前账号（级联清理用户-角色） |

**公开注册已下线**：不存在 `/api/auth/register`，新账号只能由 ADMIN 通过 `POST /api/user` 创建。

登录示例：

```bash
curl -X POST http://localhost:9090/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"123456"}'
```

```json
{
  "code": 200,
  "message": "登录成功",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "tokenType": "Bearer",
    "expiresIn": 86400,
    "user": { "id": 1, "username": "admin", "email": "admin@example.com", "roles": ["ADMIN"] }
  }
}
```

后续请求：

```bash
curl http://localhost:9090/api/user/1 -H "Authorization: Bearer <token>"
```

## RBAC 关联接口

RESTful 子资源风格；查看任意登录用户可用，**分配/移除仅 ADMIN**：

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/user/{userId}/role` | 查询用户拥有的角色列表 |
| POST | `/api/user/{userId}/role/{roleId}` | 给用户分配角色（幂等） |
| DELETE | `/api/user/{userId}/role/{roleId}` | 移除用户角色 |
| GET | `/api/role/{roleId}/permission` | 查询角色拥有的权限列表 |
| POST | `/api/role/{roleId}/permission/{permissionId}` | 给角色分配权限（幂等） |
| DELETE | `/api/role/{roleId}/permission/{permissionId}` | 移除角色权限 |
| GET | `/api/user/{userId}/permission` | 用户全部权限（user→role→permission 多表 join，含来源角色） |

删除用户/角色/权限时自动级联清理关联；重复分配幂等返回成功。任何关系写操作后缓存自动失效（见「多级缓存设计」）。

## 错误示例

未登录/过期 token：

```json
{ "code": 401, "message": "未登录或 token 已失效" }
```

非 ADMIN 执行写操作：

```json
{ "code": 403, "message": "无权访问" }
```

业务错误（如用户名已存在、旧密码不正确）：

```json
{ "code": 400, "message": "用户名已存在: alice" }
```

## API 文档（Knife4j）

- dev：http://localhost:9090/doc.html（Knife4j UI），分组：`1-认证模块`、`2-用户与权限管理`
- OpenAPI JSON：http://localhost:9090/v3/api-docs
- 经 Vite dev server 也可访问 http://localhost:5173/doc.html
- prod profile 整体禁用（`springdoc` + `knife4j` 均关闭）