# Docker CLI
```sh
docker volume create termix-data
```
```sh
docker run -d \
  --name termix \
  --restart unless-stopped \
  -p 8080:8080 \
  -v termix-data:/app/data \
  -e SALT="replace_me" \
  -e PORT=8080 \
  ghcr.io/lukegus/termix:latest
```
Note:
If you want to add your own configuration files or directories for Confix to manage, you need to add additional -v volume mounts.
For example, to map a local config folder /your/local/config to /apps inside the container:
```sh
-v /your/local/config:/apps
```
# Docker Compose
```yaml
services:
  termix:
    image: ghcr.io/lukegus/termix:latest
    container_name: termix
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - termix-data:/app/data
    environment:
      # Generate random salt here https://www.lastpass.com/features/password-generator (max 32 characters, include all characters for settings)
      SALT: "replace_me"
      PORT: "8080"

volumes:
  termix-data:
    driver: local
```
Read through the compose file and make changes according to the comments and environment variables. To start the container, run:
```sh
docker-compose up -d
```