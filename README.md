# rclona

[English](./README_EN.md)

rclona 是一个基于 [rclone](https://rclone.org) 的网盘备份面板：定时在网盘之间同步文件，失败时定位到具体阶段，并通过 Telegram 通知。

支持 Cloudflare R2、Koofr、S3 兼容存储、WebDAV 和本地目录。

## Features

- 定时镜像、单向增加、双向同步
- 一个任务多组文件夹映射
- 文件筛选与指定路径排除
- 五阶段执行与失败定位
- 每日 03:00 网盘连通自检
- Telegram 失败与恢复通知
- 备份加密、旧版本保留、删除安全阀
- 试运行预览与变更明细
- 配置导出与导入（完整备份）
- 中文界面，Docker 一键部署

## Quick Start

要求：Docker 与 Docker Compose v2，内存 512 MB 以上。

1. 克隆仓库：

```bash
git clone https://github.com/obview/rclona.git
cd rclona
```

2. 复制配置：

```bash
cp .env.example .env
```

3. 启动：

```bash
docker compose up -d --build
```

启动后打开 `http://<服务器 IP>:8080`，首次打开时设置账号密码。

使用 `docker compose ps` 确认容器状态为 Up。

## Configuration

配置在 `.env` 中，首次部署前由 `.env.example` 复制得到。

| 变量 | 说明 | 默认值 |
| --- | --- | --- |
| `PANEL_PORT` | 面板端口 | `8080` |
| `PANEL_USER` | 面板登录用户名 | `admin` |
| `PANEL_PASSWORD` | 面板登录密码，留空时首次打开设置 | 空 |
| `TZ` | 时区，影响定时备份与自检时间 | `Asia/Shanghai` |

修改端口后执行 `docker compose up -d` 使其生效。

## Notes

- 默认同步方式为镜像：目标目录将与源目录完全一致，目标中多余的文件会被删除。
  建任务时可改选单向增加或双向同步。
- `docker-compose.yml` 中的 `- /:/host:ro` 默认开启，将服务器根目录以只读方式挂载到容器内的 `/host`，用于备份服务器本地文件。
  不需要时注释掉该行并执行 `docker compose up -d` 重建。

## Development

单容器部署：Vite + React 前端由网关托管，Node 网关负责鉴权、任务调度与通知，rclone v1.75.2 以 `rcd` 模式运行，数据存于 `/data` 数据卷。

```bash
cd frontend && npm install && npm run dev    # 前端开发服务器
cd gateway && npm install && npm start       # 网关，需本机有 rclone 二进制
cd gateway && npm run test:e2e               # 端到端测试
```

## License

MIT
