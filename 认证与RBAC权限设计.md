# 认证与 RBAC 权限设计

后端采用 **JWT 无状态认证 + 基于角色的访问控制（RBAC）**。公开注册已下线，账号由 ADMIN 创建；登录成功后一切 `/api/**` 请求携带 `Authorization: Bearer <token>`。

## JWT 认证链路

```
请求带 Authorization: Bearer <token>
  → JwtAuthenticationFilter（OncePerRequestFilter）
      1. 解析 token（jjwt，HS256）
      2. JwtService.isValid：签名/过期校验 + jti 不在黑名单
      3. CustomUserDetailsService.loadUserByUsername：按用户名直读 DB
         → 角色编码映射 authorities：role.code → ROLE_<CODE>（如 ADMIN → ROLE_ADMIN）
      4. 写入 SecurityContext（无状态，session 不落库）
  → 授权规则匹配（SecurityConfig）→ 命中 /api/**
  → 未携带/无效 token → 401（Result JSON）
  → 越权写操作 → 403（Result JSON）
```

- token claims：`jti`（每次签发 UUID，保证唯一）、`sub`=用户名、`uid`=用户 id、`iat`、`exp`
- 有效期 24h（`jwt.expiration=86400`，可配）；签名密钥来自 `jwt.secret`（默认值仅开发用，**生产必须用 `JWT_SECRET` 环境变量覆盖**，HS256 要求 ≥ 32 字节）
- **登出**：`POST /api/auth/logout` 把当前 token 的 `jti` 加入**内存黑名单**（ConcurrentHashMap）；黑名单重启即清空（代码注释注明生产可换 Redis）
- 角色/authorities 每次请求按当前 DB 数据重新加载（不经缓存），改角色后新请求立即生效；**无需重新登录即可看到权限变化**

## 授权规则（SecurityConfig）

| 规则 | 路径/方法 | 权限 |
|------|-----------|------|
| 登录/登出 | `POST /api/auth/login`、`POST /api/auth/logout` | 公开（logout 无 token 为 no-op） |
| 开发工具 | `/h2-console/**`、Knife4j/Swagger（`/doc.html`、`/swagger-ui/**`、`/v3/api-docs/**`、`/webjars/**`） | 公开（prod 文档整体禁用） |
| 静态资源/SPA | `/`、`/index.html`、`/assets/**`、favicon | 公开（页面数据经 /api 携带 token 获取） |
| 创建 | `POST /api/user`、`POST /api/role`、`POST /api/permission` | **仅 ADMIN** |
| 角色/权限分配 | `POST /api/user/*/role`、`POST /api/user/*/role/*`、`POST /api/role/*/permission`、`POST /api/role/*/permission/*` | **仅 ADMIN** |
| 更新 | `PUT /api/user/*`、`PUT /api/role/*`、`PUT /api/permission/*` | **仅 ADMIN** |
| 删除 | `DELETE /api/user/*`、`DELETE /api/user/*/role*`、`DELETE /api/role/*`、`DELETE /api/role/*/permission*`、`DELETE /api/permission/*` | **仅 ADMIN** |
| 其余 /api/** | 查看类（用户/角色/权限详情、列表、关联查询）、`POST /api/auth/password`、`DELETE /api/auth/account` | 任意**已登录**用户 |
| 其他路径 | SPA 单层路由（`/users` 等） | 放行（前端路由接管） |

> 设计取舍：**查看类接口只要求登录，不要求具体权限**；“能否修改”由角色 ADMIN 控制（ADMIN 拥有全部查看/修改能力）。细粒度 permission 表数据保留在 RBAC 模型中（可扩展为方法级鉴权），当前 Spring Security 仅用 `hasRole("ADMIN")` 做写控制。

## 登录响应与前端控制

登录成功返回：

```json
{
  "code": 200,
  "message": "登录成功",
  "data": {
    "token": "eyJ...",
    "tokenType": "Bearer",
    "expiresIn": 86400,
    "user": { "id": 1, "username": "admin", "email": "admin@example.com", "roles": ["ADMIN"] }
  }
}
```

- `roles` 为角色编码（去掉 `ROLE_` 前缀），前端据此隐藏/显示“新建/编辑/删除”入口（`canManage = roles.includes('ADMIN')`）
- **前端隐藏只是体验优化，真正的强制在服务端**（SecurityConfig），直接调接口非 ADMIN 会收到 403

## 密码安全

- 密码统一 **BCrypt** 加密存储（Spring Security `BCryptPasswordEncoder`），数据库不存明文
- 实体 `@JsonProperty(access = WRITE_ONLY)`：可接收请求，**永不参与序列化返回**；缓存 DTO（`UserCacheDto`）同样不含 password
- ADMIN 创建用户时可传初始密码（6-64 位），缺省 **123456**
- 改密走独立接口 `POST /api/auth/password`（旧密码校验 + 新密码 6-64 位 + 新旧不能相同），更新用户资料接口**不能改密码**
- 认证/改密路径始终直读 DB（不读缓存），缓存里也从不放密码

## 账号生命周期

| 操作 | 说明 |
|------|------|
| 登录 | 校验用户名密码 → 签发 JWT |
| 修改密码 | 任意已登录用户改自己密码（旧密码验证身份） |
| 退出登录 | token 的 jti 进黑名单，当前 token 立即失效（同一用户其他 token 不受影响） |
| 注销账号 | 删除当前用户及其 user_role 关联（级联） |
| 创建账号 | 仅 ADMIN，可设初始密码；用户名/邮箱唯一 |
| 禁止自助注册 | `/api/auth/register` 已下线，调用将 404/被拒绝 |

## 审计

- 创建用户时把当前登录用户名写入 `user.created_by`（`SecurityUtils.currentUsername()` 从 SecurityContext 读取；种子/系统创建为 NULL）
- 用户/角色/权限的更新、删除、分配接口均在 SecurityConfig 层限流到 ADMIN

## 401 / 403 的 JSON 约定

Spring Security 的认证失败与授权拒绝由 `SecurityConfig` 统一写 JSON（不重定向到 /login）：

```json
{ "code": 401, "message": "未登录或 token 已失效" }
{ "code": 403, "message": "无权访问" }
```

业务错误与参数校验由 `GlobalExceptionHandler` 处理（400 + Result），详见「API接口」。