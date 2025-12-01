# 在 Railway 上部署 n8n 指南

由于我无法直接访问您的 Railway 项目日志（需要登录权限），我为您整理了在 Railway 上成功部署 n8n 的标准步骤和常见问题排查。

## 核心配置清单

如果您已经创建了项目但部署失败，请检查以下配置：

### 1. 环境变量 (必填)

在 Railway 项目的 **Variables** 选项卡中，必须设置以下变量：

| 变量名 | 值 / 说明 |
| :--- | :--- |
| `N8N_PORT` | `5678` (或者使用 Railway 提供的 `$PORT`，但 n8n 默认是 5678) |
| `N8N_HOST` | 您的 Railway 域名 (例如 `xxx.up.railway.app`) |
| `N8N_PROTOCOL` | `https` |
| `N8N_EDITOR_BASE_URL` | `https://<您的域名>` (与 N8N_HOST 配合使用) |
| `WEBHOOK_URL` | `https://<您的域名>/` (注意结尾的斜杠) |
| `N8N_ENCRYPTION_KEY` | **必须设置**。一个随机的长字符串，用于加密凭据。一旦设置不要更改。<br>生成命令: `openssl rand -hex 16` |

### 2. 端口监听

Railway 会自动检测端口，但建议在 **Settings** -> **Networking** 中确认：
- **Public Networking**: Enabled
- **Port**: `5678`

### 3. 持久化存储 (强烈建议)

默认情况下，n8n 使用 SQLite，每次重新部署数据都会丢失。建议连接 PostgreSQL：

1. 在 Railway 项目中添加一个 **PostgreSQL** 服务。
2. 在 n8n 服务的环境变量中添加：
   - `DB_TYPE`: `postgresdb`
   - `DB_POSTGRESDB_HOST`: `${{Postgres.PGHOST}}` (使用 Railway 的变量引用)
   - `DB_POSTGRESDB_PORT`: `${{Postgres.PGPORT}}`
   - `DB_POSTGRESDB_DATABASE`: `${{Postgres.PGDATABASE}}`
   - `DB_POSTGRESDB_USER`: `${{Postgres.PGUSER}}`
   - `DB_POSTGRESDB_PASSWORD`: `${{Postgres.PGPASSWORD}}`

---

## 重新部署步骤

如果您想重新开始，最简单的方法是使用 Railway 的 Docker 镜像部署：

1. **新建服务**: 点击 "New Service" -> "Docker Image"。
2. **镜像地址**: 输入 `n8nio/n8n:latest`。
3. **等待拉取**: Railway 会拉取镜像。
4. **配置变量**: 在部署完成前或失败后，立即去设置上述的 **环境变量**。
5. **重新部署**: 变量保存后，Railway 通常会自动触发重新部署。

## 常见错误排查

如果您看到以下错误日志，请参考解决方案：

- **"Encryption key not set"**: 缺少 `N8N_ENCRYPTION_KEY` 变量。
- **"EADDRINUSE"**: 端口冲突，确保没有其他服务占用该端口。
- **"Health check failed"**: 检查 `N8N_PORT` 是否设置为 `5678`，且 Railway 的 Networking 设置中端口也是 `5678`。
- **无法访问 Webhook**: 检查 `WEBHOOK_URL` 是否正确设置为 `https` 开头且包含域名。

---

**如果您能提供具体的错误日志（复制粘贴到这里），我可以为您提供更精准的帮助！**
