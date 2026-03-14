# Minecraft Server Service

systemd service for Minecraft Paper server.

## Install

```bash
sudo cp mcserver.service /etc/systemd/system/
sudo systemctl enable mcserver
sudo systemctl start mcserver
```

## Usage

```bash
# Start server
sudo systemctl start mcserver

# Stop server
sudo systemctl stop mcserver

# View logs
sudo journalctl -u mcserver -f
```

## Configuration

- Working directory: `/home/radxa/mc`
- Start script: `/home/radxa/mc/start.sh`