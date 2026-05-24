> 📍 [云部署科技树](../../README.md) › [中小企业云部署](../00-中小企业云部署知识体系.md) › [案例库](../00-中小企业云部署知识体系.md) › 小型API服务部署
> ⬆️ [上一篇](02-50人公司博客与官网.md) | 📋 [目录](../00-中小企业云部署知识体系.md) | ⬇️ [下一篇](../../03-大型项目云部署/00-大型项目云部署知识体系.md)

# 小型API服务部署

## 一、项目背景

一家 20 人的 SaaS 创业公司，核心产品是一个数据查询 API 服务，为客户提供实时数据接口。需要部署高可用的 API 服务，确保 7×24 小时稳定运行，支持日均 10 万次 API 调用。

**企业画像：**

| 维度 | 描述 |
|------|------|
| 行业 | 数据服务 SaaS |
| 规模 | 20 人（后端 5 人 + 前端 3 人 + 运维 1 人 + 其他 11 人） |
| 技术水平 | 后端团队熟悉 Node.js/Python |
| 核心需求 | API 服务 + 数据库 + 监控 |
| 预算 | 月均 ¥800-1200 |
| SLA 要求 | 99.9% 可用性 |

---

## 二、需求分析

### 2.1 功能需求

| 需求 | 优先级 | 说明 |
|------|--------|------|
| RESTful API | P0 | 数据查询接口 |
| API 认证 | P0 | API Key / JWT 认证 |
| 限流 | P0 | 防止滥用 |
| 数据库 | P0 | MySQL/PostgreSQL |
| 缓存 | P1 | Redis 缓存热点数据 |
| 监控 | P1 | 服务健康监控 |
| 日志 | P1 | 请求日志和错误日志 |
| CI/CD | P1 | 自动化部署 |
| API 文档 | P2 | Swagger/OpenAPI |

### 2.2 非功能需求

| 需求 | 目标值 |
|------|--------|
| API 响应时间 | P99 < 200ms |
| 可用性 | > 99.9% |
| 日均调用量 | 10 万次 |
| 峰值 QPS | 100 |
| 故障恢复 | < 10 分钟 |

---

## 三、方案设计

### 3.1 技术选型

| 组件 | 选型 | 理由 |
|------|------|------|
| API 框架 | Node.js + Express | 团队熟悉 |
| 数据库 | PostgreSQL 15 | 功能强大、性能优秀 |
| 缓存 | Redis 7 | 热点数据缓存 |
| 进程管理 | PM2 | Node.js 进程管理 |
| 反向代理 | Nginx | 负载均衡 + SSL |
| 监控 | Prometheus + Grafana | 全栈监控 |
| CI/CD | GitHub Actions | 自动化部署 |
| 日志 | Winston + ELK | 结构化日志 |

### 3.2 架构图

```text
客户端
    │
    ▼
  DNS 解析
    │
    ▼
  Nginx（负载均衡 + SSL 终端）
    │
    ├─ /api/* → PM2 Cluster（Node.js × 2）
    │              │
    │              ├─ Redis 缓存
    │              │
    │              └─ PostgreSQL 主库
    │
    └─ /docs → API 文档（静态）

  监控体系
    │
    ├─ Prometheus（指标采集）
    ├─ Grafana（可视化仪表盘）
    └─ AlertManager（告警通知）
```

---

## 四、服务选型

### 4.1 服务器配置

| 服务器 | 规格 | 用途 | 月费 |
|--------|------|------|------|
| API 服务器 | 2核4G | Node.js API 服务 | ¥120 |
| 数据库服务器 | 2核8G | PostgreSQL + Redis | ¥200 |
| 监控服务器 | 1核2G | Prometheus + Grafana | ¥50 |
| **合计** | — | — | **¥370** |

### 4.2 完整费用预估

| 费用项 | 月费 | 年费 |
|--------|------|------|
| 服务器 | ¥370 | ¥4440 |
| RDS（备选） | ¥200 | ¥2400 |
| CDN | ¥30 | ¥360 |
| 域名 | — | ¥60 |
| 监控服务 | 免费/¥50 | ¥0-600 |
| **合计** | **¥400-600** | **¥5260-7860** |

---

## 五、实施步骤

### 5.1 Node.js API 服务配置

**PM2 生态系统配置（ecosystem.config.js）：**

```javascript
module.exports = {
  apps: [{
    name: 'api-service',
    script: './dist/server.js',
    instances: 'max',
    exec_mode: 'cluster',
    max_memory_restart: '500M',
    env_production: {
      NODE_ENV: 'production',
      PORT: 3000,
      DATABASE_URL: 'postgresql://user:pass@db-host:5432/api_db',
      REDIS_URL: 'redis://redis-host:6379',
    },
    error_file: '/var/log/api/error.log',
    out_file: '/var/log/api/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    merge_logs: true,
    max_restarts: 10,
    restart_delay: 4000,
  }],
}
```

### 5.2 Nginx 反向代理配置

```nginx
upstream api_backend {
    least_conn;
    server 127.0.0.1:3000;
    keepalive 64;
}

server {
    listen 443 ssl http2;
    server_name api.company.com;

    ssl_certificate /etc/letsencrypt/live/api.company.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.company.com/privkey.pem;

    # 限流配置
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=30r/s;
    limit_req zone=api_limit burst=50 nodelay;

    # API 代理
    location /api/ {
        proxy_pass http://api_backend/;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_send_timeout 30s;
        proxy_read_timeout 30s;

        proxy_buffering on;
        proxy_buffer_size 4k;
        proxy_buffers 8 4k;
    }

    # 健康检查端点
    location /health {
        proxy_pass http://api_backend/health;
        access_log off;
    }

    # API 文档
    location /docs {
        alias /var/www/api-docs;
        index index.html;
    }

    # 安全头
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Strict-Transport-Security "max-age=31536000" always;

    access_log /var/log/nginx/api.access.log;
    error_log /var/log/nginx/api.error.log;
}
```

### 5.3 API 限流实现

```javascript
import rateLimit from 'express-rate-limit'
import RedisStore from 'rate-limit-redis'
import { createClient } from 'redis'

const redisClient = createClient({ url: process.env.REDIS_URL })
await redisClient.connect()

const apiLimiter = rateLimit({
  store: new RedisStore({
    sendCommand: (...args) => redisClient.sendCommand(args),
  }),
  windowMs: 60 * 1000,
  max: 100,
  message: { error: 'Too many requests, please try again later.' },
  standardHeaders: true,
  legacyHeaders: false,
})

app.use('/api/', apiLimiter)
```

### 5.4 监控配置

**Prometheus 配置（prometheus.yml）：**

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'api-service'
    static_configs:
      - targets: ['api-server:3000']
    metrics_path: /metrics

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['api-server:9100', 'db-server:9100']

  - job_name: 'nginx'
    static_configs:
      - targets: ['api-server:9113']
```

**告警规则（alert_rules.yml）：**

```yaml
groups:
  - name: api_alerts
    rules:
      - alert: APIDown
        expr: up{job="api-service"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "API service is down"

      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "API error rate > 5%"

      - alert: HighLatency
        expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 0.5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "API P99 latency > 500ms"
```

### 5.5 CI/CD 配置

```yaml
name: Deploy API Service

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test
      - run: npm run lint

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build
        run: |
          npm ci
          npm run build

      - name: Deploy
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: deploy
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /opt/api-service
            git pull origin main
            npm ci --production
            npm run build
            pm2 reload ecosystem.config.js --env production
            sleep 5
            curl -f http://localhost:3000/health || pm2 restart api-service
```

---

## 六、验收标准

| 验收项 | 标准 | 验证方法 |
|--------|------|----------|
| API 响应 | P99 < 200ms | 压力测试 |
| 可用性 | > 99.9% | 监控数据 |
| 限流 | 超限返回 429 | 压力测试 |
| 监控 | 指标采集正常 | Grafana 仪表盘 |
| 告警 | 故障 1 分钟内通知 | 模拟故障 |
| CI/CD | Push 后 5 分钟上线 | 实际测试 |
| 日志 | 结构化日志可查询 | ELK 查询 |
| 安全 | 无高危漏洞 | 安全扫描 |

---

## 七、运维建议

### 7.1 日常运维清单

| 维护项 | 频率 | 说明 |
|--------|------|------|
| 监控检查 | 每日 | 查看仪表盘 |
| 日志审查 | 每日 | 检查错误日志 |
| 依赖更新 | 每月 | 安全更新 |
| 数据库维护 | 每月 | VACUUM、索引优化 |
| 备份验证 | 每月 | 恢复测试 |
| 压力测试 | 每季度 | 验证容量 |
| 安全审计 | 每季度 | 漏洞扫描 |

### 7.2 数据库维护

```bash
# PostgreSQL 定期维护
# 每周执行 VACUUM ANALYZE
psql -U postgres -c "VACUUM ANALYZE;"

# 每月重建碎片化严重的索引
psql -U postgres -c "REINDEX DATABASE api_db;"

# 备份
pg_dump -U postgres api_db | gzip > /backup/db-$(date +%Y%m%d).sql.gz
```

---

## 延伸学习

- [06-反向代理配置详解](../01-基础知识/06-反向代理配置详解.md) — API 服务部署理论基础
- [03-域名注册](../01-基础知识/03-域名注册.md) — 数据库管理知识
