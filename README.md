# PieFed for TerraMaster TOS

TOS 应用仓库说明：PieFed 的容器化部署与应用中心打包准备。

## 应用简介

PieFed 是一个使用 Python/Flask 构建的联邦讨论与链接聚合平台，兼容 Lemmy/Mbin，并提供社区管理和审核工具。

- 上游项目：https://codeberg.org/rimu/pyfedi
- Docker 镜像：dockurr/piefed:1
- 项目仓库：https://github.com/waskevin/tnas-app-piefed

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 1，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

Compose 按官方安装要求提供 PostgreSQL、Redis 和 PieFed Web 服务；TOS 将容器 5000 映射为 10191。媒体、日志、临时文件、PostgreSQL 数据和 Redis 数据均使用持久化卷。首次运行需要按官方文档完成站点初始化。

如应用提供 Web UI，请根据上游文档和镜像暴露端口配置 TOS 应用端口映射；不要直接复用系统保留端口。数据目录应映射到 NAS 应用数据目录，以便升级和备份。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 PieFed 上游项目许可证为准。
- 本仓库仅包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。

## 相关链接

- 上游：https://join.piefed.social
- 镜像：https://hub.docker.com/r/dockurr/piefed


## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

