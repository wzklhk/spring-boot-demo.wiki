# Vue 前端说明（vue/）

前端为 Vue 3 + Vite + Element Plus，负责登录、首页、用户管理（列表/条件搜索/新建/编辑/删除/修改自己密码）。它是纯展示型 SPA：**数据全部来自后端 `/api`**，前端按登录返回的角色控制入口显隐，最终权限由后端强制。

## 技术依赖

| 依赖 | 说明 |
|------|------|
| vue ^3.5 / vue-router ^4.5 | hash 路由（`/#/users`，深链接刷新不 404） |
| vite ^6 | dev server 5173 + 构建（`outDir` 指向后端 static/） |
| element-plus ^2.9 + icons-vue | UI 组件库 + 图标（中文语言包） |
| axios ^1.7 | HTTP 客户端（拦截器统一带 token / 解包 Result / 401 跳登录） |

## 目录结构

```
vue/
├── package.json            # scripts: dev / build / preview
├── vite.config.js          # dev 代理 9090；build.outDir = ../spring-boot/src/main/resources/static
├── index.html
├── public/favicon.svg
├── dev.sh / build.sh       # 开发启动 / 单独构建辅助脚本
└── src/
    ├── main.js             # 创建应用：Element Plus(zh-cn) + 全局图标 + router
    ├── App.vue             # 主布局：Header + 左侧导航 + Footer；登录页全屏
    ├── router/index.js     # 路由 + 全局守卫
    ├── api/auth.js         # login / changePassword / logout / deleteAccount
    ├── api/user.js         # /api/user 统一分页查询 + CRUD
    ├── utils/auth.js       # localStorage 封装（sb_token / sb_user）
    ├── styles/global.css   # Vue 绿 #41b883 主色 + 深色 header #1a1a2e
    └── views/
        ├── HomeView.vue    # 首页（项目介绍 + 技术栈卡片）
        ├── LoginView.vue   # 登录页（仅登录表单）
        └── UsersView.vue   # 用户管理（列表 + 搜索 + 新建/编辑/删除 + 修改密码）
```

## 路由与守卫

| 路径 | 页面 | 说明 |
|------|------|------|
| `/login` | LoginView | `meta.public`，未登录可访问 |
| `/` | HomeView | 需要登录 |
| `/users` | UsersView | 需要登录 |

全局守卫（`router.beforeEach`）：

- 未登录访问非 public 页 → 跳 `/login?redirect=原路径`
- 已登录访问 `/login` → 自动回 `/`

## 登录态与 HTTP 约定

- 登录成功把 `token` 与 `user`（含 roles）写入 localStorage：`sb_token`、`sb_user`
- `utils/auth.js` 提供 `getToken/setToken/getUser/setUser/clearAuth/isLoggedIn` 封装
- axios 实例 `baseURL: '/api'`，请求拦截器自动加 `Authorization: Bearer <token>`；响应拦截器：
  - `code === 200/201` → 直接返回 `body.data`（调用方拿业务数据）
  - 其他 → `Promise.reject(new Error(body.message))`
  - HTTP 401 → 清登录态并跳 `/login`
- 认证接口：`login` 公开；`changePassword/logout/deleteAccount` 需登录

## 用户管理页（UsersView）

- **列表**：`POST /api/user/query`，body `{}` 即普通分页；URL 参数 `page` / `size`（分页器支持 10/20/50）
- **按用户名搜索**：同接口传 `{ username }` 做等值条件；点“显示全部”清空条件
- **新建/编辑**：弹窗表单；新建可设初始密码（6-64 位 + 确认），编辑只改用户名/邮箱（密码走独立改密）
- **删除**：二次确认后调 `DELETE /api/user/{id}`，后端级联清理用户-角色并失效缓存
- **修改密码**：`POST /api/auth/password`（旧密码 + 新密码 + 确认），修改当前登录账号
- **按钮显隐**：`canManage = user.roles.includes('ADMIN')`——仅 ADMIN 显示新建/编辑/删除；查看与改密所有登录用户可用
- **时间展示**：后端返回 UTC 字符串（带 `Z`），前端 `new Date(...)` 后按浏览器本地时区格式化

> 当前页面标题文案为「用户管理（JPA）」，实际走统一 `/api/user`（默认注入 MyBatis 实现，前端无感知）。

## 开发模式

```bash
cd vue
npm ci
npm run dev        # http://localhost:5173
```

Vite 代理（vite.config.js）：`/api`、`/h2-console`、`/doc.html`、`/swagger-ui`、`/v3/api-docs`、`/webjars` → `http://localhost:9090`（dev 后端）。

## 生产构建（打进 jar）

- `vite.config.js` 的 `build.outDir` = `../spring-boot/src/main/resources/static`（`emptyOutDir: true`）
- 通常不需要手动执行：Maven 构建时 `frontend-maven-plugin` 自动完成 Node 安装 → `npm ci` → `npm run build`
- 单独构建可执行 `vue/build.sh`（等价流程），随后 `./mvnw -Dskip.installnodenpm -Dskip.npm package` 重打 jar
- 产物目录被 `.gitignore` 忽略（保留 `.gitkeep`），不提交进 git

## 主题与布局

- 全局 CSS 变量：Element Plus 主色替换为 Vue 绿 `#41b883`；深色 header `#1a1a2e`
- 主布局：顶部深色 Header（logo + 用户名下拉：邮箱/退出登录 + GitHub 链接）、左侧 220px 菜单（首页/用户管理）、内容区、底部 MIT footer
- 登录页为独立全屏（不套主布局），渐变深色背景
- favicon 为内联 SVG（`public/favicon.svg`）