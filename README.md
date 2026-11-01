## 👋 Welcome to portainer 🚀

Portainer - Lightweight container management UI for Docker

## 📋 Description

Portainer is a lightweight management UI which allows you to easily manage your Docker environments (Docker hosts or Swarm clusters). It provides a web interface for managing containers, images, volumes, networks, and more.

## 🚀 Services

- **app**: Portainer CE (`portainer/portainer-ce:latest`)

## 📦 Installation

### Using curl
```shell
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/portainer/main/docker-compose.yaml" -o compose.yml
```

### Using git
```shell
git clone "https://github.com/composemgr/portainer" ~/.local/srv/docker/portainer
cd ~/.local/srv/docker/portainer
cp default.env .env
docker compose --env-file .env up -d
```

### Using composemgr
```shell
composemgr install portainer
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
BASE_HOST_NAME=portainer.example.com
```

See `docker-compose.yaml` for complete list of configurable options.

### Environment Files

`default.env.sample` holds the full set of variables and is copied to `.env`
before starting the stack:

```bash
cp default.env .env
docker compose --env-file .env up -d
```

`app.env.sample` holds the app-specific overrides and is copied to `app.env`:

```bash
cp app.env.sample app.env
```

`composemgr up` applies `app.env` and `default.env` automatically. Raw
`docker compose` commands need `--env-file .env` to pick up the same values.

### Reverse Proxy

Three standalone compose files ship in this repo:

| File | Use |
|------|-----|
| `docker-compose.yaml` | Default, published on `172.17.0.1:64310` |
| `docker-compose.traefik.yaml` | Behind an existing external `traefik` network |
| `docker-compose.tunnel.yaml` | Behind an existing external `cloudflare` tunnel network |

```bash
docker compose -f docker-compose.traefik.yaml --env-file .env up -d
```

## 🌐 Access

- **Web Interface**: http://172.17.0.1:64310
- **Edge Agent**: Port 8000 (for remote Docker management)

## 📂 Volumes

- `./volumes/data/portainer` - Data storage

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
docker compose --env-file .env logs -f app
```

## 🛠️ Management

### Start services
```shell
docker compose --env-file .env up -d
```

### Stop services
```shell
docker compose --env-file .env down
```

### Update Portainer
```shell
docker compose pull && docker compose --env-file .env up -d
```

### Reset admin password
```shell
# Stop container
docker compose --env-file .env down

# Reset password
docker run --rm -v $(pwd)/volumes/data/portainer:/data portainer/helper-reset-password

# Restart
docker compose --env-file .env up -d
```

## 🔄 Backup & Restore

### Backup
```shell
# Backup all Portainer data
tar -czf portainer-backup-$(date +%Y%m%d).tar.gz volumes/data/portainer
```

### Restore
```shell
# Restore from backup
docker compose --env-file .env down
tar -xzf portainer-backup-YYYYMMDD.tar.gz
docker compose --env-file .env up -d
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
docker compose --env-file .env restart app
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
docker compose --env-file .env down
docker run --rm -v $(pwd)/volumes/data/portainer:/data portainer/helper-reset-password
docker compose --env-file .env up -d
```

## 🤝 Author

🤖 casjay: [Github](https://github.com/casjay) 🤖  
🦄 composemgr: [Github](https://github.com/composemgr) 🦄

## 📚 Resources

- [Portainer Documentation](https://docs.portainer.io/)
- [Portainer GitHub](https://github.com/portainer/portainer)
- [Portainer Community](https://www.portainer.io/community)
