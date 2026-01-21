## 👋 Welcome to portainer 🚀

Portainer - Lightweight container management UI for Docker

## 📋 Description

Portainer is a lightweight management UI which allows you to easily manage your Docker environments (Docker hosts or Swarm clusters). It provides a web interface for managing containers, images, volumes, networks, and more.

## 🚀 Services

- **app**: Portainer CE (`portainer/portainer-ce:latest`)

## 📦 Installation

### Using curl
```shell
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/portainer/main/docker-compose.yaml" | docker compose -f - up -d
```

### Using git
```shell
git clone "https://github.com/composemgr/portainer" ~/.local/srv/docker/portainer
cd ~/.local/srv/docker/portainer
docker compose up -d
```

### Using composemgr
```shell
composemgr install portainer
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
BASE_HOST_NAME=${HOSTNAME}
```

### First-Time Setup

On first access, you'll be prompted to:
1. Create an admin account (username + password)
2. Choose to manage local Docker or connect to remote environments
3. Select features to enable

**Important**: Complete setup within 5 minutes or restart the container.

## 🌐 Access

- **Web Interface**: http://172.17.0.1:59047
- **Edge Agent**: Port 8000 (for remote Docker management)

## 📂 Volumes

- `./rootfs/data/portainer` - Portainer data (users, settings, configurations)
- `/var/run/docker.sock` - Docker socket (mounted read-only for security)

## 🔐 Security

- **Create strong admin password** on first login
- **Socket access**: Read-only Docker socket mounted by default
- **RBAC**: Set up teams and access controls for multiple users
- **HTTPS**: Use reverse proxy for production
- **Edge agent security**: Use TLS for remote connections
- **2FA**: Enable in admin settings for extra security

## 📊 Features

- Container management (start, stop, restart, logs, console)
- Image management and registry connections
- Volume and network management
- Docker Compose deployment via UI
- Stack management (deploy from git repos)
- Container templates library
- User and team management
- Activity logging and audit trails
- Resource usage statistics

## 🔍 Logging

```shell
docker compose logs -f app
```

## 🛠️ Management

### Start services
```shell
docker compose up -d
```

### Stop services
```shell
docker compose down
```

### Update Portainer
```shell
docker compose pull && docker compose up -d
```

### Reset admin password
```shell
# Stop container
docker compose down

# Reset password
docker run --rm -v $(pwd)/rootfs/data/portainer:/data portainer/helper-reset-password

# Restart
docker compose up -d
```

## 🔄 Backup & Restore

### Backup
```shell
# Backup all Portainer data
tar -czf portainer-backup-$(date +%Y%m%d).tar.gz rootfs/data/portainer
```

### Restore
```shell
# Restore from backup
docker compose down
tar -xzf portainer-backup-YYYYMMDD.tar.gz
docker compose up -d
```

## 📋 Requirements

- Docker Engine 20.10+
- Docker Compose V2+
- Access to Docker socket
- 512MB+ RAM recommended

## 🆘 Troubleshooting

### Cannot create admin account (timeout)
```shell
# Restart container to reset 5-minute timer
docker compose restart app
```

### Cannot connect to Docker
```shell
# Verify socket is mounted
docker compose exec app ls -la /var/run/docker.sock

# Check socket permissions
ls -la /var/run/docker.sock
```

### Forgot admin password
```shell
# Use helper tool to reset
docker compose down
docker run --rm -v $(pwd)/rootfs/data/portainer:/data portainer/helper-reset-password
docker compose up -d
```

## 🤝 Author

🤖 casjay: [Github](https://github.com/casjay) 🤖  
🦄 composemgr: [Github](https://github.com/composemgr) 🦄

## 📚 Resources

- [Portainer Documentation](https://docs.portainer.io/)
- [Portainer GitHub](https://github.com/portainer/portainer)
- [Portainer Community](https://www.portainer.io/community)
