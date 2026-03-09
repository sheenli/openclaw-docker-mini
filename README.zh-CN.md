# OpenClaw Docker 极简版

这是一个用于单容器运行 OpenClaw 的最小化 Docker Compose 配置。

当前仓库内容是根据截图推断后补齐的，并参考了公开的 OpenClaw Docker 文档。当前 `docker-compose.yml` 已在本地通过以下命令校验：

```bash
docker compose -f docker-compose.yml config
```

校验时间：2026 年 3 月 9 日。

## 文件说明

- `docker-compose.yml`：Compose 配置
- `data/config/openclaw.json`：用于 LAN 绑定启动的最小运行配置
- `.env`：当前目录可直接测试用的环境变量文件
- `.env.example`：新环境初始化模板

## 快速开始

1. 编辑 `.env`，把 `OPENCLAW_GATEWAY_TOKEN` 改成随机字符串。
2. 启动服务：

```bash
docker compose up -d
```

3. 查看日志：

```bash
docker compose logs -f openclaw
```

4. 停止服务：

```bash
docker compose down
```

## 环境变量

- `OPENCLAW_GATEWAY_TOKEN`：必填，网关鉴权令牌
- `OPENCLAW_GATEWAY_PORT`：宿主机映射到容器 `18789` 的端口
- `OPENCLAW_BRIDGE_PORT`：宿主机映射到容器 `18790` 的端口
- `OPENCLAW_CONFIG_DIR`：宿主机配置持久化目录
- `OPENCLAW_WORKSPACE_DIR`：宿主机工作区持久化目录

## 默认端口

- `18789`：网关端口
- `18790`：桥接端口

## 持久化目录

默认情况下，Docker Compose 会自动创建以下宿主机目录：

- `./data/config`
- `./data/workspace`

## 注意事项

- `command` 段最初是根据截图推断补齐的，随后又按当前镜像行为做了修正。
- 这份配置现在会绑定到 `lan`，并通过 `data/config/openclaw.json` 提供启动所需的最小配置。
- 当前 JSON 使用了 `gateway.controlUi.dangerouslyAllowHostHeaderOriginFallback=true` 这个应急开关，便于 LAN 模式直接启动；如果要在非完全可信网络中使用，应该改成显式的 `gateway.controlUi.allowedOrigins` 白名单。
- `.env` 里的占位令牌仅适合本地测试。只要服务要暴露到你不能完全控制的网络，就应先替换成真实随机值。

## 参考资料

- OpenClaw Docker 文档：<https://docs.openclaw.ai/install/docker>
- OpenClaw 仓库：<https://github.com/openclaw/openclaw>
