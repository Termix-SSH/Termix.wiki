> [!WARNING]  
> Currently only a ```linux/amd64``` tag is present. This will be updated soon.

# Docker Command Line
```sh
docker run -d \
  -p 8080:8080 \
  --name termix-app \
  --restart unless-stopped \
  ghcr.io/lukegus/termix:latest
```

# Docker Compose
```yaml
services:
  app:
    image: ghcr.io/lukegus/termix:latest
    container_name: termix-app
    restart: unless-stopped
    ports:
      - "8080:8080" # Port for nginx web-app (frontend)
#     - "8081:8081" # Port for SSH WebSocket, does not need to be open (backend)
```
```sh
docker-compose up -d
```