> 📍 [云部署科技树](../../README.md) › [中小企业云部署](../00-中小企业云部署知识体系.md) › [方案设计](../00-中小企业云部署知识体系.md) › API服务方案
> ⬆️ [上一篇](02-博客与CMS方案.md) | 📋 [目录](../00-中小企业云部署知识体系.md) | ⬇️ [下一篇](04-私有云存储方案.md)

# 🔌 API服务方案

后端服务是网站和应用的核心逻辑层，负责处理业务逻辑、数据存取和 API 接口。本章将介绍四种主流后端技术栈的部署方法：Node.js、Python、Java 和 Go，覆盖从环境搭建到生产级进程管理的完整流程。

> ℹ️ **提示：关于操作系统**
>
> 本教程以 **Ubuntu 22.04/24.04 LTS** 为例进行讲解。所有后端服务部署后，通常都需要通过 Nginx 反向代理对外提供服务，如果你还没有安装 Nginx，请先参考[服务器环境搭建](../../00-通用基础/01-云计算与服务器基础.md)。

---

## Node.js

### 简介

Node.js 是基于 Chrome V8 引擎的 JavaScript 运行时，使 JavaScript 能够在服务器端运行。它采用事件驱动、非阻塞 I/O 模型，非常适合处理高并发的网络请求，是目前最流行的后端技术之一。

### 适用场景

- RESTful API 服务
- 实时应用（WebSocket、聊天、推送）
- SSR 服务端渲染（Next.js、Nuxt.js）
- 微服务与 Serverless

### 部署步骤

#### 步骤 1：安装 nvm 和 Node.js

推荐使用 nvm（Node Version Manager）管理 Node.js 版本，方便在多个版本之间切换。

```bash
# 安装 nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# 加载 nvm
source ~/.bashrc

# 安装 LTS 版本的 Node.js
nvm install --lts

# 设置默认版本
nvm use --lts
nvm alias default node

# 验证安装
node -v
npm -v
```

#### 步骤 2：安装 PM2 进程管理器

PM2 是 Node.js 生产环境的进程管理器，提供进程守护、自动重启、负载均衡、日志管理等功能。

```bash
npm install -g pm2

# 验证安装
pm2 -v
```

#### 步骤 3：部署应用代码

```bash
# 创建应用目录
sudo mkdir -p /var/www/myapp
sudo chown $USER:$USER /var/www/myapp

# 上传代码（方式一：使用 git）
cd /var/www/myapp
git clone https://github.com/your-username/your-repo.git .

# 上传代码（方式二：使用 scp 从本地上传）
# 在本地电脑执行：
# scp -r ./dist/* user@服务器IP:/var/www/myapp/

# 安装依赖
npm install --production
```

#### 步骤 4：使用 PM2 启动应用

```bash
cd /var/www/myapp

# 启动应用
pm2 start app.js --name myapp

# 或者启动 npm 脚本
pm2 start npm --name myapp -- start

# 或者使用 ecosystem 配置文件（推荐）
pm2 start ecosystem.config.js
```

PM2 生态系统配置文件示例：

**📄 /var/www/myapp/ecosystem.config.js**

```javascript
module.exports = {
  apps: [
    {
      name: "myapp",
      script: "app.js",
      cwd: "/var/www/myapp",
      instances: "max",
      exec_mode: "cluster",
      env: {
        NODE_ENV: "production",
        PORT: 3000,
      },
      max_memory_restart: "500M",
      error_file: "/var/log/pm2/myapp-error.log",
      out_file: "/var/log/pm2/myapp-out.log",
      log_date_format: "YYYY-MM-DD HH:mm:ss Z",
      merge_logs: true,
      autorestart: true,
      max_restarts: 10,
      restart_delay: 4000,
      watch: false,
    },
  ],
};
```

```bash
# 创建日志目录
sudo mkdir -p /var/log/pm2
sudo chown $USER:$USER /var/log/pm2

# 使用配置文件启动
pm2 start ecosystem.config.js
```

#### 步骤 5：配置 Nginx 反向代理

**📄 /etc/nginx/sites-available/myapp**

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
# 启用站点配置
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/

# 测试配置
sudo nginx -t

# 重载 Nginx
sudo systemctl reload nginx
```

#### 步骤 6：设置 PM2 开机自启

```bash
# 生成开机启动脚本
pm2 startup

# PM2 会输出一条命令，复制并执行该命令（需要 sudo 权限）
# 例如：sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup ...

# 保存当前进程列表（重启后自动恢复）
pm2 save
```

### PM2 常用命令

| 命令 | 作用 |
| --- | --- |
| `pm2 start app.js --name myapp` | 启动应用并命名 |
| `pm2 stop myapp` | 停止应用 |
| `pm2 restart myapp` | 重启应用 |
| `pm2 delete myapp` | 删除应用 |
| `pm2 list` | 查看所有应用状态 |
| `pm2 info myapp` | 查看应用详细信息 |
| `pm2 logs myapp` | 查看应用日志 |
| `pm2 logs myapp --lines 100` | 查看最近 100 行日志 |
| `pm2 monit` | 实时监控面板 |
| `pm2 reload myapp` | 零停机重载（cluster 模式） |
| `pm2 scale myapp 4` | 扩展到 4 个实例 |

### 常见问题

#### 端口冲突

```bash
# 查看端口占用
sudo lsof -i :3000

# 或使用 ss 命令
sudo ss -tlnp | grep 3000

# 终止占用端口的进程
sudo kill -9 $(sudo lsof -t -i:3000)
```

#### 内存泄漏

```bash
# 使用 PM2 监控内存
pm2 monit

# 设置内存上限自动重启
pm2 start app.js --name myapp --max-memory-restart 500M

# 生成堆快照分析内存泄漏
pm2 start app.js --name myapp --node-args="--inspect"
```

> 💡 **小贴士：** 如果应用频繁因内存泄漏重启，建议使用 `--max-memory-restart` 作为临时方案，同时排查代码中的泄漏点。常见原因包括：全局变量持续增长、事件监听器未移除、闭包引用大对象等。

---

## Python

### 简介

Python 是一种通用编程语言，以简洁优雅的语法和丰富的生态著称。在 Web 后端领域，Django、Flask 和 FastAPI 是最流行的三个框架，分别适用于全功能开发、轻量级应用和高性能 API。

### 适用场景

- API 服务（FastAPI、Flask）
- 全功能 Web 应用（Django）
- 数据处理与科学计算
- AI/ML 应用部署

### 部署步骤

#### 步骤 1：安装 Python 3 和 venv

```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip -y

# 验证安装
python3 --version
```

#### 步骤 2：部署应用代码

```bash
# 创建应用目录
sudo mkdir -p /var/www/myapp
sudo chown $USER:$USER /var/www/myapp

cd /var/www/myapp

# 上传代码（使用 git 或 scp）
git clone https://github.com/your-username/your-repo.git .

# 创建虚拟环境
python3 -m venv venv

# 激活虚拟环境
source venv/bin/activate

# 安装依赖
pip install -r requirements.txt

# 安装 Gunicorn（WSGI 应用）或 Uvicorn（ASIO 应用）
pip install gunicorn
# 或
pip install uvicorn
```

#### 步骤 3：测试应用运行

```bash
# Django 应用
gunicorn myproject.wsgi:application --bind 127.0.0.1:8000

# Flask 应用
gunicorn app:app --bind 127.0.0.1:8000

# FastAPI 应用
uvicorn main:app --host 127.0.0.1 --port 8000
```

确认应用正常运行后，按 `Ctrl+C` 停止测试。

#### 步骤 4：配置 Systemd 服务

**📄 /etc/systemd/system/myapp.service**

```ini
[Unit]
Description=My Python Application
After=network.target

[Service]
Type=notify
User=www-data
Group=www-data
WorkingDirectory=/var/www/myapp
Environment="PATH=/var/www/myapp/venv/bin"
EnvironmentFile=/var/www/myapp/.env
ExecStart=/var/www/myapp/venv/bin/gunicorn \
          --workers 4 \
          --bind 127.0.0.1:8000 \
          --timeout 120 \
          --access-logfile /var/log/myapp/access.log \
          --error-logfile /var/log/myapp/error.log \
          myproject.wsgi:application
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

> ℹ️ **提示：** 如果使用 FastAPI，将 `ExecStart` 替换为：
>
> `ExecStart=/var/www/myapp/venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000 --workers 4`
>
> 并将 `Type=notify` 改为 `Type=simple`。

```bash
# 创建日志目录
sudo mkdir -p /var/log/myapp
sudo chown www-data:www-data /var/log/myapp

# 设置应用目录权限
sudo chown -R www-data:www-data /var/www/myapp

# 重载 systemd 配置
sudo systemctl daemon-reload

# 启动服务
sudo systemctl start myapp

# 设置开机自启
sudo systemctl enable myapp

# 查看状态
sudo systemctl status myapp
```

#### 步骤 5：配置 Nginx 反向代理

**📄 /etc/nginx/sites-available/myapp**

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    # 静态文件（Django collectstatic 输出目录）
    location /static/ {
        alias /var/www/myapp/staticfiles/;
    }

    location /media/ {
        alias /var/www/myapp/media/;
    }

    # 反向代理到 Gunicorn
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 常见问题

#### 虚拟环境路径问题

确保 Systemd 服务中的 `PATH` 和 `ExecStart` 都指向虚拟环境内的可执行文件，而不是系统全局的 Python。

#### 权限问题

```bash
# 确保应用目录和日志目录的所有者正确
sudo chown -R www-data:www-data /var/www/myapp
sudo chown -R www-data:www-data /var/log/myapp

# 检查 SELinux（如果启用了）
sudo setenforce 0  # 临时关闭测试
```

#### Gunicorn Worker 数量

推荐公式：`workers = 2 × CPU核心数 + 1`

```bash
# 查看 CPU 核心数
nproc

# 例如 2 核服务器，设置 5 个 worker
gunicorn --workers 5 ...
```

---

## Java

### 简介

Java 是企业级后端开发的主流语言，以"一次编写，到处运行"的跨平台特性和成熟的生态著称。Spring Boot 是目前最流行的 Java Web 框架，极大简化了 Spring 应用的配置和部署。

### 适用场景

- Spring Boot 企业应用
- 微服务架构
- 高并发交易系统
- 大数据处理

### 部署步骤

#### 步骤 1：安装 JDK

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y

# 验证安装
java -version

# javac -version
```

如果需要安装其他版本的 JDK：

```bash
# 查看可用的 JDK 版本
apt search openjdk-.*-jdk

# 安装 JDK 21
sudo apt install openjdk-21-jdk -y

# 管理多个 Java 版本
sudo update-alternatives --config java
```

#### 步骤 2：上传 jar 包

```bash
# 创建应用目录
sudo mkdir -p /var/www/myapp
sudo chown $USER:$USER /var/www/myapp

# 从本地上传 jar 包
# 在本地电脑执行：
# scp target/myapp-1.0.0.jar user@服务器IP:/var/www/myapp/

# 或在服务器上直接下载
# cd /var/www/myapp
# wget https://your-repo.com/myapp-1.0.0.jar -O myapp.jar
```

#### 步骤 3：配置 Systemd 服务

**📄 /etc/systemd/system/myapp.service**

```ini
[Unit]
Description=My Java Application
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/myapp
ExecStart=/usr/bin/java \
          -Xms512m \
          -Xmx1024m \
          -XX:+UseG1GC \
          -XX:MaxGCPauseMillis=200 \
          -Dspring.profiles.active=prod \
          -Dserver.port=8080 \
          -jar /var/www/myapp/myapp.jar
Restart=always
RestartSec=10
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

JVM 参数说明：

| 参数 | 说明 |
| --- | --- |
| `-Xms512m` | JVM 初始堆内存 |
| `-Xmx1024m` | JVM 最大堆内存 |
| `-XX:+UseG1GC` | 使用 G1 垃圾收集器 |
| `-XX:MaxGCPauseMillis=200` | 目标最大 GC 停顿时间 |
| `-Dspring.profiles.active=prod` | Spring Boot 激活的配置文件 |
| `-Dserver.port=8080` | 应用监听端口 |

```bash
# 设置文件权限
sudo chown -R www-data:www-data /var/www/myapp

# 重载 systemd 配置
sudo systemctl daemon-reload

# 启动服务
sudo systemctl start myapp

# 设置开机自启
sudo systemctl enable myapp

# 查看状态
sudo systemctl status myapp

# 查看日志
sudo journalctl -u myapp -f
```

#### 步骤 4：配置 Nginx 反向代理

**📄 /etc/nginx/sites-available/myapp**

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket 支持（如果需要）
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # 超时设置
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 120s;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 常见问题

#### 内存配置

Java 应用的内存占用 = 堆内存（-Xmx）+ 非堆内存（Metaspace、线程栈、直接内存等），通常非堆内存约占堆内存的 50%-100%。

```bash
# 查看应用实际内存占用
ps aux | grep myapp

# 建议配置：-Xmx 设置为服务器可用内存的 50%-70%
# 例如 4GB 内存的服务器：
# -Xms1g -Xmx2g
```

#### GC 调优

```bash
# 查看 GC 日志（JDK 17+）
# 在 ExecStart 中添加 JVM 参数：
-XX:+PrintGCDetails
-XX:+PrintGCDateStamps
-Xlog:gc*:file=/var/log/myapp/gc.log:time,uptime,level,tags

# 使用 jstat 实时查看 GC 情况
jstat -gcutil <pid> 1000
```

#### 应用启动慢

Spring Boot 应用首次启动可能较慢，可以通过以下方式优化：

```bash
# 开启懒加载
-Dspring.main.lazy-initialization=true

# 使用 Spring Boot 分层 jar 加速构建
# 在 pom.xml 中配置分层工具
```

---

## Go

### 简介

Go（Golang）是 Google 开发的编译型语言，以编译速度快、运行效率高、部署简单著称。Go 编译后生成单个二进制文件，无需运行时环境，是微服务和云原生应用的首选语言之一。

### 适用场景

- 高性能 API 服务
- 微服务架构
- CLI 命令行工具
- 网络编程与中间件

### 部署步骤

#### 步骤 1：编译二进制文件

Go 应用的部署非常简单，只需要编译出一个二进制文件即可运行。

**方式一：在服务器上编译**

```bash
# 安装 Go（如果需要在服务器上编译）
wget https://go.dev/dl/go1.22.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.22.0.linux-amd64.tar.gz

# 配置环境变量
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc

# 验证安装
go version

# 编译应用
cd /path/to/your/project
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o myapp -ldflags="-s -w" .
```

**方式二：在本地交叉编译后上传（推荐）**

```bash
# 在本地开发机上编译 Linux 二进制文件
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o myapp -ldflags="-s -w" .

# 上传到服务器
scp myapp user@服务器IP:/var/www/myapp/
```

编译参数说明：

| 参数 | 说明 |
| --- | --- |
| `CGO_ENABLED=0` | 禁用 CGO，生成纯静态二进制文件 |
| `GOOS=linux` | 目标操作系统 |
| `GOARCH=amd64` | 目标 CPU 架构 |
| `-ldflags="-s -w"` | 去除调试信息，减小文件体积 |

#### 步骤 2：配置 Systemd 服务

```bash
# 创建应用目录
sudo mkdir -p /var/www/myapp

# 上传二进制文件和配置文件
# scp myapp config.yaml user@服务器IP:/var/www/myapp/

# 设置执行权限
chmod +x /var/www/myapp/myapp
```

**📄 /etc/systemd/system/myapp.service**

```ini
[Unit]
Description=My Go Application
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/myapp
ExecStart=/var/www/myapp/myapp --config /var/www/myapp/config.yaml
Restart=always
RestartSec=5
LimitNOFILE=65536

# 环境变量
Environment=GIN_MODE=release
EnvironmentFile=/var/www/myapp/.env

# 安全加固
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/www/myapp/data /var/log/myapp

[Install]
WantedBy=multi-user.target
```

```bash
# 设置文件权限
sudo chown -R www-data:www-data /var/www/myapp

# 重载 systemd 配置
sudo systemctl daemon-reload

# 启动服务
sudo systemctl start myapp

# 设置开机自启
sudo systemctl enable myapp

# 查看状态
sudo systemctl status myapp
```

#### 步骤 3：配置 Nginx 反向代理

**📄 /etc/nginx/sites-available/myapp**

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Go 应用通常处理速度很快，可以适当缩短超时
        proxy_connect_timeout 30s;
        proxy_send_timeout 30s;
        proxy_read_timeout 60s;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 交叉编译

Go 的交叉编译非常方便，只需设置 `GOOS` 和 `GOARCH` 环境变量即可编译出不同平台和架构的二进制文件：

```bash
# 编译 Linux AMD64
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o myapp-linux-amd64 .

# 编译 Linux ARM64（适用于 ARM 服务器，如 AWS Graviton）
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o myapp-linux-arm64 .

# 编译 macOS ARM64（Apple Silicon）
CGO_ENABLED=0 GOOS=darwin GOARCH=arm64 go build -o myapp-darwin-arm64 .

# 编译 Windows AMD64
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -o myapp-windows-amd64.exe .
```

常用 GOOS/GOARCH 组合：

| GOOS | GOARCH | 目标平台 |
| --- | --- | --- |
| linux | amd64 | Linux 64 位（最常见的服务器架构） |
| linux | arm64 | Linux ARM 64 位（ARM 服务器、树莓派 4+） |
| darwin | amd64 | macOS Intel |
| darwin | arm64 | macOS Apple Silicon |
| windows | amd64 | Windows 64 位 |

### 常见问题

#### 二进制文件无法执行

```bash
# 检查文件是否有执行权限
ls -la /var/www/myapp/myapp

# 添加执行权限
chmod +x /var/www/myapp/myapp

# 检查文件架构是否匹配
file /var/www/myapp/myapp
# 正确输出：ELF 64-bit LSB executable, x86-64, ...

# 如果显示 "cannot execute binary file"，说明编译架构不对
# 需要重新用正确的 GOOS/GOARCH 编译
```

#### 端口绑定失败

```bash
# 检查端口是否被占用
sudo ss -tlnp | grep 8080

# 检查应用是否在运行
sudo systemctl status myapp

# 查看应用日志
sudo journalctl -u myapp -n 50 --no-pager
```

#### 优雅关闭

Go 应用需要正确处理信号才能实现优雅关闭，在代码中应捕获 `SIGTERM` 信号：

```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    server := &http.Server{Addr: ":8080"}

    go func() {
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatalf("Server error: %v", err)
        }
    }()

    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    log.Println("Shutting down server...")
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        log.Fatalf("Server forced to shutdown: %v", err)
    }

    log.Println("Server exited")
}
```

---

## 后端技术选型对比

| 特性 | Node.js | Python | Java | Go |
| --- | --- | --- | --- | --- |
| 运行方式 | 解释执行（V8） | 解释执行（CPython） | JVM 虚拟机 | 编译为原生二进制 |
| 并发模型 | 事件循环 | 多进程/协程 | 多线程 | 协程（Goroutine） |
| 启动速度 | 快 | 快 | 较慢 | 最快 |
| 内存占用 | 中 | 中 | 高 | 低 |
| 部署复杂度 | 低 | 低 | 中 | 最低 |
| 生态丰富度 | 极高 | 极高 | 极高 | 高 |
| 学习曲线 | 低 | 低 | 中高 | 中 |
| 适用规模 | 中小型 | 中小型 | 大型企业 | 中大型/微服务 |
| 进程管理 | PM2 | Systemd + Gunicorn | Systemd | Systemd |

> 💡 **小贴士：** 选择后端技术时，不要只看性能指标，更要考虑团队技术栈和项目需求。一个团队熟悉的技术，往往比"更先进"但不熟悉的技术更高效。对于个人项目，Node.js 和 Python 上手最快；对于追求性能和部署简洁的项目，Go 是最佳选择；对于大型企业应用，Java 生态最为成熟。

---

## 通用运维命令

无论使用哪种后端技术，以下命令在日常运维中都会频繁使用：

```bash
# 查看服务状态
sudo systemctl status myapp

# 启动/停止/重启服务
sudo systemctl start myapp
sudo systemctl stop myapp
sudo systemctl restart myapp

# 重新加载配置（修改 service 文件后必须执行）
sudo systemctl daemon-reload

# 查看服务日志
sudo journalctl -u myapp -f
sudo journalctl -u myapp --since "1 hour ago"
sudo journalctl -u myapp -n 100 --no-pager

# 检查端口监听
sudo ss -tlnp | grep :8080

# 检查 Nginx 配置
sudo nginx -t
sudo systemctl reload nginx
```
