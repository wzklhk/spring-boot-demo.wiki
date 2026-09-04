# FastAPI 复刻版（fastapi-app/）

`fastapi-app/` 是 Java 后端的 Python 复刻：FastAPI + SQLAlchemy 2.x（ORM + 原生 SQL）+ PyJWT + bcrypt，由 uv 管理。它复刻了 Java 版的“双持久层 + RBAC + JWT”设计，响应统一为 `{code, message, data, errors?}`；**但近期 Java 版新增/调整的功能并未全部同步**，差异见下文表格。

## 快速开始

```bash
cd fastapi-app
uv sync                                    # 安装依赖（uv 管理）
uv run python -m app.seed                  # 可选：初始化种子数据（admin/123456 + ADMIN/OPERATOR + 6 条权限）
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

- Swagger UI：<http://localhost:8000/docs>（对应 Java 版 knife4j `/doc.html`）
- OpenAPI JSON：<http://localhost:8000/openapi.json>（对应 `/v3/api-docs`）
- 健康检查：<http://localhost:8000/api/health>
- 默认数据库：SQLite 文件 `fastapi_demo.db`（对应 Java H2/MySQL 的零配置选项；`DATABASE_URL` 可切 MySQL/PostgreSQL）
- 配置环境变量：`JWT_SECRET` / `JWT_EXPIRATION` / `DATABASE_URL`（见 `app/config.py`）

## 接口清单

**认证** `/api/auth`
- `POST /register` → 201，注册即登录（**Java 版已下线自助注册**）
- `POST /login` → 返回 token（Java 版还返回角色列表，FastAPI 版没有）
- `POST /logout`（需 token）→ jti 进内存黑名单
- `DELETE /account`（需 token）→ 注销当前账号

**用户（ORM 版）** `/api/user`（需登录）
- `POST /query`（统一分页查询，VO 非空字段为等值条件，`{}` 即普通分页）
- `GET /{user_id}`、`POST /`、`PUT /{user_id}`、`DELETE /{user_id}`

**用户（原生 SQL 版）** `/api/mybatis/user`（需登录）
- `GET /{user_id}`、`GET /username/{username}`、`POST /`、`PUT /{user_id}`、`DELETE /{user_id}`

**角色 / 权限** `/api/role`、`/api/permission`（需登录）
- `POST /query` + 标准 CRUD；code 唯一校验

**RBAC 关联**（需登录）
- `GET/POST/DELETE /api/user/{user_id}/role[/{role_id}]`
- `GET/POST/DELETE /api/role/{role_id}/permission[/{permission_id}]`
- `GET /api/user/{user_id}/permission`（多表 join 聚合，含角色来源）

## 与 Java 版的差异（截至 2026-09）

| 能力 | Spring Boot（Java） | FastAPI 复刻版 |
|------|---------------------|----------------|
| 公开注册 | 已下线（仅 ADMIN 建号） | 仍开放 `/api/auth/register` |
| 修改密码 | `POST /api/auth/password` | **未提供** |
| 登录返回 | token + 用户摘要 + `roles` 角色列表 | token + id/username/email（无 roles） |
| 角色写权限 | SecurityConfig 仅 ADMIN 可写，其余角色只读 | 仅校验登录，**未做角色限制** |
| MyBatis 用户接口 | 与 JPA 合并为统一 `/api/user`（Service 多态，默认 MyBatis） | 拆成 `/api/user`（ORM）与 `/api/mybatis/user`（原生 SQL）两个前缀 |
| 多级缓存 | L1 Caffeine + L2 Redis | **未实现**（直接读写 DB） |
| 时间戳 | DB 约束维护 + UTC 输出带 `Z` | SQLAlchemy `server_default`/`onupdate`（Python 侧填充语义接近，输出细节未完全对齐） |
| 表结构 | schema.sql/data.sql 启动幂等执行 | `Base.metadata.create_all` + 可选 `seed.py` |

相同点：统一 Result 包装、BCrypt 密码永不出现在响应、JWT（sub/uid/jti + 内存登出黑名单）、创建时用户名/邮箱/code 查重、删除级联清理关联表、参数校验错误 400 + `errors`、密码错误 401 不暴露细节、未传密码默认 `123456`。

> ⚠️ `fastapi-app/README.md` 声称“接口与 Java 版完全一致”，目前与最新 Java 版已存在上述偏差；复刻版主要用于演示“同一套接口语义可用另一技术栈实现”，以实际代码为准。