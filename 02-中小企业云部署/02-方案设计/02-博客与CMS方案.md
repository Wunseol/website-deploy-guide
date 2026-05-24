> 📍 [云部署科技树](../../README.md) › [中小企业云部署](../00-中小企业云部署知识体系.md) › [方案设计](../00-中小企业云部署知识体系.md) › 博客与CMS方案
> ⬆️ [上一篇](01-企业官网方案.md) | 📋 [目录](../00-中小企业云部署知识体系.md) | ⬇️ [下一篇](03-API服务方案.md)

# 📝 博客与CMS方案

博客和内容管理系统（CMS）是最常见的上云项目类型。无论你是个人博主、自由职业者还是小型工作室，都需要选择合适的博客/CMS 平台来发布和管理内容。本章覆盖 4 个主流方案：WordPress、Halo、Hexo/Hugo 和 Typecho，从传统动态博客到现代静态站点生成器，满足不同场景需求。

> ℹ️ **提示：关于操作系统**
>
> 本教程以 **Ubuntu 22.04/24.04 LTS** 为例进行讲解。如果你使用的是 CentOS 或其他发行版，请将 `apt` 替换为 `yum` 或 `dnf`，部分配置文件路径也会有所不同。

---

## 四款博客/CMS 对比

| 特性 | WordPress | Halo | Hexo/Hugo | Typecho |
|------|-----------|------|-----------|---------|
| 类型 | 动态 CMS | 动态博客 | 静态站点生成器 | 动态博客 |
| 语言 | PHP | Java | Node.js/Go | PHP |
| 数据库 | MySQL/MariaDB | MySQL/H2 | 无（纯静态） | MySQL/SQLite |
| 资源占用 | 中 | 中高 | 极低 | 低 |
| 主题生态 | 极丰富 | 丰富 | 丰富 | 中等 |
| 插件生态 | 极丰富 | 丰富 | 有限 | 有限 |
| 适合人群 | 内容创作者 | Java 开发者 | 技术博主 | 极简主义者 |
| 部署复杂度 | 中 | 中 | 低 | 低 |

> 💡 **小贴士：如何选择？**
>
> - **内容为主、插件需求多**：WordPress 生态最成熟，插件和主题数量碾压其他方案
> - **Java 技术栈、追求现代体验**：Halo 界面美观，API 友好，适合开发者
> - **技术博客、追求速度**：Hexo/Hugo 生成纯静态页面，加载极快，适合程序员
> - **轻量极简、资源有限**：Typecho 资源占用极低，适合低配服务器

---

## WordPress

### 简介

WordPress 是全球使用最广泛的内容管理系统，驱动着互联网上超过 40% 的网站。它拥有庞大的主题和插件生态，从个人博客到企业官网、电商网站都能胜任。WordPress 基于 PHP + MySQL 构建，部署方式灵活，既可以使用传统 LNMP 方式，也可以使用 Docker 容器化部署。

### 适用场景

| 场景 | 说明 |
|------|------|
| 个人博客 | 丰富的主题和插件，开箱即用 |
| 企业官网 | 专业主题 + 页面构建器，无需编码 |
| 电商网站 | WooCommerce 插件提供完整电商功能 |
| 内容门户 | 多用户、多角色、自定义文章类型 |

### 部署方式一：LNMP 手动部署

#### 步骤 1：安装 Nginx、MySQL 和 PHP

```bash
sudo apt update
sudo apt install nginx mysql-server php8.1-fpm php8.1-mysql php8.1-xml php8.1-mbstring php8.1-curl php8.1-zip php8.1-gd php8.1-imagick -y
```

#### 步骤 2：启动服务并设置开机自启

```bash
sudo systemctl enable nginx mysql php8.1-fpm
sudo systemctl start nginx mysql php8.1-fpm
```

#### 步骤 3：创建 WordPress 数据库和用户

```bash
sudo mysql -u root -p <<EOF
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY '你的强密码';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
EOF
```

#### 步骤 4：下载并配置 WordPress

```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
sudo mv wordpress /var/www/wordpress
sudo chown -R www-data:www-data /var/www/wordpress
sudo chmod -R 755 /var/www/wordpress
```

#### 步骤 5：配置 Nginx 虚拟主机

**📄 /etc/nginx/sites-available/wordpress**

```nginx
server {
    listen 80;
    server_name blog.example.com;
    root /var/www/wordpress;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

启用站点配置：

```bash
sudo ln -s /etc/nginx/sites-available/wordpress /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

#### 步骤 6：完成安装向导

在浏览器中访问 `http://blog.example.com`，按照安装向导填写数据库信息：

| 字段 | 值 |
|------|-----|
| 数据库名 | wordpress |
| 用户名 | wp_user |
| 密码 | 步骤 3 中设置的密码 |
| 数据库主机 | localhost |
| 表前缀 | wp_ |

### 部署方式二：Docker Compose 部署

**📄 docker-compose.yml**

```yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    container_name: wp-db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root强密码
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wp_user
      MYSQL_PASSWORD: wp强密码
    volumes:
      - wp_db_data:/var/lib/mysql
    networks:
      - wp-network

  wordpress:
    image: wordpress:latest
    container_name: wp-app
    restart: always
    depends_on:
      - db
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wp_user
      WORDPRESS_DB_PASSWORD: wp强密码
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp_data:/var/www/html
    ports:
      - "8080:80"
    networks:
      - wp-network

volumes:
  wp_db_data:
  wp_data:

networks:
  wp-network:
    driver: bridge
```

启动服务：

```bash
docker compose up -d
```

> 💡 **小贴士：** Docker 方式默认映射到 8080 端口，建议在宿主机 Nginx 上配置反向代理到 8080，并启用 HTTPS。

### 常用配置

#### 固定链接（伪静态）

在 WordPress 后台 **设置 → 固定链接** 中选择"文章名"格式，对应 Nginx 配置中的 `try_files $uri $uri/ /index.php?$args;` 已自动支持。

#### 上传文件大小限制

**📄 /etc/php/8.1/fpm/php.ini**

```ini
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 300
memory_limit = 256M
```

修改后重启 PHP-FPM：

```bash
sudo systemctl restart php8.1-fpm
```

#### 自动更新配置

在 `wp-config.php` 中添加以下配置：

**📄 /var/www/wordpress/wp-config.php**

```php
define('FS_METHOD', 'direct');
define('WP_AUTO_UPDATE_CORE', true);
define('WP_AUTO_UPDATE_PLUGINS', true);
define('WP_AUTO_UPDATE_THEMES', true);
```

#### 常用插件推荐

| 插件 | 用途 |
|------|------|
| WP Super Cache | 页面缓存，提升访问速度 |
| Yoast SEO | SEO 优化 |
| Wordfence Security | 安全防护 |
| UpdraftPlus | 自动备份 |
| WP Mail SMTP | 邮件发送 |

### 常见问题

| 问题 | 原因 | 解决方法 |
|------|------|----------|
| 后台样式错乱 | 静态资源加载失败 | 检查 `siteurl` 和 `home` 选项是否正确 |
| 无法上传文件 | PHP 上传限制 | 修改 `php.ini` 中的 `upload_max_filesize` |
| 固定链接 404 | Nginx 未配置伪静态 | 确认 `try_files $uri $uri/ /index.php?$args;` |
| 内存不足 | PHP 内存限制 | 修改 `wp-config.php` 中 `WP_MEMORY_LIMIT` |
| 白屏死机 | 插件冲突 | 通过 FTP 禁用插件目录排查 |
| Docker 容器重启 | MySQL 未就绪 | 添加 `depends_on` 并增加健康检查 |

---

## Halo

### 简介

Halo 是一款现代化的开源博客/CMS 系统，使用 Java（Spring Boot）开发，拥有简洁美观的管理界面和强大的主题系统。Halo 2.x 版本采用插件化架构，支持通过 API 进行内容管理，非常适合 Java 开发者和技术博主使用。

### 适用场景

| 场景 | 说明 |
|------|------|
| 技术博客 | Markdown 编辑友好，代码高亮支持好 |
| 个人站点 | 主题精美，管理界面现代 |
| Java 开发者 | 基于 Spring Boot，可二次开发 |
| API 驱动内容 | 完善的 RESTful API，支持 Headless CMS |

### 部署方式一：Docker 部署（推荐）

#### 步骤 1：创建工作目录

```bash
sudo mkdir -p /opt/halo
cd /opt/halo
```

#### 步骤 2：创建 Docker Compose 配置

**📄 /opt/halo/docker-compose.yml**

```yaml
version: '3.8'

services:
  halo:
    image: halohub/halo:2.20
    container_name: halo
    restart: always
    depends_on:
      halodb:
        condition: service_healthy
    networks:
      halo-network:
    volumes:
      - ./halo-data:/root/.halo2
    ports:
      - "8090:8090"
    command:
      - --spring.r2dbc.url=r2dbc:pool:mysql://halodb:3306/halo
      - --spring.r2dbc.username=halo
      - --spring.r2dbc.password=你的强密码
      - --spring.sql.init.platform=mysql

  halodb:
    image: mysql:8.1.0
    container_name: halo-db
    restart: always
    networks:
      halo-network:
    volumes:
      - ./mysql-data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: root强密码
      MYSQL_DATABASE: halo
      MYSQL_USER: halo
      MYSQL_PASSWORD: 你的强密码
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-u", "root", "-p$$MYSQL_ROOT_PASSWORD"]
      interval: 10s
      timeout: 5s
      retries: 3

networks:
  halo-network:
```

#### 步骤 3：启动服务

```bash
docker compose up -d
```

#### 步骤 4：访问并初始化

浏览器访问 `http://你的服务器IP:8090`，按照向导完成初始化设置（设置站点名称、管理员账号等）。

> ⚠️ **注意：** 首次启动可能需要 1-2 分钟等待 MySQL 初始化完成，请耐心等待。

### 部署方式二：JAR 包部署

#### 步骤 1：安装 JDK 17

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
java -version
```

#### 步骤 2：创建 Halo 运行用户

```bash
sudo useradd -m -s /bin/bash halo
```

#### 步骤 3：下载 Halo

```bash
sudo mkdir -p /opt/halo
cd /opt/halo
sudo wget https://github.com/halo-dev/halo/releases/download/v2.20.0/halo-2.20.0.jar -O halo.jar
sudo chown -R halo:halo /opt/halo
```

#### 步骤 4：创建配置文件

**📄 /opt/halo/application.yaml**

```yaml
server:
  port: 8090

spring:
  r2dbc:
    url: r2dbc:pool:mysql://localhost:3306/halo
    username: halo
    password: 你的强密码
  sql:
    init:
      platform: mysql

halo:
  external-url: https://blog.example.com
```

#### 步骤 5：创建 Systemd 服务

**📄 /etc/systemd/system/halo.service**

```ini
[Unit]
Description=Halo Service
After=network.target mysql.service

[Service]
Type=simple
User=halo
WorkingDirectory=/opt/halo
ExecStart=/usr/bin/java -jar /opt/halo/halo.jar --spring.config.additional-location=/opt/halo/application.yaml
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

启动服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable halo
sudo systemctl start halo
sudo systemctl status halo
```

### 部署方式三：1Panel 一键部署

1. 登录 1Panel 面板
2. 进入 **应用商店**
3. 找到 **Halo**，点击安装
4. 选择版本，配置数据库密码
5. 点击确认，等待安装完成
6. 在 **网站** 页面创建反向代理站点，将域名指向 Halo 服务

### Nginx 反向代理配置

**📄 /etc/nginx/sites-available/halo**

```nginx
server {
    listen 80;
    server_name blog.example.com;

    location / {
        proxy_pass http://127.0.0.1:8090;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        client_max_body_size 64m;
    }
}
```

启用并重载：

```bash
sudo ln -s /etc/nginx/sites-available/halo /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 常用配置

#### 外部访问地址

在 Halo 后台 **设置 → 通用** 中配置外部访问地址（如 `https://blog.example.com`），这会影响 RSS、Sitemap 等生成的链接。

#### 主题安装

1. 在 Halo 后台进入 **主题** 页面
2. 点击 **安装** → 选择远程下载或本地上传
3. 启用主题

常用主题市场：[https://halo.run/themes](https://halo.run/themes)

#### 插件安装

1. 在 Halo 后台进入 **插件** 页面
2. 点击 **安装** → 选择远程下载或本地上传
3. 启用插件并配置

常用插件市场：[https://halo.run/plugins](https://halo.run/plugins)

### 常见问题

| 问题 | 原因 | 解决方法 |
|------|------|----------|
| 启动失败 | JDK 版本不对 | Halo 2.x 需要 JDK 17+，检查 `java -version` |
| 数据库连接失败 | MySQL 未就绪或密码错误 | 检查 MySQL 状态和连接参数 |
| 静态资源 404 | Nginx 代理未传递 Header | 确认 `proxy_set_header` 配置正确 |
| 上传文件失败 | Nginx 限制上传大小 | 添加 `client_max_body_size 64m;` |
| 页面样式异常 | 外部访问地址未配置 | 在后台设置正确的外部 URL |
| Docker 重启循环 | MySQL 健康检查未通过 | 增加 `healthcheck` 的 `retries` 和 `interval` |

---

## Hexo / Hugo

### 简介

Hexo 和 Hugo 是两款最流行的静态站点生成器（SSG）。它们将 Markdown 文件编译为纯静态 HTML/CSS/JS 文件，无需服务器端运行时和数据库，可以直接通过 Nginx 托管或部署到 GitHub Pages、Vercel 等平台。Hexo 基于 Node.js，生态成熟；Hugo 基于 Go，构建速度极快。

### 适用场景

| 场景 | 说明 |
|------|------|
| 技术博客 | Markdown 写作，代码高亮，版本控制友好 |
| 文档站点 | 结构化内容，全文搜索 |
| 极速访问 | 纯静态页面，CDN 加速效果最佳 |
| 低成本运维 | 无需数据库和服务器端运行时 |

### Hexo 部署

#### 步骤 1：安装 Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install nodejs -y
node -v
npm -v
```

#### 步骤 2：安装 Hexo CLI 并初始化博客

```bash
sudo npm install -g hexo-cli
hexo init my-blog
cd my-blog
npm install
```

#### 步骤 3：本地预览

```bash
hexo server
# 访问 http://localhost:4000 预览
```

#### 步骤 4：生成静态文件

```bash
hexo generate
# 静态文件生成在 public/ 目录
```

#### 步骤 5：部署到服务器（Nginx 托管）

将 `public/` 目录的内容上传到服务器：

```bash
scp -r public/* user@你的服务器IP:/var/www/blog/
```

Nginx 配置：

**📄 /etc/nginx/sites-available/blog**

```nginx
server {
    listen 80;
    server_name blog.example.com;
    root /var/www/blog;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location ~* \.(css|js|jpg|png|gif|ico|svg|woff2)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

启用并重载：

```bash
sudo ln -s /etc/nginx/sites-available/blog /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Hugo 部署

#### 步骤 1：安装 Hugo

```bash
sudo apt install hugo -y
# 或安装扩展版（推荐）
wget https://github.com/gohugoio/hugo/releases/download/v0.139.0/hugo_extended_0.139.0_linux-amd64.deb
sudo dpkg -i hugo_extended_0.139.0_linux-amd64.deb
hugo version
```

#### 步骤 2：初始化博客

```bash
hugo new site my-blog
cd my-blog
git init
git submodule add https://github.com/thegeeklab/hugo-geekdoc.git themes/geekdoc
```

#### 步骤 3：配置站点

**📄 my-blog/hugo.toml**

```toml
baseURL = 'https://blog.example.com/'
languageCode = 'zh-cn'
title = '我的博客'
theme = 'geekdoc'

[params]
  geekdocMenuBundle = true
```

#### 步骤 4：创建文章并生成

```bash
hugo new posts/my-first-post.md
# 编辑 content/posts/my-first-post.md，将 draft: true 改为 draft: false
hugo
# 静态文件生成在 public/ 目录
```

#### 步骤 5：部署到服务器

与 Hexo 相同，将 `public/` 目录上传到服务器 Nginx 托管即可。

### GitHub Actions 自动部署

通过 GitHub Actions 实现推送代码后自动构建并部署到服务器，无需手动上传。

**📄 .github/workflows/deploy.yml**

```yaml
name: Deploy Blog

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          submodules: true

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Dependencies
        run: npm install

      - name: Build
        run: hexo generate

      - name: Deploy to Server
        uses: easingthemes/ssh-deploy@main
        env:
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
          REMOTE_HOST: ${{ secrets.REMOTE_HOST }}
          REMOTE_USER: ${{ secrets.REMOTE_USER }}
          SOURCE: "public/"
          TARGET: "/var/www/blog/"
```

> 💡 **小贴士：** 需要在 GitHub 仓库的 **Settings → Secrets and variables → Actions** 中添加 `SSH_PRIVATE_KEY`、`REMOTE_HOST` 和 `REMOTE_USER` 三个密钥。

Hugo 版本的 GitHub Actions 只需将 `npm install` 和 `hexo generate` 替换为：

```yaml
      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: '0.139.0'
          extended: true

      - name: Build
        run: hugo --minify
```

### 常用配置

#### Hexo 常用配置

**📄 my-blog/_config.yml**

```yaml
title: 我的博客
url: https://blog.example.com
permalink: :year/:month/:day/:title/
theme: next

deploy:
  type: git
  repo: git@github.com:username/username.github.io.git
  branch: main
```

#### Hugo 常用配置

**📄 my-blog/hugo.toml**

```toml
baseURL = 'https://blog.example.com/'
languageCode = 'zh-cn'
title = '我的博客'
theme = 'geekdoc'

[markup]
  [markup.highlight]
    style = 'dracula'
    lineNos = true

[params]
  geekdocMenuBundle = true
```

### 常见问题

| 问题 | 原因 | 解决方法 |
|------|------|----------|
| Hexo 生成空白页 | 文章头部 `draft: true` | 将 `draft` 改为 `false` 或使用 `hexo generate --draft` |
| Hugo 主题不加载 | 主题未正确安装 | 确认 `themes/` 目录下有主题文件，`hugo.toml` 中 `theme` 配置正确 |
| GitHub Actions 部署失败 | SSH 密钥未配置 | 检查 GitHub Secrets 中的密钥配置 |
| 页面样式 404 | `baseURL` 配置错误 | 确认 `baseURL` 与实际域名一致，末尾需带 `/` |
| 中文 URL 乱码 | Nginx 编码问题 | Nginx 默认支持 UTF-8，检查 HTML meta charset |
| 构建速度慢 | Hexo 文章过多 | 考虑迁移到 Hugo，构建速度可提升 10-100 倍 |

---

## Typecho

### 简介

Typecho 是一款轻量级的开源博客程序，以"轻、快、简"为设计理念。它基于 PHP 开发，默认使用 SQLite 数据库（也支持 MySQL），整个程序不到 1MB，资源占用极低。Typecho 适合追求极简体验的博主，特别适合低配服务器。

### 适用场景

| 场景 | 说明 |
|------|------|
| 极简博客 | 专注写作，无多余功能 |
| 低配服务器 | 资源占用极低，512MB 内存即可流畅运行 |
| 技术博客 | Markdown 原生支持，代码高亮 |
| 个人日记 | 轻量部署，维护简单 |

### 部署步骤（LNMP）

#### 步骤 1：安装 Nginx、MySQL 和 PHP

```bash
sudo apt update
sudo apt install nginx mysql-server php8.1-fpm php8.1-mysql php8.1-xml php8.1-mbstring php8.1-curl php8.1-gd php8.1-json php8.1-sqlite3 -y
```

#### 步骤 2：启动服务

```bash
sudo systemctl enable nginx mysql php8.1-fpm
sudo systemctl start nginx mysql php8.1-fpm
```

#### 步骤 3：创建数据库（使用 MySQL）

```bash
sudo mysql -u root -p <<EOF
CREATE DATABASE typecho DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'typecho'@'localhost' IDENTIFIED BY '你的强密码';
GRANT ALL PRIVILEGES ON typecho.* TO 'typecho'@'localhost';
FLUSH PRIVILEGES;
EXIT;
EOF
```

> 💡 **小贴士：** Typecho 也支持 SQLite，如果使用 SQLite 可以跳过此步骤，安装时选择 SQLite 即可。

#### 步骤 4：下载 Typecho

```bash
cd /tmp
wget https://github.com/typecho/typecho/releases/download/v1.2.1/typecho.zip
sudo apt install unzip -y
unzip typecho.zip -d typecho
sudo mv typecho /var/www/typecho
sudo chown -R www-data:www-data /var/www/typecho
sudo chmod -R 755 /var/www/typecho
```

#### 步骤 5：配置 Nginx

**📄 /etc/nginx/sites-available/typecho**

```nginx
server {
    listen 80;
    server_name blog.example.com;
    root /var/www/typecho;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

启用并重载：

```bash
sudo ln -s /etc/nginx/sites-available/typecho /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

#### 步骤 6：完成安装向导

浏览器访问 `http://blog.example.com`，按照安装向导填写：

| 字段 | 值 |
|------|-----|
| 数据库适配器 | MySQL（或 SQLite） |
| 数据库地址 | localhost |
| 数据库端口 | 3306 |
| 数据库用户名 | typecho |
| 数据库密码 | 步骤 3 中设置的密码 |
| 数据库名 | typecho |
| 管理员账号 | 自定义 |
| 管理员密码 | 自定义强密码 |

### 常用配置

#### 伪静态（URL 重写）

安装完成后，在后台 **设置 → 永久链接** 中启用伪静态，选择"日期+标题"或其他格式。Nginx 配置中的 `try_files $uri $uri/ /index.php?$args;` 已支持伪静态。

#### 主题安装

1. 下载主题压缩包
2. 解压到 `/var/www/typecho/usr/themes/` 目录
3. 在后台 **控制台 → 外观** 中启用主题

常用主题推荐：

| 主题 | 特点 |
|------|------|
| Mirages | 付费主题，功能丰富，界面精美 |
| Handsome | 付费主题，多布局风格 |
| Maupassant | 免费主题，简洁优雅 |
| Pinghsu | 免费主题，清新绿色 |

#### 插件安装

1. 下载插件压缩包
2. 解压到 `/var/www/typecho/usr/plugins/` 目录
3. 在后台 **控制台 → 插件** 中启用插件

常用插件推荐：

| 插件 | 用途 |
|------|------|
| Sitemap | 生成站点地图 |
| AMP | 生成 AMP 页面 |
| CommentToMail | 评论邮件通知 |
| Stat | 访问统计 |

### 常见问题

| 问题 | 原因 | 解决方法 |
|------|------|----------|
| 安装页面空白 | PHP 扩展缺失 | 安装 `php8.1-json`、`php8.1-mbstring` 等扩展 |
| 伪静态 404 | Nginx 未配置重写 | 确认 `try_files` 规则正确 |
| 无法上传附件 | 目录权限问题 | `sudo chown -R www-data:www-data /var/www/typecho/usr/uploads` |
| 后台登录失败 | Cookie 域名问题 | 确认站点 URL 配置与访问域名一致 |
| SQLite 数据库锁定 | 并发写入冲突 | 升级到 MySQL 或减少并发写入 |
| 升级后报错 | 插件不兼容 | 禁用所有插件后逐个启用排查 |
