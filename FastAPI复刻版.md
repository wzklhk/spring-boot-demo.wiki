# FastAPI 复刻版（fastapi-app/）

`fastapi-app/` 是 Java 后端的 Python 复刻（FastAPI + SQLAlchemy 2.x + PyJWT + bcrypt），接口路径与请求/响应结构和 Java 版**完全一致**，可同端口对比验证（Java dev `9090` / FastAPI `8000`）：

```bash
cd fastapi-app
uv sync                                    # 安装依赖（uv 管理）
uv run python -m app.seed                  # 可选：初始化种子数据（admin/123456 + RBAC）
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

- Swagger UI：http://localhost:8000/docs（对应 Java 版 knife4j `/doc.html`）
- OpenAPI JSON：http://localhost:8000/openapi.json（对应 `/v3/api-docs`）
- 健康检查：http://localhost:8000/api/health
- 完整技术对照与接口清单见 `fastapi-app/README.md`
