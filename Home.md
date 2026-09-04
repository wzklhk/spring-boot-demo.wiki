# Spring Boot Demo Wiki

一个**前后端分离**的全栈示例项目（monorepo 单仓库）的详细文档中心：

- **`spring-boot/`** — Spring Boot 3.5.16（Java 21）后端：JWT + RBAC 权限、JPA + MyBatis 双持久层、多级缓存、Knife4j 文档
- **`vue/`** — Vue 3 + Vite + Element Plus 前端（hash 路由，登录后首页 / 用户管理两个页面）
- **`fastapi-app/`** — FastAPI（Python 3.11 + uv）复刻版后端，接口与 Java 版大体一致
- **`deploy/`** — Docker 部署：应用 + MySQL + Redis，docker compose 编排

## 核心特性速览

- **认证**：JWT 无状态登录（24h 有效）、BCrypt 密码、登出按 `jti` 进黑名单；**公开注册已下线**，新账号由 ADMIN 在用户管理中创建
- **RBAC 权限**：user / role / permission + user_role / role_permission 五表模型；配置类写操作仅 **ADMIN**，其他角色只读（查看类接口任意登录用户可访问）
- **双持久层**：JPA 与 MyBatis 共享同一张表，Service 面向接口多态，默认 MyBatis 实现（`@Primary`），接口路径统一
- **多级缓存**：L1 Caffeine + L2 Redis（Cache Aside），写后事件驱动失效，跨 JVM 用 Redis Pub/Sub 广播；Redis 不可用时自动降级直读 DB
- **统一建表**：启动时幂等执行 `schema.sql` + `data.sql`（MySQL 方言一份脚本通吃 dev/prod），不依赖 JPA `ddl-auto`
- **前端打进 jar**：Maven 构建时由 `frontend-maven-plugin` 自动完成 Node 安装、`npm ci`、`vite build`，产物进入 `classpath:/static/`，JAR 自包含
- **时间约定**：`created_at` / `updated_at` 由数据库约束维护（UTC），Jackson 统一输出带 `Z` 的 ISO-8601 时间

## 快速上手摘要

```bash
# 本地开发（dev，默认连本机 MySQL，需先启动 MySQL；H2 可切，见「快速开始」）
cd deploy
docker compose -f docker-compose.mysql.yaml up -d   # MySQL（dev 默认数据源）
docker compose -f docker-compose.redis.yaml up -d   # 可选：Redis 缺省会自动降级，可不启
cd ../spring-boot && ./mvnw spring-boot:run        # 后端 → http://localhost:9090

# 前端热更新（另开终端）
cd vue && npm ci && npm run dev                     # 前端 → http://localhost:5173
```

```bash
# Docker 一键部署（prod：应用 + MySQL + Redis）
docker volume create spring-boot-demo-mysql-data    # 首次部署执行一次
cd deploy && docker compose up -d --build           # 应用 8080 / MySQL 3306 / Redis 6379
```

首次访问使用默认管理员 **admin / 123456** 登录（不支持自行注册，新账号由管理员在用户管理中创建）。

## 导航

| 页面 | 内容 |
|------|------|
| [[技术栈与项目结构]] | 技术栈一览、仓库目录纲要、后端包结构 |
| [[快速开始]] | 环境要求、Profile 与数据源说明、本地开发 / 单 jar / Docker |
| [[Docker部署]] | docker compose 一键部署（应用 + MySQL + Redis） |
| [[数据库设计]] | 五张表结构、约束、种子数据与 UTC 时间约定 |
| [[双持久层设计]] | JPA + MyBatis 共存的架构说明 |
| [[认证与RBAC权限设计]] | JWT 认证链路、角色加载、权限规则与审计 |
| [[多级缓存设计]] | L1 Caffeine + L2 Redis、失效广播与降级策略 |
| [[Vue前端]] | 前端工程结构、路由、鉴权与构建 |
| [[FastAPI复刻版]] | Python 版后端的使用、对照与差异 |
| [[API接口]] | 全部 RESTful 接口清单与示例 |
| [[核心特性与FAQ]] | 核心特性汇总与常见问题 |

> 主项目 README 仅保留摘要，详细内容均在本 Wiki。