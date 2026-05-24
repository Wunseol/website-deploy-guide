> 📍 [云部署科技树](../../README.md) › [大型项目云部署](../00-大型项目云部署知识体系.md) › [案例库](../00-大型项目云部署知识体系.md) › SaaS多租户架构部署
> ⬆️ [上一篇](01-电商平台容器化部署.md) | 📋 [目录](../00-大型项目云部署知识体系.md) | ⬇️ [下一篇](03-混合云灾备方案.md)

# SaaS多租户架构部署

## 一、项目背景

一家企业级 SaaS 公司，核心产品是项目管理工具，已有 500+ 企业客户，需要从单租户架构升级为多租户架构，支持租户隔离、弹性伸缩和按需计费。

**企业画像：**

| 维度 | 描述 |
|------|------|
| 行业 | 企业 SaaS |
| 规模 | 150 人（研发 60 人 + 运营 90 人） |
| 客户数 | 500+ 企业 |
| 日活用户 | 5 万+ |
| 核心痛点 | 租户隔离不足、扩容困难、计费不灵活 |

---

## 二、需求分析

### 2.1 多租户核心需求

| 需求 | 优先级 | 说明 |
|------|--------|------|
| 数据隔离 | P0 | 租户间数据完全隔离 |
| 性能隔离 | P0 | 一个租户不影响其他租户 |
| 弹性伸缩 | P0 | 按租户规模自动扩缩容 |
| 按需计费 | P0 | 按用户数/功能/用量计费 |
| 自助开通 | P1 | 租户自助注册和配置 |
| 定制化 | P2 | 大客户支持定制化部署 |

### 2.2 多租户隔离模型

| 模型 | 隔离级别 | 成本 | 运维复杂度 | 适用场景 |
|------|----------|------|-----------|----------|
| 共享数据库 | 逻辑隔离 | 低 | 低 | 小型 SaaS |
| 独立 Schema | 中等隔离 | 中 | 中 | 中型 SaaS |
| 独立数据库 | 物理隔离 | 高 | 高 | 大客户 |
| 独立集群 | 完全隔离 | 极高 | 极高 | 金融/政务 |

---

## 三、方案设计

### 3.1 技术选型

| 组件 | 选型 | 理由 |
|------|------|------|
| 前端 | React + Micro-frontend | 多租户 UI 定制 |
| API 网关 | Kong | 租户路由 + 限流 |
| 后端服务 | Node.js + Java | 核心服务 + 计算服务 |
| 数据库 | PostgreSQL (Schema 隔离) | 中等隔离 + 成本平衡 |
| 缓存 | Redis Cluster | 租户前缀隔离 |
| 消息队列 | RabbitMQ | 租户消息隔离 |
| 容器编排 | K8s | 弹性伸缩 |
| 监控 | Prometheus + Grafana | 多租户监控 |

### 3.2 架构图

```text
租户浏览器
    │
    ▼
  API 网关（Kong）
    │ 租户识别（Header/Domain）
    │ 限流（按租户配额）
    │ 路由（按租户版本）
    ▼
  K8s Ingress
    │
    ├─ 核心服务（共享集群）
    │   ├─ 认证服务（识别租户）
    │   ├─ 项目服务（Schema 隔离）
    │   ├─ 任务服务（Schema 隔离）
    │   └─ 通知服务（租户前缀）
    │
    ├─ 大客户专属集群（独立部署）
    │   └─ VIP 租户 A 的全部服务
    │
    └─ 数据层
        ├─ PostgreSQL（Schema 隔离）
        ├─ Redis（前缀隔离）
        └─ 对象存储（Bucket 隔离）
```

---

## 四、数据隔离实现

### 4.1 PostgreSQL Schema 隔离

```sql
-- 创建租户 Schema
CREATE SCHEMA tenant_abc;
CREATE SCHEMA tenant_xyz;

-- 租户表结构
CREATE TABLE tenant_abc.projects (...);
CREATE TABLE tenant_abc.tasks (...);
CREATE TABLE tenant_xyz.projects (...);
CREATE TABLE tenant_xyz.tasks (...);

-- 租户连接池路由
-- 应用层根据租户 ID 设置 search_path
SET search_path TO tenant_abc, public;
```

### 4.2 Redis 租户隔离

```text
Key 命名规范：
  tenant:{tenant_id}:cache:{key}
  tenant:abc:cache:project_list
  tenant:xyz:cache:user_settings

租户配额控制：
  每个租户 Redis 内存上限：100MB
  超出后淘汰策略：allkeys-lru
```

### 4.3 对象存储隔离

```text
Bucket 策略：
  - 共享 Bucket + 租户前缀：s3://saas-data/tenant-abc/uploads/
  - 独立 Bucket（大客户）：s3://tenant-abc-data/

访问控制：
  - STS 临时凭证
  - 按租户 IAM 策略
  - 上传大小限制
```

---

## 五、弹性伸缩

### 5.1 按租户规模分级

| 租户等级 | 用户数 | 资源配额 | 部署方式 |
|----------|--------|----------|----------|
| 免费版 | < 10 | 共享集群，CPU 0.5核 | 共享 Pod |
| 基础版 | 10-50 | 共享集群，CPU 1核 | 共享 Pod |
| 专业版 | 50-500 | 共享集群，CPU 2核 | 独立 Pod |
| 企业版 | 500+ | 独立集群 | 独立部署 |

### 5.2 HPA 配置

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: project-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: project-service
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
```

---

## 六、计费系统

### 6.1 计费模型

| 计费维度 | 计量方式 | 单价示例 |
|----------|----------|----------|
| 用户数 | 按月活用户数 | ¥30/用户/月 |
| 存储量 | 按月均存储量 | ¥0.1/GB/月 |
| API 调用 | 按月调用次数 | ¥0.001/次 |
| 高级功能 | 按功能模块 | ¥100/模块/月 |

### 6.2 用量采集

```text
用量采集架构：

API 请求 → 网关记录 → 消息队列 → 用量聚合 → 计费系统
                                        │
                                        ▼
                                   账单生成
```

---

## 七、验收标准

| 验收项 | 标准 | 验证方法 |
|--------|------|----------|
| 数据隔离 | 租户间不可互访数据 | 跨租户访问测试 |
| 性能隔离 | 单租户负载不影响其他 | 压力测试 |
| 弹性伸缩 | 10 分钟内完成扩容 | 实际测试 |
| 计费准确 | 用量统计误差 < 1% | 对账验证 |
| 自助开通 | 5 分钟内完成注册 | 实际测试 |

---

## 延伸学习

- [01-容器化微服务方案](../02-方案设计/01-容器化微服务方案.md) — 容器化微服务方案理论
- [05-安全合规与审计](../01-基础知识/05-安全合规与审计.md) — 多租户安全隔离要求
