**English** | [中文](#chinese)

<a id="top"></a>

# ChatRoom

A small real-time chat application built with Go, React, PostgreSQL, and WebSocket. It is mainly a teaching project: large enough to show the full-stack pieces, small enough to read in a weekend.

![Chat room UI](docs/public/screenshots/chatroom.png)

## What is inside

- JWT access/refresh token rotation and bcrypt password hashing
- WebSocket rooms backed by Go channels and goroutines
- Online-user counts and typing indicators
- Heartbeats and cleanup for slow or disconnected clients
- React 19 frontend written in TypeScript and Tailwind CSS
- Backend tests that run against in-memory SQLite, so no database is needed for tests

The backend uses Go 1.24, Gin, GORM, and Gorilla WebSocket. PostgreSQL 16 is used for normal runs.

## Run locally

You need Go 1.24+, Node.js 22.12+, and Docker.

```bash
# PostgreSQL
docker compose up -d postgres

# Backend, listening on :8080
go run ./cmd/server

# Frontend in another terminal, listening on :5173
npm --prefix frontend ci
npm --prefix frontend run dev
```

Or run the whole stack with Docker:

```bash
docker compose up -d
# stop: docker compose down
```

Useful addresses:

- Local development frontend: <http://localhost:5173>
- Backend or Docker build: <http://localhost:8080>
- Full documentation: <https://holtwood-projects.github.io/chatroom/>

## Deploying beyond localhost

The default compose file is meant for local use. Before exposing it, copy `.env.example` to `.env` and set at least:

```bash
APP_ENV=production
JWT_SECRET=<generate with: openssl rand -hex 32>
ALLOWED_ORIGINS=https://chat.example.com
POSTGRES_PASSWORD=<a real password>
```

Put an HTTPS reverse proxy in front of the application and make sure it forwards WebSocket upgrades. With Caddy the basic shape is:

```caddy
chat.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

Other timeouts, token lifetimes, WebSocket limits, and database pool settings are documented in `.env.example` and on the documentation site.

## Development

```bash
go test -race ./...               # backend tests
npm --prefix frontend run test    # frontend tests
make lint                         # Go lint
npm --prefix frontend run build   # frontend production build
```

## License

[MIT](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# ChatRoom

一个用 Go、React、PostgreSQL 和 WebSocket 写成的小型实时聊天室。它主要是教学项目：足够完整，能看清全栈各部分怎么连起来；也足够小，周末就能读完。

![聊天室界面](docs/public/screenshots/chatroom.png)

## 包含什么

- JWT 访问令牌 / 刷新令牌轮换，密码用 bcrypt 哈希
- 基于 Go channel 和 goroutine 的 WebSocket 房间广播
- 房间在线人数和“正在输入”提示
- 心跳保活，以及慢连接、断线连接清理
- React 19 + TypeScript + Tailwind CSS 前端
- 后端测试使用内存 SQLite，不依赖外部数据库

后端使用 Go 1.24、Gin、GORM 和 Gorilla WebSocket；正常运行时使用 PostgreSQL 16。

## 本地运行

需要 Go 1.24+、Node.js 22.12+ 和 Docker。

```bash
# 启动 PostgreSQL
docker compose up -d postgres

# 启动后端，监听 :8080
go run ./cmd/server

# 另开终端启动前端，监听 :5173
npm --prefix frontend ci
npm --prefix frontend run dev
```

也可以用 Docker 一次启动完整服务：

```bash
docker compose up -d
# 停止：docker compose down
```

常用入口：

- 本地开发前端：<http://localhost:5173>
- 后端或 Docker 版本：<http://localhost:8080>
- 完整文档：<https://holtwood-projects.github.io/chatroom/>

## 部署到服务器

默认 compose 配置只适合本地体验。对外部署前，先从 `.env.example` 复制 `.env`，至少改掉这几项：

```bash
APP_ENV=production
JWT_SECRET=<用 openssl rand -hex 32 生成>
ALLOWED_ORIGINS=https://chat.example.com
POSTGRES_PASSWORD=<真实密码>
```

应用前面需要放 HTTPS 反向代理，并确认代理会转发 WebSocket Upgrade。Caddy 的基本写法是：

```caddy
chat.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

超时时间、令牌有效期、WebSocket 限制和数据库连接池等配置，见 `.env.example` 和文档站。

## 开发

```bash
go test -race ./...               # 后端测试
npm --prefix frontend run test    # 前端测试
make lint                         # Go 代码检查
npm --prefix frontend run build   # 前端生产构建
```

## 许可证

[MIT](LICENSE)
