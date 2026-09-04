# Docker 部署（方式三：推荐）

后端编译在 Maven 容器内完成，前端由 frontend-maven-plugin 在构建阶段自动构建并打进 jar，**宿主机无需 JDK / Node**。部署文件集中在 `deploy/`，每个组件一个独立 compose 文件（自包含：服务/端口/卷/健康检查），由总入口 `docker-compose.yaml`（`include` 聚合）编排——既可一键部署全部组件，也可单独部署单个组件：

```
deploy/
├── docker-compose.yaml          # 总入口：include 聚合全部组件
├── docker-compose.mysql.yaml    # MySQL 8（宿主机 3306，数据卷 external）
├── docker-compose.redis.yaml    # Redis 7.4（宿主机 6379，AOF 持久化）
├── docker-compose.app.yaml      # 应用（宿主机 8080，prod profile）
└── Dockerfile                   # 多阶段构建（context = 项目根）
```

## 一键部署全部组件

```bash
# 0. 首次部署：创建 MySQL 外部数据卷（只需一次；compose 声明 external: true，卷不存在 up 会直接报错）
docker volume create spring-boot-demo-mysql-data

# 1. 一键部署全部组件（在 deploy/ 目录执行；构建阶段自动 npm ci + vite build + mvn package）
cd deploy
docker compose up -d --build
```

浏览器访问 **<http://localhost:8080>**。

> **端口规划**：应用 `8080`（宿主机 ↔ 容器 8080）；MySQL 标准 `3306`；Redis 标准 `6379`（后两者是公共组件，本地开发/其他项目共用）。
>
> **首次启动时序**：MySQL 容器首次初始化（建库/建账号）约需 30s，期间应用会等待连接就绪（Hikari `initialization-fail-timeout: 60s`）；Redis 秒级就绪。之后重启 MySQL 也秒级就绪。
>
> **改前端**：重新 `docker compose up -d --build` 即可（构建阶段重新执行前端编译并打进新镜像），无需宿主机 Node。
>
> **关闭缓存**：应用缺省开启 L2 Redis 缓存；不启 Redis 应用仍可运行（读 DB 降级，日志告警），只需 `docker compose -f docker-compose.redis.yaml down`。

## 常用命令（在 deploy/ 目录执行）

```bash
docker compose up -d --build              # 一键部署全部
docker compose ps                         # 查看所有容器
docker compose logs -f spring-boot-demo   # 跟踪应用日志
docker compose down                       # 停止并移除全部容器（数据卷保留）
```

> ⚠️ `down -v` 不会删除 MySQL **外部卷**（`external: true`）；如需清空数据手动执行 `docker volume rm spring-boot-demo-mysql-data`。Redis 卷由 compose 管理（非 external），`down -v` 会删除。

## 单独部署单个组件

```bash
docker compose -f docker-compose.mysql.yaml up -d   # 只启动 MySQL
docker compose -f docker-compose.redis.yaml up -d   # 只启动 Redis（多级缓存 L2）
docker compose -f docker-compose.app.yaml up -d     # 只启动应用（依赖 MySQL/Redis 先就绪）

docker compose -f docker-compose.mysql.yaml down    # 停止 MySQL
docker compose -f docker-compose.redis.yaml down    # 停止 Redis
docker compose -f docker-compose.app.yaml down      # 停止应用
```

> 单独 `-f` 部署时其他组件的容器会报 orphan 警告，属正常，勿加 `--remove-orphans`（会误删）。

## 新增组件三步（如 RabbitMQ 等中间件）

1. 在 `deploy/` 新建 `docker-compose.<组件>.yaml`（自包含：服务/端口/卷/健康检查）
2. 在 `deploy/docker-compose.yaml` 的 `include` 列表加一行
3. `cd deploy && docker compose up -d`，也可单独 `-f docker-compose.<组件>.yaml up -d`

> **组件间通信**：不建共享网络，通过「宿主机地址:端口」互通——公共组件映射标准端口到宿主机（MySQL 3306、Redis 6379…），应用容器内用 `host.docker.internal` 访问宿主机（app yaml 已配 `extra_hosts: host-gateway`）。组件 yaml 互不引用、无强耦合；中间件即使跑在宿主机原生进程上，应用也能照常连接。

## 工作原理（deploy/Dockerfile 多阶段构建）

1. **maven:3.9-eclipse-temurin-21**（builder）：
   - 复制 `spring-boot/`（pom、mvnw、src）与 `vue/`
   - 执行 `./mvnw -DskipTests package`：frontend-maven-plugin 自动下载 Node v22.14 → `npm ci` → `vite build`（产物进入后端 `src/main/resources/static`）→ 一并打进 jar
   - 两个防御细节：清空 `MAVEN_CONFIG`（maven 镜像默认值会让 mvnw 报 “Unknown lifecycle phase”）；`sed` 剥掉 mvnw 可能的 CRLF
2. **eclipse-temurin:21-jre-alpine**（runtime）：仅 COPY 单 jar，`java -jar /app/app.jar`

最终 JAR **自包含前端**（`classpath:/static/`），不再挂载外部 `vue/dist`。

## 关键环境变量与健康检查

- 应用容器：`SPRING_PROFILES_ACTIVE=prod`、`SPRING_DATASOURCE_URL=jdbc:mysql://host.docker.internal:3306/springboot_demo?...`、`SPRING_DATASOURCE_USERNAME=springboot`、`SPRING_DATASOURCE_PASSWORD=springboot123`、`REDIS_HOST=host.docker.internal`、`REDIS_PORT=6379`
- 健康检查：应用探测首页 `/`（`/api/**` 需 JWT，探测它会被 401 误判）；MySQL 探测 `mysqladmin ping`；Redis 探测 `redis-cli ping`
- 全部服务 `restart: unless-stopped`

## 注意事项

- **使用 DBeaver / Navicat 等客户端连接 MySQL**：宿主机 `localhost:3306`，库 `springboot_demo`，用户 `springboot` / 密码 `springboot123`（或 root / `root123`）。MySQL 8 默认 `caching_sha2_password` 认证插件，客户端（如 JDBC）若报 `Public Key Retrieval is not allowed`，连接串加 `allowPublicKeyRetrieval=true`（本项目 JDBC URL 已带）或改用 `mysql_native_password`
- **数据持久化**：MySQL 数据在外部命名卷 `spring-boot-demo-mysql-data`（容器重建不丢；compose 不管理其生命周期）；Redis 数据在 managed 卷 `spring-boot-demo-redis-data`（`--appendonly yes` 开启 AOF）
- 数据库账号密码为 demo 默认值，正式部署务必修改 `deploy/docker-compose.mysql.yaml` 与 app 的 `SPRING_DATASOURCE_*`
- 首次构建需下载 Maven 依赖、Node/npm 包与镜像，耗时较长属正常；网络受限时可在宿主机先 `./mvnw package` 生成 target，再调整 Dockerfile 复用
- 端口冲突时修改对应 compose 的宿主机侧端口