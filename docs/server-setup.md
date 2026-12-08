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

## 10. Ansible

### Infrastructure

- Control node: macOS, Apple Silicon
- Managed node: Ubuntu Server, ARM64
- VM address: 192.168.56.2
- SSH port: 2223
- Project directory: ansible/

### Inventory

- inventory/bootstrap.ini: initial configuration, student user
- inventory/prod.ini: regular deployment, devops user

### Roles

- base: system packages and Docker
- ssh: automation user, SSH hardening and UFW
- nginx: reverse proxy configuration and handlers
- app: Docker image deployment and health checks

### Application

- Image: ghcr.io/glebgaponov/devops-ci-app
- SHA: eaf223fcbdca55966542e9c52373fc9b5d5b58c4
- Container: devops-ci-app
- Container port: 5000
- Local host port: 5001
- Nginx port: 8080
- Health endpoint: /health

### Commands

Initial deployment:

    cd ansible
    ansible-playbook -i inventory/bootstrap.ini site.yml --ask-become-pass

Regular deployment:

    ansible-playbook site.yml

Read-only audit:

    ansible-playbook verify.yml

External health check:

    curl -i http://192.168.56.2:8080/health

### Verification results

- Initial deployment: successful
- Repeated deployment: changed=0, failed=0
- Configuration drift: detected and corrected
- Invalid image tag: existing service preserved
- Read-only audit: changed=0, failed=0
- Stopped container: detected by audit
- Application recovery: successful
