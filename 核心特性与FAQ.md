# 核心特性与常见问题

## 核心特性

- **统一响应格式**：所有接口返回 `Result` 包装 `{code, message, data}`（`common/Result.java`）
- **JWT 登录鉴权**：注册/登录返回 JWT（24h 有效），`/api/**` 需 `Authorization: Bearer` 头；退出登录 token 进黑名单；密码 BCrypt 加密存储，永不泄露
- **RBAC 用户分权**：角色/权限 CRUD + 用户-角色、角色-权限分配（幂等）+ 用户权限聚合查询（MyBatis join），删除自动级联清理关联
- **参数校验**：`@Valid` + Jakarta Validation（`@NotBlank` / `@Email`），失败返回 400 及字段错误
- **全局异常处理**：`@RestControllerAdvice` 统一捕获，避免堆栈泄露
- **自动时间戳**：`created_at` / `updated_at` 由数据库约束自动维护（`DEFAULT CURRENT_TIMESTAMP` / `ON UPDATE CURRENT_TIMESTAMP`），应用侧（JPA / MyBatis）均不写入，由 Hibernate `@Generated` 回读
- **业务唯一性校验**：用户名、邮箱唯一（两套持久层各自实现）
- **前端主题**：深色 header（#1a1a2e）+ Vue 绿（#41b883）主色 + 左侧导航 + Element Plus 中文语言包
- **前端路由**：hash 模式（URL 形如 `/#/users`），静态托管下深链接刷新不 404
- **dev 彩色日志**：dev profile 强制 ANSI 彩色日志（`spring.output.ansi.enabled: always`）

## 常见问题

**Q: 前端 dev server 请求 404？**
A: 确认后端已在 9090 启动（dev profile），Vite 代理将 `/api` 转发到 `http://localhost:9090`。

**Q: 如何切换到 MySQL？**
A: 激活 prod profile 即可：环境变量 `SPRING_PROFILES_ACTIVE=prod` 或启动参数 `--spring.profiles.active=prod`，连接信息用 `SPRING_DATASOURCE_URL` / `SPRING_DATASOURCE_USERNAME` / `SPRING_DATASOURCE_PASSWORD` 覆盖（默认连本机 3306 的 root/root）。详见「快速开始」的 Profile 配置说明。

**Q: 端口被占用？**
A: 后端端口在 `application.yaml` 的 `server.port` 修改；前端端口在 `vite.config.js` 的 `server.port` 修改。

**Q: 前端构建产物被 git 忽略？**
A: 是的。`vue/dist/`（构建产物）与 `vue/node_modules/`（依赖）均被 gitignore；源码只需提交 `vue/` 源码，部署时执行 `npm run build` 即可。

**Q: 单独启动 MySQL 容器会建表吗？**
A: 不会。MySQL 容器只建库建账号（环境变量），表由 Spring Boot 应用启动时执行 `schema.sql` / `data.sql` 创建（`spring.sql.init`）。

**Q: Windows 上 `./mvnw: not found`？**
A: git 检出时若 shell 脚本被转成 CRLF，shebang 会变成 `#!/bin/sh\r`。仓库已配置 `.gitattributes`（`*.sh`/`mvnw` 强制 LF），重新检出即可；Docker 构建也有 sed 兜底。
