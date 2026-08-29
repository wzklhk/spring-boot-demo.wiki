# API 接口

**列表查询默认分页**：所有返回多条数据的查询接口默认分页——`page` 从 1 起（缺省第 1 页）、`size` 每页条数（缺省 10），响应 `{list, total, page, size, pages}`（外层仍是 `Result` 包装），如 `GET /api/users?page=2&size=5`。

## 用户接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/users` | 分页查询用户（`?page=1&size=10`，缺省第 1 页 10 条） |
| GET | `/api/users/{id}` | 按 ID 查询 |
| GET | `/api/users/username/{username}` | 按用户名精确查询（单条返回） |
| POST | `/api/users` | 创建用户 `{username, email}` |
| PUT | `/api/users/{id}` | 更新用户 |
| DELETE | `/api/users/{id}` | 删除用户（级联清理用户-角色） |

## 认证接口（JWT 登录鉴权）

密码使用 **BCrypt 加密**存储（永不明文/不随接口返回）。登录/注册成功返回 `{token, tokenType, expiresIn, user}`，后续请求在 `Authorization: Bearer <token>` 头携带 token；除 `/api/auth/login|register|logout` 外，所有 `/api/**` 接口都需要有效 token（401 返回 Result 包装的 JSON）。

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/auth/register` | 注册 `{username, email, password}`（密码 ≥6 位，注册即登录） |
| POST | `/api/auth/login` | 登录 `{username, password}`，返回 JWT |
| POST | `/api/auth/logout` | 退出登录（token 加入黑名单立即失效） |
| DELETE | `/api/auth/account` | 注销账号（删除当前用户及角色关联，需登录） |

## RBAC 权限管理接口（用户分权）

经典 RBAC 五表：`users` / `roles` / `permissions` + 关联表 `user_roles` / `role_permissions`。所有接口返回统一 `Result` 包装 `{code, message, data}`。

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/roles` | 角色列表 |
| GET | `/api/roles/{id}` | 角色详情 |
| POST | `/api/roles` | 创建角色 `{code, name, description}`（code 唯一） |
| PUT | `/api/roles/{id}` | 更新角色 |
| DELETE | `/api/roles/{id}` | 删除角色（级联清理关联） |
| GET | `/api/permissions` | 权限列表 |
| GET | `/api/permissions/{id}` | 权限详情 |
| POST | `/api/permissions` | 创建权限 `{code, name, description}`（code 唯一） |
| PUT | `/api/permissions/{id}` | 更新权限 |
| DELETE | `/api/permissions/{id}` | 删除权限（级联清理关联） |
| GET | `/api/users/{userId}/roles` | 查询用户的角色列表 |
| POST | `/api/users/{userId}/roles/{roleId}` | 给用户分配角色（幂等） |
| DELETE | `/api/users/{userId}/roles/{roleId}` | 移除用户角色 |
| GET | `/api/roles/{roleId}/permissions` | 查询角色的权限列表 |
| POST | `/api/roles/{roleId}/permissions/{permissionId}` | 给角色分配权限（幂等） |
| DELETE | `/api/roles/{roleId}/permissions/{permissionId}` | 移除角色权限 |
| GET | `/api/users/{userId}/permissions` | 用户的全部权限（MyBatis 多表 join，含角色来源） |

权限编码约定：`资源:动作`，如 `user:create` / `role:manage`。删除用户/角色/权限时自动清理关联数据；重复分配幂等返回成功。

## API 文档（Knife4j）

- dev profile 启用：http://localhost:9090/doc.html（Swagger UI：/swagger-ui.html）
- OpenAPI JSON：/v3/api-docs
- prod profile 已整体禁用
