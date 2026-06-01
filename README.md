# Docker Compose: Nginx + Redis

A simple multi-container application using Docker Compose with Nginx web server and Redis cache.

## Services

### 1. Nginx (web)
- *Image*: nginx:alpine
- *Port*: 80
- *Volume*: ./html → /usr/share/nginx/html
- *Purpose*: Web server serving static HTML

### 2. Redis (cache)
- *Image*: redis:alpine
- *Port*: 6379
- *Purpose*: In-memory cache database

- ## How to Run

```bash
# Start containers
docker-compose up -d

# Check status
docker-compose ps

# Test Nginx
curl http://localhost

# Stop containers
docker-compose down
