# Docker Cheatsheet

## Container Management

```bash
# Run container
docker run -d -p 8080:80 nginx

# List containers
docker ps
docker ps -a

# Stop/Start
docker stop <id>
docker start <id>

# Remove
docker rm <id>
docker rm -f <id>
```

## Images

```bash
# List images
docker images

# Pull image
docker pull <image>

# Build image
docker build -t <name> .

# Remove image
docker rmi <image>
```

## Logs & Exec

```bash
# View logs
docker logs <id>
docker logs -f <id>

# Execute command
docker exec -it <id> bash
```
