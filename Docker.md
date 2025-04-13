Docker Command Line
```sh
docker volume create mongodb-data
```
```sh
docker run -d \
  --name termix \
  --restart unless-stopped \
  -p 8080:8080 \
  -v mongodb-data:/data/db \
  -e SALT="2v.F7!6a!jIzmJsu|[)h61$ZMXs;,i+~" \
  ghcr.io/lukegus/termix:latest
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
      SALT: "2v.F7!6a!jIzmJsu|[)h61$ZMXs;,i+~"
      PORT: "8080"

volumes:
  termix-data:
    driver: local
```
to start the container, run
```sh
docker-compose up -d
```