# mc-server

Minecraft 服务器 systemd 服务配置

## 支持的服务器

- Minecraft Paper 服务端
- NeoForge 服务端

## 安装

```bash
# Paper 服务
sudo cp mcserver.service /etc/systemd/system/
sudo systemctl enable mcserver
sudo systemctl start mcserver

# NeoForge 服务
sudo cp mc_neo_server.service /etc/systemd/system/
sudo systemctl enable mc_neo_server
sudo systemctl start mc_neo_server
```

## 管理命令

```bash
# 启动/停止/重启
sudo systemctl start mcserver
sudo systemctl stop mcserver
sudo systemctl restart mcserver

# 查看日志
sudo journalctl -u mcserver -f

# 查看状态
sudo systemctl status mcserver
```

## 配置

- 工作目录: `/home/radxa/mc`
- 启动脚本: `/home/radxa/mc/start.sh`