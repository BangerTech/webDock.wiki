# Installation Guide

## Prerequisites
- Debian-based system
- Docker and Docker Compose installed
- Sudo privileges
- Internet connection

## Quick Installation

### 1. Navigate to Home Directory
```bash
cd $HOME
```

### 2. Download Setup Script
```bash
sudo wget https://raw.githubusercontent.com/BangerTech/weDock/development/setup_webui.sh
```

### 3. Make Script Executable
```bash
sudo chmod +x setup_webui.sh
```

### 4. Run Setup
```bash
sh setup_webui.sh
```

## Directory Structure
The installation creates the following structure:
```
/home/webDock/docker-compose-data/webdock-ui/
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── src/
    ├── app.py
    ├── config/
    │   └── categories.yaml
    ├── static/
    │   ├── css/
    │   ├── js/
    │   └── img/
    │       └── icons/
    └── templates/
```

## Post-Installation
1. Access webDock at `http://your-ip:8585`
2. Configure your system settings
3. Start managing your containers

## Updating
To update webDock, simply run the setup script again:
```bash
sh setup_webui.sh
```

## Troubleshooting Installation
If you encounter issues during installation:

1. Check Docker status:
```bash
sudo systemctl status docker
```

2. Verify permissions:
```bash
ls -l /home/webDock
```

3. Check logs:
```bash
docker logs webdock-ui
```