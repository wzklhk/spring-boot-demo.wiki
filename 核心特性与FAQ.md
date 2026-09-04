# 核心特性与常见问题

## 认证与权限

- **JWT 无状态认证**：登录返回 token（24h 有效），`/api/**` 携带 `Authorization: Bearer`；token 含 `jti`（唯一）、`sub`（用户名）、`uid`
- **BCrypt 密码**：加密存储、永不随接口返回（`@JsonProperty(WRITE_ONLY)` + 缓存 DTO 脱敏）；认证/改密始终直读 DB
- **登出黑名单**：按 `jti` 加入内存黑名单，当前 token 立即失效；多实例部署需换 Redis（代码留了扩展位）
- **公开注册已下线**：新账号仅 ADMIN 在用户管理创建（可设初始密码，缺省 123456）
- **修改密码**：任意已登录用户可改自己密码（旧密码校验）；更新资料接口不能改密码
- **RBAC 写保护**：用户/角色/权限的创建、更新、删除与分配/移除仅 **ADMIN**（SecurityConfig `hasRole`）；查看类接口任意登录用户可访问，未登录 401、越权 403，均返回 Result JSON
- **角色动态生效**：authorities 每次请求按 DB 加载（user_role → role.code → `ROLE_<CODE>`），改角色后新请求立即生效
- **登录返回角色**：`user.roles` 供前端控制入口显隐（服务端仍强制校验）

## 统一工程规范

- **统一响应**：`Result<T>` = `{code, message, data, errors?}`；分页 `PageResult<T>` = `{list, total, page, size, pages}`
- **全局异常处理**：`@RestControllerAdvice` 把业务异常/参数校验/登录失败统一包装，避免堆栈泄露
- **参数校验**：Jakarta Validation（`@Valid` + `@NotBlank`/`@Email`），失败返回 400 + 字段级 `errors`
- **统一 CRUD 基类**：BaseController → BaseService/BaseServiceImpl → BaseMapper 三层泛型，自动获得 CRUD + 分页 + 条件分页
- **审计**：用户表 `created_by` 记录创建人（SecurityUtils 取当前登录用户名）
- **时间 UTC**：`created_at`/`updated_at` 由 DB 约束维护（UTC），Jackson 输出带 `Z`，前端按本地时区展示

## 数据与持久层

- **RBAC 五表**：user / role / permission + user_role / role_permission；关联分配幂等（唯一约束），删除级联清理
- **权限聚合查询**：MyBatis 多表 join（user→user_role→role→role_permission→permission），返回含来源角色
- **双持久层共存**：JPA + MyBatis 共享同一张 user 表，Service 面向接口，默认 MyBatis（`@Primary`），统一 `/api/user`，前端无感知
- **统一建表**：`schema.sql`（5 张表）+ `data.sql`（admin + ADMIN 角色）启动幂等执行，不依赖 JPA `ddl-auto`；一份 MySQL 方言脚本通吃 dev/prod
- **种子账号**：admin / 123456；permission 表初始为空

## 多级缓存

- **L1 Caffeine + L2 Redis**：Cache Aside（miss 回填），用户/角色/权限与三个派生读模型按实体独立配置容量与 TTL
- **失效驱动**：写库事务提交后（afterCommit）清 L1/删 L2，Redis Pub/Sub 广播让其他 JVM 只清本地 L1；关联表不直接缓存
- **降级**：Redis 异常 fail-open 直读 DB，连续失败自动熔断 30s；可关 `cache.enabled` / `cache.l2.enabled`
- **脱敏**：用户缓存为 UserCacheDto，不含 password；详细见「多级缓存设计」

## 前端与构建

- **Vue 3 + Vite + Element Plus**：hash 路由、中文语言包、Vue 绿主题、axios 统一解包/401 跳登录
- **前端打进 jar**：frontend-maven-plugin 在 `mvn package` 自动完成 Node 安装 → `npm ci` → `vite build`，产物进 `classpath:/static/`，JAR 自包含
- **dev 彩色日志**：dev profile 强制 ANSI（`spring.output.ansi.enabled: always`）；prod 保持纯文本
- **SPA 兜底**：单层前端路由（`/users` 等）forward 到 index.html，hash 路由本身无深链问题

## API 文档与测试

- Knife4j（dev）：`/doc.html` + `/v3/api-docs`；springdoc 2.8.17 + Knife4jCompatConfig 兼容 Spring 6.2
- 集成测试：UserApiTests、CacheIntegrationTests（L1）、CacheRedisIntegrationTests（L2，需本地 Redis）、Knife4jDocsTests

## 常见问题

**Q: 前端 dev server 请求 404？**
A: 确认后端已在 9090 启动（dev profile），Vite 代理将 `/api` 转发到 `http://localhost:9090`。若后端没起来，前端请求会失败而非 404，请先看后端日志。

**Q: 本地 dev 起后端报连不上 MySQL？**
A: dev profile 默认连本机 `localhost:3306/springboot_demo`（springboot / springboot123）。方案：用 `docker compose -f deploy/docker-compose.mysql.yaml up -d` 起项目自带 MySQL；或把 `application-dev.yaml` 中注释的 H2 datasource 段启用（`MODE=MySQL` 兼容，零依赖）。

**Q: 不启 Redis 能跑吗？**
A: 能。L2 缺省开启但 Redis 不可用时 fail-open 直读 DB（日志有告警，连续失败熔断 30s）。想彻底关掉缓存：`--cache.enabled=false`，或 `cache.l2.enabled=false` 只留 L1。

**Q: 缓存数据是新的，查询为什么还是旧值？**
A: 正常写库后事务提交会自动失效缓存；请勿绕过 Service 直改 DB。多实例部署时，L1 失效通过 Redis Pub/Sub 广播同步；单实例不存在跨 JVM 问题。如需彻底排查可先 `cache.enabled=false` 验证。

**Q: 如何创建新账号？**
A: 公开注册已下线。用 admin 登录后在「用户管理」页点新建（初始密码 6-64 位，缺省 123456），或调 `POST /api/user`（需 ADMIN token）。

**Q: 端口被占用？**
A: 后端端口在 `application-dev.yaml` / `application-prod.yaml` 的 `server.port` 修改（公共默认 8080）；前端端口在 `vue/vite.config.js` 的 `server.port` 修改。

**Q: 前端构建产物被 git 忽略？**
A: 是的。`spring-boot/src/main/resources/static/*` 与 `vue/node_modules/`（旧 `vue/dist/` 兼容）均被根 `.gitignore` 忽略（static 保留 `.gitkeep`）。Maven 构建会自动生成产物并打进 jar，无需提交。

**Q: 单独启动 MySQL 容器会建表吗？**
A: 不会。MySQL 容器只建库建账号；表由 Spring Boot 应用启动时执行 `schema.sql` / `data.sql` 创建（`spring.sql.init.mode: always`）。

**Q: Windows 上 `./mvnw: not found`？**
A: git 检出时若 shell 脚本被转成 CRLF，shebang 会变成 `#!/bin/sh\r`。仓库 `.gitattributes` 已强制 `*.sh`/`mvnw` 为 LF，重新检出即可；Docker 构建内另有 sed 兜底。

**Q: 改了用户角色，为什么前端按钮没变化？**
A: 角色编码在登录时返回并缓存于 localStorage，属于登录时的“快照”；账号被重新分配角色后，需要重新登录才会更新按钮。即使按钮未更新，服务端仍会拒绝非 ADMIN 的写操作（403）。

**Q: H2 控制台还能用吗？**
A: 仅当你启用 `application-dev.yaml` 中注释的 H2 datasource 段后可用（`/h2-console`，URL `jdbc:h2:mem:demodb;MODE=MySQL;NON_KEYWORDS=USER;...`，sa 空密码）；默认 dev 走 MySQL，控制台不可用。