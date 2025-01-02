# Troubleshooting Guide

## Common Issues

### Container Won't Start
1. Check Docker status:
```bash
sudo systemctl status docker
```

2. Verify container logs:
```bash
docker logs webdock-ui
```

3. Check permissions:
```bash
ls -l /home/webDock/docker-compose-data
```

### Connection Issues
1. Verify port availability:
```bash
sudo netstat -tulpn | grep 8585
```

2. Check firewall settings:
```bash
sudo ufw status
```

### Permission Problems
1. Reset ownership:
```bash
sudo chown -R $USER:$USER /home/webDock
```

2. Set correct permissions:
```bash
sudo chmod -R 755 /home/webDock
```

## Log Files
- Container logs: `docker logs webdock-ui`
- Application logs: Check browser console
- System logs: `journalctl -u docker`

## Getting Help
1. Check the [FAQ](FAQ)
2. Search existing [Issues](https://github.com/BangerTech/webDock/issues)
3. Create a new issue with:
   - System information
   - Error messages
   - Steps to reproduce