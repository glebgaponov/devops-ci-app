# Server setup

## Virtual machine

- OS: Ubuntu Server
- Architecture: ARM64
- IP: 192.168.56.2
- SSH user: student
- SSH port: 2223

## Docker deployment

- Registry: GitHub Container Registry
- Image: ghcr.io/glebgaponov/devops-ci-app
- SHA tag: eaf223fcbdca55966542e9c52373fc9b5d5b58c4
- Package visibility: public
- Authentication: anonymous pull
- Image platform: linux/amd64
- Emulation: QEMU
- Container port: 5000
- Host port: 5001
- Bind address: 127.0.0.1
- Health endpoint: /health
- Expected response: {"status":"ok"}
- Container user: app (UID 999)

For reproducible deployment, use the full SHA tag instead of latest.
