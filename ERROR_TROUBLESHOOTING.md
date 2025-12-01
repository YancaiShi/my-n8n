# n8n Railway 部署常见报错与解决方案

由于我无法直接查看您的 Railway 日志链接（权限受限），以下是 n8n 在 Railway 上最常见的报错及其修复方法。

## 1. 报错: "Encryption key not set" 或 每次重启都要重新登录
**原因**: 没有设置 `N8N_ENCRYPTION_KEY` 环境变量。
**解决**: 
- 在 Railway 项目的 Variables 中添加 `N8N_ENCRYPTION_KEY`。
- 值可以是任意随机字符串（建议 16 位以上）。

## 2. 报错: "EADDRINUSE: address already in use"
**原因**: 端口冲突。
**解决**:
- 确保环境变量 `N8N_PORT` 设置为 `5678`。
- 确保 Railway 的 Settings -> Networking -> App Port 也设置为 `5678`。

## 3. 报错: Webhook 404 或 无法连接
**原因**: `WEBHOOK_URL` 配置错误。
**解决**:
- 确保 `WEBHOOK_URL` 环境变量设置为 `https://您的项目域名.up.railway.app/`。
- **注意**: 必须以 `/` 结尾。
- 确保 `N8N_HOST` 设置为 `您的项目域名.up.railway.app` (不带 https://)。

## 4. 报错: "SQLite database is locked" 或 数据丢失
**原因**: 默认使用 SQLite 且 Railway 每次部署都会重置文件系统。
**解决**:
- 必须连接 PostgreSQL 数据库。
- 添加 `DB_TYPE=postgresdb` 等相关数据库环境变量。

## 5. 部署一直处于 "Building" 或 "Deploying" 状态
**原因**: 资源不足或健康检查失败。
**解决**:
- 检查 Railway 的健康检查路径是否为 `/healthz`。
- 尝试增加服务的内存限制（如果使用的是免费套餐可能受限）。
