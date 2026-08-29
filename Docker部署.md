# Docker 部署（方式三：推荐）

后端无需本机安装 JDK（编译在 Maven 容器内完成）；前端**如需重新构建**则需 Node（`vue/dist` 已存在时可直接跳过构建步骤）。所有部署文件集中在 `deploy/` 目录，每个组件一个独立 compose 文件（自包含：服务/端口/卷/健康检查），由总入口 `docker-compose.yaml`（`include` 聚合）编排——**既可一键部署全部组件，也可单独部署单个组件**：

```
deploy/
├── docker-compose.yaml          # 总入口：include 聚合所有组件
├── docker-compose.mysql.yaml     # MySQL（公共组件，宿主机 3306）
├── docker-compose.app.yaml       # 应用（宿主机 8080）
└── Dockerfile                   # 应用多阶段构建（build context = 项目根）
```

## 一键部署全部组件

```bash
# 0. 首次部署：先创建 MySQL 外部数据卷（只需执行一次；compose 声明 external: true，卷不存在 up 会直接报错）
docker volume create spring-boot-demo-mysql-data

# 1. 构建前端（输出 vue/dist，部署时挂载进容器 /app/frontend）
cd vue
npm run build

# 2. 一键部署全部组件（在 deploy/ 目录执行）
cd deploy
docker compose up -d --build
```

浏览器访问 **http://localhost:8080**。

> 应用容器自动激活 **prod profile**（`static-locations: file:/app/frontend/,classpath:/static/`，前端从挂载卷读取，jar 内不含前端）；MySQL 数据持久化在外部命名卷 `spring-boot-demo-mysql-data`（`external: true`，compose 不管理其生命周期，容器重建不丢数据，首次部署需先执行上面的第 0 步创建）。
>
> **首次启动时序**：MySQL 容器首次初始化（建库/建用户）约需 30s，期间应用会等待连接就绪（Hikari `initialization-fail-timeout: 60s`），无需干预；之后重启 MySQL 秒级就绪。
>
> **改前端只需**：`cd vue && npm run build`，刷新浏览器即生效，无需重建后端镜像/重启容器。
>
> **端口规划**：生产宿主机 应用 `8080`（容器内 8080）；MySQL 用标准端口 `3306`（公共组件，本地开发/其他项目共用）；本地开发 后端 `9090`（dev profile，H2，无数据库端口）/ 前端 Vite `5173`。

## 常用命令（在 deploy/ 目录执行）

```bash
docker compose up -d --build              # 一键部署全部
docker compose ps                         # 查看所有容器
docker compose logs -f spring-boot-demo   # 跟踪应用日志
docker compose down                       # 停止并移除全部容器（数据卷保留）
```

> ⚠️ `down -v` 不会删除 MySQL 外部卷（`external: true`），如需清空数据手动执行 `docker volume rm spring-boot-demo-mysql-data`。

## 单独部署单个组件

```bash
docker compose -f docker-compose.mysql.yaml up -d   # 只启动 MySQL
docker compose -f docker-compose.mysql.yaml down    # 停止 MySQL 容器
docker compose -f docker-compose.app.yaml up -d     # 只启动应用
docker compose -f docker-compose.app.yaml down      # 停止应用容器
```

## 新增组件三步（如 Redis、RabbitMQ 等中间件）

1. 在 `deploy/` 新建 `docker-compose.<组件>.yaml`（自包含：服务/端口/卷/健康检查，端口映射到宿主机）
2. 在 `deploy/docker-compose.yaml` 的 `include` 列表加一行
3. `cd deploy && docker compose up -d` 即可，也可单独 `-f docker-compose.<组件>.yaml up -d`

> **组件间通信**：不建共享网络，所有组件通过「宿主机地址:端口」互通——公共组件映射标准端口到宿主机（MySQL 3306、Redis 6379…），应用容器内用 `host.docker.internal` 访问宿主机（compose 的 `extra_hosts: host-gateway` 已配好，见 app yaml）。组件 yaml 互不引用、无强耦合；即使中间件不在 Docker 里（宿主机原生进程），应用也能照常连接。
>
> 单独 `-f` 部署时其他组件的容器会报 orphan 警告，属正常，勿加 `--remove-orphans`（会误删）。

## 工作原理（deploy/Dockerfile 多阶段构建）

1. **maven:3.9-eclipse-temurin-21** — `./mvnw package` 编译后端（仅后端代码）
2. **eclipse-temurin:21-jre-alpine** — 仅运行 `java -jar`，镜像最小化

前端产物**不打进镜像**：`vue/` 下 `npm run build` 输出 `vue/dist`，由 compose 挂载到容器 `/app/frontend`，Spring 通过 `file:` 路径读取（见 application-prod.yaml）。

## 注意事项

- **使用 DBeaver / Navicat 等客户端连接 MySQL**：宿主机 `localhost:3306`，库 `springboot_demo`，用户 `springboot` / 密码 `springboot123`（或 root / `root123`）。认证插件已改为 `mysql_native_password`——MySQL 8 默认 `caching_sha2_password` 会让 JDBC 客户端报 `Public Key Retrieval is not allowed`；若连接其他 MySQL 实例遇到该错误，在连接设置里加 `allowPublicKeyRetrieval=true` 即可（本项目 app 的 JDBC URL 已带此参数）
- **生产模式使用 MySQL**：数据保存在外部卷 `spring-boot-demo-mysql-data`，容器重启/重建不丢数据；compose 不删外部卷，清空数据需手动 `docker volume rm spring-boot-demo-mysql-data`
- 数据库账号密码为 demo 默认值（`root123` / `springboot123`），正式部署务必在 `deploy/docker-compose.mysql.yaml` 中修改
- 首次构建需下载 Maven 依赖、npm 包与 MySQL 镜像，耗时较长属正常
- 两个 compose 文件均已配置 `healthcheck`（应用探测首页 `/`，MySQL 探测 `mysqladmin ping`）与 `restart: unless-stopped`
- 端口冲突时修改对应 compose 文件中 `ports` 的宿主机侧端口（当前生产映射：app `8080:8080`、mysql `3306:3306`）
