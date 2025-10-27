# Docker Production Deployment Setup

Set up complete Docker-based production deployment with monitoring, logging, and best practices.

## Task

Create production-ready Docker deployment infrastructure for your application:

1. **Multi-Stage Dockerfile**

   **For Node.js/TypeScript:**
   ```dockerfile
   # Build stage
   FROM node:18-alpine AS builder
   WORKDIR /app

   # Install dependencies
   COPY package*.json pnpm-lock.yaml ./
   RUN npm install -g pnpm && pnpm install --frozen-lockfile

   # Build application
   COPY . .
   RUN pnpm run build

   # Production stage
   FROM node:18-alpine AS production
   WORKDIR /app

   # Copy built artifacts
   COPY --from=builder /app/dist ./dist
   COPY --from=builder /app/node_modules ./node_modules
   COPY package.json ./

   # Security
   RUN addgroup -g 1001 -S nodejs && \
       adduser -S nodejs -u 1001 && \
       chown -R nodejs:nodejs /app
   USER nodejs

   EXPOSE 3000
   HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
     CMD node healthcheck.js || exit 1

   CMD ["node", "dist/main.js"]
   ```

   **For Python:**
   ```dockerfile
   # Build stage
   FROM python:3.11-slim AS builder
   WORKDIR /app

   # Install UV and dependencies
   RUN pip install uv
   COPY pyproject.toml uv.lock ./
   RUN uv sync --frozen

   # Production stage
   FROM python:3.11-slim AS production
   WORKDIR /app

   # Copy dependencies and code
   COPY --from=builder /app/.venv ./.venv
   COPY . .

   # Security
   RUN useradd -m -u 1001 appuser && \
       chown -R appuser:appuser /app
   USER appuser

   EXPOSE 8000
   HEALTHCHECK --interval=30s CMD python healthcheck.py || exit 1

   CMD [".venv/bin/python", "-m", "your_app.server"]
   ```

2. **Docker Compose - Development**

   ```yaml
   # docker-compose.dev.yml
   version: '3.8'

   services:
     app:
       build:
         context: .
         target: development
       volumes:
         - .:/app
         - /app/node_modules
       ports:
         - "3000:3000"
       environment:
         - NODE_ENV=development
         - DATABASE_URL=postgresql://postgres:postgres@db:5432/app_dev
         - REDIS_URL=redis://redis:6379
       depends_on:
         - db
         - redis
       command: npm run dev

     db:
       image: postgres:15-alpine
       environment:
         POSTGRES_DB: app_dev
         POSTGRES_USER: postgres
         POSTGRES_PASSWORD: postgres
       ports:
         - "5432:5432"
       volumes:
         - postgres_data:/var/lib/postgresql/data

     redis:
       image: redis:7-alpine
       ports:
         - "6379:6379"
       volumes:
         - redis_data:/data

   volumes:
     postgres_data:
     redis_data:
   ```

3. **Docker Compose - Production**

   ```yaml
   # docker-compose.prod.yml
   version: '3.8'

   services:
     app:
       build:
         context: .
         target: production
       restart: unless-stopped
       ports:
         - "3000:3000"
       environment:
         - NODE_ENV=production
         - DATABASE_URL=${DATABASE_URL}
         - REDIS_URL=redis://redis:6379
       depends_on:
         - db
         - redis
       networks:
         - app-network
       logging:
         driver: "json-file"
         options:
           max-size: "10m"
           max-file: "3"
       deploy:
         resources:
           limits:
             cpus: '1.0'
             memory: 512M
           reservations:
             cpus: '0.5'
             memory: 256M

     db:
       image: postgres:15-alpine
       restart: unless-stopped
       environment:
         POSTGRES_DB: ${DB_NAME}
         POSTGRES_USER: ${DB_USER}
         POSTGRES_PASSWORD: ${DB_PASSWORD}
       volumes:
         - postgres_prod:/var/lib/postgresql/data
         - ./backups:/backups
       networks:
         - app-network

     redis:
       image: redis:7-alpine
       restart: unless-stopped
       command: redis-server --appendonly yes
       volumes:
         - redis_prod:/data
       networks:
         - app-network

     nginx:
       image: nginx:alpine
       restart: unless-stopped
       ports:
         - "80:80"
         - "443:443"
       volumes:
         - ./nginx.conf:/etc/nginx/nginx.conf:ro
         - ./ssl:/etc/nginx/ssl:ro
         - nginx_logs:/var/log/nginx
       depends_on:
         - app
       networks:
         - app-network

     prometheus:
       image: prom/prometheus:latest
       restart: unless-stopped
       ports:
         - "9090:9090"
       volumes:
         - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
         - prometheus_data:/prometheus
       networks:
         - app-network

     grafana:
       image: grafana/grafana:latest
       restart: unless-stopped
       ports:
         - "3001:3000"
       environment:
         - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
       volumes:
         - grafana_data:/var/lib/grafana
         - ./grafana/dashboards:/etc/grafana/provisioning/dashboards
       depends_on:
         - prometheus
       networks:
         - app-network

   networks:
     app-network:
       driver: bridge

   volumes:
     postgres_prod:
     redis_prod:
     nginx_logs:
     prometheus_data:
     grafana_data:
   ```

4. **Nginx Configuration**

   ```nginx
   # nginx.conf
   events {
     worker_connections 1024;
   }

   http {
     upstream app {
       server app:3000;
     }

     # Rate limiting
     limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
     limit_req_zone $binary_remote_addr zone=api:10m rate=100r/m;

     server {
       listen 80;
       server_name example.com;
       return 301 https://$server_name$request_uri;
     }

     server {
       listen 443 ssl http2;
       server_name example.com;

       ssl_certificate /etc/nginx/ssl/cert.pem;
       ssl_certificate_key /etc/nginx/ssl/key.pem;
       ssl_protocols TLSv1.2 TLSv1.3;

       # Security headers
       add_header X-Frame-Options "SAMEORIGIN" always;
       add_header X-Content-Type-Options "nosniff" always;
       add_header X-XSS-Protection "1; mode=block" always;

       location / {
         limit_req zone=general burst=20 nodelay;
         proxy_pass http://app;
         proxy_set_header Host $host;
         proxy_set_header X-Real-IP $remote_addr;
         proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
         proxy_set_header X-Forwarded-Proto $scheme;
       }

       location /api/ {
         limit_req zone=api burst=10 nodelay;
         proxy_pass http://app;
         proxy_set_header Host $host;
       }

       location /health {
         access_log off;
         proxy_pass http://app;
       }
     }
   }
   ```

5. **Prometheus Configuration**

   ```yaml
   # prometheus.yml
   global:
     scrape_interval: 15s
     evaluation_interval: 15s

   scrape_configs:
     - job_name: 'app'
       static_configs:
         - targets: ['app:3000']

     - job_name: 'prometheus'
       static_configs:
         - targets: ['localhost:9090']
   ```

6. **.dockerignore**

   ```
   node_modules
   npm-debug.log
   .git
   .gitignore
   .env
   .env.local
   .vscode
   .idea
   coverage
   dist
   build
   *.md
   !README.md
   .DS_Store
   ```

7. **Health Check Script**

   ```javascript
   // healthcheck.js
   const http = require('http');

   const options = {
     host: 'localhost',
     port: 3000,
     path: '/health',
     timeout: 2000,
   };

   const request = http.request(options, (res) => {
     if (res.statusCode === 200) {
       process.exit(0);
     } else {
       process.exit(1);
     }
   });

   request.on('error', () => process.exit(1));
   request.end();
   ```

8. **Deployment Scripts**

   ```bash
   # deploy.sh
   #!/bin/bash
   set -e

   echo "🚀 Starting production deployment..."

   # Build images
   docker-compose -f docker-compose.prod.yml build

   # Stop old containers
   docker-compose -f docker-compose.prod.yml down

   # Start new containers
   docker-compose -f docker-compose.prod.yml up -d

   # Wait for health checks
   echo "⏳ Waiting for services to be healthy..."
   sleep 10

   # Verify deployment
   docker-compose -f docker-compose.prod.yml ps

   echo "✅ Deployment complete!"
   ```

9. **Environment Variables**

   ```bash
   # .env.production
   NODE_ENV=production
   PORT=3000

   # Database
   DB_NAME=app_production
   DB_USER=app_user
   DB_PASSWORD=<strong-password>
   DATABASE_URL=postgresql://app_user:<password>@db:5432/app_production

   # Redis
   REDIS_URL=redis://redis:6379

   # Monitoring
   GRAFANA_PASSWORD=<strong-password>

   # Application
   JWT_SECRET=<strong-secret>
   API_KEY=<api-key>
   ```

## Expected Deliverables

- [ ] Multi-stage Dockerfiles (dev + prod)
- [ ] docker-compose.dev.yml working
- [ ] docker-compose.prod.yml with monitoring
- [ ] Nginx reverse proxy configured
- [ ] SSL/TLS setup
- [ ] Health checks implemented
- [ ] Prometheus + Grafana monitoring
- [ ] Rate limiting configured
- [ ] Deployment scripts
- [ ] .dockerignore optimized
- [ ] Documentation for deployment

## Security Checklist

- [ ] Non-root user in containers
- [ ] Secrets via environment variables
- [ ] SSL/TLS certificates
- [ ] Security headers (Nginx)
- [ ] Rate limiting enabled
- [ ] Health checks configured
- [ ] Resource limits set
- [ ] Logging configured
- [ ] Database credentials secure
- [ ] No secrets in image layers

## After Setup

1. Test locally: `docker-compose -f docker-compose.dev.yml up`
2. Build production: `docker-compose -f docker-compose.prod.yml build`
3. Deploy: `./deploy.sh`
4. Check health: `curl http://localhost/health`
5. View metrics: `http://localhost:9090` (Prometheus)
6. View dashboards: `http://localhost:3001` (Grafana)
7. Monitor logs: `docker-compose logs -f app`
