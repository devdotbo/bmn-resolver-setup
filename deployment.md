# Deployment Guide

This guide covers various deployment options for the BMN Resolver, including Docker, systemd, and PM2.

## Prerequisites

Before deploying, ensure you have:

- [ ] Compiled and tested the resolver
- [ ] Configured environment variables
- [ ] Set up database (PostgreSQL/Redis)
- [ ] Obtained RPC endpoints for all chains
- [ ] Generated resolver wallet and funded it
- [ ] Set up monitoring infrastructure

## Docker Deployment

### Dockerfile

```dockerfile
# Build stage
FROM denoland/deno:1.40.0 AS builder

WORKDIR /app

# Copy dependency files
COPY deps.ts deno.json import_map.json ./

# Cache dependencies
RUN deno cache deps.ts

# Copy source code
COPY . .

# Compile application
RUN deno compile \
    --allow-net \
    --allow-env \
    --allow-read \
    --allow-write=/var/log \
    --unstable \
    --output=bmn-resolver \
    src/main.ts

# Runtime stage
FROM debian:bookworm-slim

# Install dependencies
RUN apt-get update && apt-get install -y \
    ca-certificates \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user
RUN useradd -m -u 1000 resolver

WORKDIR /app

# Copy compiled binary
COPY --from=builder /app/bmn-resolver /app/
COPY --from=builder /app/config /app/config

# Create directories
RUN mkdir -p /var/log/bmn-resolver && \
    chown -R resolver:resolver /app /var/log/bmn-resolver

# Switch to non-root user
USER resolver

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8080/api/v1/health || exit 1

# Expose ports
EXPOSE 8080 9090

# Run application
CMD ["./bmn-resolver", "--production"]
```

### Docker Compose

```yaml
version: '3.8'

services:
  resolver:
    build: .
    container_name: bmn-resolver
    restart: unless-stopped
    ports:
      - "8080:8080"
      - "9090:9090"
    environment:
      - NODE_ENV=production
      - LOG_LEVEL=info
      - DATABASE_URL=postgresql://resolver:password@postgres:5432/bmn_resolver
      - REDIS_URL=redis://redis:6379
    env_file:
      - .env.production
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./logs:/var/log/bmn-resolver
      - ./data:/app/data
    networks:
      - bmn-network
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 4G
        reservations:
          cpus: '1'
          memory: 2G

  postgres:
    image: postgres:16-alpine
    container_name: bmn-postgres
    restart: unless-stopped
    environment:
      - POSTGRES_USER=resolver
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=bmn_resolver
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init-db.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - bmn-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U resolver"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: bmn-redis
    restart: unless-stopped
    command: redis-server --appendonly yes --requirepass redis_password
    volumes:
      - redis-data:/data
    networks:
      - bmn-network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  prometheus:
    image: prom/prometheus:latest
    container_name: bmn-prometheus
    restart: unless-stopped
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    ports:
      - "9091:9090"
    networks:
      - bmn-network

  grafana:
    image: grafana/grafana:latest
    container_name: bmn-grafana
    restart: unless-stopped
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./grafana/datasources:/etc/grafana/provisioning/datasources
    ports:
      - "3000:3000"
    networks:
      - bmn-network

networks:
  bmn-network:
    driver: bridge

volumes:
  postgres-data:
  redis-data:
  prometheus-data:
  grafana-data:
```

### Building and Running

```bash
# Build image
docker build -t bmn-resolver:latest .

# Run with docker-compose
docker-compose up -d

# View logs
docker-compose logs -f resolver

# Scale horizontally
docker-compose up -d --scale resolver=3

# Update deployment
docker-compose pull
docker-compose up -d --no-deps resolver
```

## Systemd Deployment

### Service File

Create `/etc/systemd/system/bmn-resolver.service`:

```ini
[Unit]
Description=BMN Resolver Service
Documentation=https://github.com/bridgemenot/resolver
After=network-online.target postgresql.service redis.service
Wants=network-online.target

[Service]
Type=simple
User=resolver
Group=resolver
WorkingDirectory=/opt/bmn-resolver

# Environment
Environment="NODE_ENV=production"
Environment="LOG_LEVEL=info"
EnvironmentFile=/opt/bmn-resolver/.env

# Security
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/log/bmn-resolver /opt/bmn-resolver/data

# Resource limits
LimitNOFILE=65535
LimitNPROC=4096
MemoryLimit=4G
CPUQuota=200%

# Restart policy
Restart=always
RestartSec=10
StartLimitBurst=5
StartLimitInterval=60s

# Health check
ExecStartPre=/opt/bmn-resolver/scripts/pre-start.sh
ExecStart=/opt/bmn-resolver/bmn-resolver --production
ExecReload=/bin/kill -USR1 $MAINPID
ExecStop=/bin/kill -TERM $MAINPID

# Logging
StandardOutput=append:/var/log/bmn-resolver/output.log
StandardError=append:/var/log/bmn-resolver/error.log

[Install]
WantedBy=multi-user.target
```

### Installation Script

```bash
#!/bin/bash
# install.sh

set -e

# Variables
INSTALL_DIR="/opt/bmn-resolver"
USER="resolver"
GROUP="resolver"
LOG_DIR="/var/log/bmn-resolver"
DATA_DIR="/opt/bmn-resolver/data"

# Create user
if ! id "$USER" &>/dev/null; then
    useradd -r -s /bin/false -m -d "$INSTALL_DIR" "$USER"
fi

# Create directories
mkdir -p "$INSTALL_DIR" "$LOG_DIR" "$DATA_DIR"
chown -R "$USER:$GROUP" "$INSTALL_DIR" "$LOG_DIR" "$DATA_DIR"

# Copy files
cp bmn-resolver "$INSTALL_DIR/"
cp -r config "$INSTALL_DIR/"
cp .env.production "$INSTALL_DIR/.env"

# Set permissions
chmod 755 "$INSTALL_DIR/bmn-resolver"
chmod 600 "$INSTALL_DIR/.env"

# Install systemd service
cp bmn-resolver.service /etc/systemd/system/
systemctl daemon-reload

# Enable and start service
systemctl enable bmn-resolver
systemctl start bmn-resolver

echo "BMN Resolver installed successfully!"
echo "Check status: systemctl status bmn-resolver"
echo "View logs: journalctl -u bmn-resolver -f"
```

### Management Commands

```bash
# Start service
sudo systemctl start bmn-resolver

# Stop service
sudo systemctl stop bmn-resolver

# Restart service
sudo systemctl restart bmn-resolver

# Reload configuration
sudo systemctl reload bmn-resolver

# View status
sudo systemctl status bmn-resolver

# View logs
sudo journalctl -u bmn-resolver -f

# Enable auto-start
sudo systemctl enable bmn-resolver

# Disable auto-start
sudo systemctl disable bmn-resolver
```

## PM2 Deployment

### PM2 Configuration

Create `ecosystem.config.js`:

```javascript
module.exports = {
  apps: [{
    name: 'bmn-resolver',
    script: './bmn-resolver',
    args: '--production',
    instances: 'max',
    exec_mode: 'cluster',
    max_memory_restart: '4G',
    
    // Environment
    env: {
      NODE_ENV: 'production',
      LOG_LEVEL: 'info'
    },
    env_production: {
      NODE_ENV: 'production',
      LOG_LEVEL: 'warn'
    },
    
    // Logs
    error_file: '/var/log/bmn-resolver/error.log',
    out_file: '/var/log/bmn-resolver/output.log',
    log_file: '/var/log/bmn-resolver/combined.log',
    time: true,
    
    // Advanced features
    min_uptime: '10s',
    listen_timeout: 3000,
    kill_timeout: 5000,
    
    // Monitoring
    max_restarts: 10,
    restart_delay: 4000,
    
    // Auto-restart cron
    cron_restart: '0 3 * * *',
    
    // Watch for changes (development only)
    watch: false,
    ignore_watch: ['node_modules', 'logs', 'data'],
    
    // Graceful reload
    wait_ready: true,
    stop_exit_codes: [0]
  }]
};
```

### PM2 Commands

```bash
# Install PM2
npm install -g pm2

# Start application
pm2 start ecosystem.config.js

# Start with specific environment
pm2 start ecosystem.config.js --env production

# Scale instances
pm2 scale bmn-resolver 4

# View status
pm2 status

# View logs
pm2 logs bmn-resolver

# Monitor
pm2 monit

# Reload with zero downtime
pm2 reload bmn-resolver

# Stop application
pm2 stop bmn-resolver

# Delete from PM2
pm2 delete bmn-resolver

# Save PM2 state
pm2 save

# Setup startup script
pm2 startup systemd
pm2 save
```

## Kubernetes Deployment

### Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bmn-resolver
  namespace: bmn-system
  labels:
    app: bmn-resolver
spec:
  replicas: 3
  selector:
    matchLabels:
      app: bmn-resolver
  template:
    metadata:
      labels:
        app: bmn-resolver
    spec:
      serviceAccountName: bmn-resolver
      containers:
      - name: resolver
        image: bridgemenot/resolver:latest
        imagePullPolicy: Always
        ports:
        - name: http
          containerPort: 8080
        - name: metrics
          containerPort: 9090
        env:
        - name: NODE_ENV
          value: "production"
        - name: LOG_LEVEL
          value: "info"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: bmn-secrets
              key: database-url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: bmn-secrets
              key: redis-url
        envFrom:
        - configMapRef:
            name: bmn-config
        - secretRef:
            name: bmn-secrets
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        livenessProbe:
          httpGet:
            path: /api/v1/health
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /api/v1/health
            port: http
          initialDelaySeconds: 10
          periodSeconds: 5
        volumeMounts:
        - name: config
          mountPath: /app/config
        - name: logs
          mountPath: /var/log/bmn-resolver
      volumes:
      - name: config
        configMap:
          name: bmn-config
      - name: logs
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: bmn-resolver
  namespace: bmn-system
spec:
  selector:
    app: bmn-resolver
  ports:
  - name: http
    port: 80
    targetPort: 8080
  - name: metrics
    port: 9090
    targetPort: 9090
  type: ClusterIP
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: bmn-resolver
  namespace: bmn-system
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: bmn-resolver
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Helm Chart

```yaml
# Chart.yaml
apiVersion: v2
name: bmn-resolver
description: BMN Resolver Helm chart
type: application
version: 1.0.0
appVersion: "1.0.0"

# values.yaml
replicaCount: 3

image:
  repository: bridgemenot/resolver
  pullPolicy: Always
  tag: "latest"

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  className: "nginx"
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
  hosts:
    - host: api.bridgemenot.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: bmn-resolver-tls
      hosts:
        - api.bridgemenot.com

resources:
  limits:
    cpu: 2000m
    memory: 4Gi
  requests:
    cpu: 1000m
    memory: 2Gi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80

postgresql:
  enabled: true
  auth:
    username: resolver
    password: changeme
    database: bmn_resolver

redis:
  enabled: true
  auth:
    enabled: true
    password: changeme
```

## Production Checklist

### Pre-Deployment

- [ ] **Security Audit**
  - [ ] Review all dependencies
  - [ ] Scan for vulnerabilities
  - [ ] Validate input sanitization
  - [ ] Check authentication/authorization

- [ ] **Performance Testing**
  - [ ] Load testing completed
  - [ ] Stress testing completed
  - [ ] Memory leak testing
  - [ ] Connection pool sizing

- [ ] **Configuration**
  - [ ] Environment variables set
  - [ ] Secrets encrypted
  - [ ] Rate limits configured
  - [ ] CORS settings verified

- [ ] **Infrastructure**
  - [ ] Database backups configured
  - [ ] Redis persistence enabled
  - [ ] Log rotation set up
  - [ ] Monitoring alerts configured

### Deployment

- [ ] **Blue-Green Deployment**
  ```bash
  # Deploy to green environment
  ./deploy.sh green
  
  # Run smoke tests
  ./test-deployment.sh green
  
  # Switch traffic
  ./switch-traffic.sh green
  
  # Monitor for issues
  ./monitor.sh --duration 1h
  
  # Rollback if needed
  ./switch-traffic.sh blue
  ```

- [ ] **Database Migrations**
  ```bash
  # Backup database
  pg_dump -h localhost -U resolver bmn_resolver > backup.sql
  
  # Run migrations
  ./migrate.sh up
  
  # Verify migrations
  ./migrate.sh status
  ```

- [ ] **Health Checks**
  ```bash
  # API health
  curl https://api.bridgemenot.com/v1/health
  
  # Chain connectivity
  curl https://api.bridgemenot.com/v1/chains
  
  # Database connectivity
  curl https://api.bridgemenot.com/v1/health/detailed
  ```

### Post-Deployment

- [ ] **Monitoring**
  - [ ] CPU usage < 70%
  - [ ] Memory usage < 80%
  - [ ] Response time < 100ms
  - [ ] Error rate < 0.1%

- [ ] **Verification**
  - [ ] Create test order
  - [ ] Verify order matching
  - [ ] Check WebSocket connections
  - [ ] Test all endpoints

- [ ] **Documentation**
  - [ ] Update deployment docs
  - [ ] Document any issues
  - [ ] Update runbooks
  - [ ] Notify team

## Rollback Procedures

### Docker Rollback

```bash
# List previous images
docker images | grep bmn-resolver

# Rollback to previous version
docker-compose down
docker-compose up -d bmn-resolver:previous-tag
```

### Kubernetes Rollback

```bash
# View rollout history
kubectl rollout history deployment/bmn-resolver -n bmn-system

# Rollback to previous version
kubectl rollout undo deployment/bmn-resolver -n bmn-system

# Rollback to specific revision
kubectl rollout undo deployment/bmn-resolver --to-revision=2 -n bmn-system
```

### Database Rollback

```bash
# Restore from backup
pg_restore -h localhost -U resolver -d bmn_resolver backup.sql

# Or rollback migrations
./migrate.sh down --steps 1
```

## Monitoring Setup

### Prometheus Configuration

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'bmn-resolver'
    static_configs:
      - targets: ['resolver:9090']
    metrics_path: '/metrics'
```

### Grafana Dashboard

Import the BMN Resolver dashboard:
- Dashboard ID: 12345
- Or use `grafana/dashboards/bmn-resolver.json`

### Alerts Configuration

```yaml
# alerts.yml
groups:
  - name: bmn-resolver
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: High error rate detected

      - alert: HighMemoryUsage
        expr: process_resident_memory_bytes / 1024 / 1024 / 1024 > 3.5
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: Memory usage above 3.5GB

      - alert: ChainDisconnected
        expr: chain_connected == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: Chain {{ $labels.chain_id }} disconnected
```

## Troubleshooting

### Common Issues

1. **WebSocket Connection Failures**
   ```bash
   # Check WebSocket endpoints
   wscat -c wss://eth-mainnet.g.alchemy.com/v2/YOUR_KEY
   
   # Verify firewall rules
   sudo iptables -L -n | grep 8080
   ```

2. **Database Connection Issues**
   ```bash
   # Test connection
   psql -h localhost -U resolver -d bmn_resolver -c "SELECT 1"
   
   # Check connection pool
   SELECT count(*) FROM pg_stat_activity WHERE datname = 'bmn_resolver';
   ```

3. **High Memory Usage**
   ```bash
   # Analyze memory usage
   deno eval "console.log(Deno.memoryUsage())"
   
   # Check for leaks
   deno run --v8-flags=--expose-gc script.ts
   ```

4. **Order Matching Delays**
   ```bash
   # Check order book size
   curl http://localhost:8080/api/v1/stats
   
   # Monitor matching performance
   tail -f /var/log/bmn-resolver/output.log | grep "matching"
   ```