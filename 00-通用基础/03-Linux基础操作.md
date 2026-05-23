> 📍 [云部署科技树](../README.md) › 通用基础 › Linux基础操作
> ⬆️ [上一篇](02-域名与网络基础.md) | 📋 [目录](../README.md) | ⬇️ [下一篇](04-常用工具与软件.md)

# 🐧 Linux基础操作

Linux 是云服务器最常用的操作系统，掌握 Linux 基础操作是管理服务器和部署网站的必备技能。本章将从发行版选择、文件操作、用户权限、软件管理、服务管理等方面系统讲解 Linux 核心知识。

---

## 📦 Linux 发行版选择

Linux 发行版（Distribution）是基于 Linux 内核打包了不同软件集合的操作系统版本，不同发行版在包管理、默认配置和社区支持上各有差异。

### 主流发行版对比

| 特性 | Ubuntu | CentOS | Debian |
|------|--------|--------|--------|
| 包管理器 | apt | yum / dnf | apt |
| 发布周期 | 6个月一次 | 每3年（Stream） | 约2年一次 |
| 默认桌面 | GNOME | 无（Server） | 无（Server） |
| 社区活跃度 | 非常高 | 中等 | 高 |
| 文档丰富度 | 非常丰富 | 丰富 | 丰富 |
| 适合新手 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| 企业使用率 | 高 | 非常高 | 中等 |
| 云镜像支持 | 最广泛 | 广泛 | 广泛 |

### Ubuntu

- **推荐版本**：Ubuntu 22.04 LTS（长期支持版）
- **LTS 周期**：5年安全更新支持
- **优势**：文档最多、社区最活跃、软件包最新
- **适合**：个人建站、开发环境、新手入门

### CentOS

- **版本说明**：CentOS 7 已于 2024 年 6 月 EOL；CentOS 8 已停止维护
- **替代方案**：Rocky Linux、AlmaLinux（完全兼容 RHEL）
- **优势**：稳定性极强、企业级支持
- **适合**：企业生产环境、对稳定性要求极高的场景

### Debian

- **推荐版本**：Debian 12 (Bookworm)
- **优势**：极其稳定、资源占用少、纯自由软件
- **适合**：追求稳定和轻量的服务器场景

### 选择建议

```
你的需求是什么？
│
├─ 新手入门 / 个人建站 → Ubuntu 22.04 LTS
├─ 企业生产环境 → Rocky Linux 9 / AlmaLinux 9
├─ 追求极致稳定 → Debian 12
└─ 国内云服务器默认 → 通常提供 Ubuntu / CentOS 镜像
```

> 💡 **新手推荐**：选择 Ubuntu 22.04 LTS，遇到问题最容易找到解决方案。

---

## 📁 文件系统结构

Linux 采用单一目录树结构，所有文件和设备都从根目录 `/` 开始。

### 目录结构总览

```
/                    ← 根目录，所有文件的起点
├── bin/             ← 基本命令（ls, cp, mv 等）
├── sbin/            ← 系统管理命令（需 root 权限）
├── boot/            ← 启动文件和内核
├── dev/             ← 设备文件
├── etc/             ← 系统配置文件
│   ├── nginx/       ← Nginx 配置
│   ├── ssh/         ← SSH 配置
│   └── mysql/       ← MySQL 配置
├── home/            ← 普通用户主目录
│   ├── user1/       ← 用户 user1 的家目录
│   └── deploy/      ← 用户 deploy 的家目录
├── root/            ← root 用户的家目录
├── lib/             ← 系统库文件
├── opt/             ← 第三方软件安装目录
├── proc/            ← 进程和内核信息（虚拟文件系统）
├── tmp/             ← 临时文件（重启后可能清空）
├── usr/             ← 用户程序和数据
│   ├── bin/         ← 用户命令
│   ├── lib/         ← 用户库
│   └── local/       ← 本地编译安装的软件
├── var/             ← 可变数据文件
│   ├── log/         ← 日志文件
│   ├── www/         ← 网站文件（部分发行版）
│   └── lib/         ← 应用数据（如 MySQL 数据库）
└── srv/             ← 服务数据
```

### 重要目录详解

| 目录 | 用途 | 注意事项 |
|------|------|----------|
| `/etc` | 所有配置文件 | 修改前务必备份 |
| `/var/log` | 系统和应用日志 | 定期清理，防止磁盘满 |
| `/home` | 用户数据 | 网站文件常放在此 |
| `/tmp` | 临时文件 | 不要存放重要数据 |
| `/usr/local` | 手动安装的软件 | 编译安装的默认位置 |
| `/opt` | 第三方软件 | 如 1Panel 等 |

### 路径概念

```bash
# 绝对路径：从根目录开始的完整路径
/etc/nginx/nginx.conf
/home/deploy/website/index.html

# 相对路径：相对于当前目录的路径
./index.html
../config/settings.py
~/documents/report.txt
```

---

## 📝 常用命令

### 目录与文件操作

#### ls — 列出目录内容

```bash
ls                    # 列出当前目录文件
ls -l                 # 详细信息（权限、大小、时间）
ls -la                # 包含隐藏文件
ls -lh                # 人类可读的文件大小
ls -l /etc/nginx/     # 列出指定目录
```

输出解读：

```
-rw-r--r-- 1 root root 1.2K Jan 10 09:00 nginx.conf
│││││││││  │  │    │    │     │           │
│││││││││  │  │    │    │     │           文件名
│││││││││  │  │    │    │     修改时间
│││││││││  │  │    │    文件大小
│││││││││  │  │    所属组
│││││││││  │  所有者
│││││││││  硬链接数
│││││││││
│└┤└┤└┤└┤
│ │ │ │ └── 其他用户权限（r--）
│ │ │ └──── 组用户权限（r--）
│ │ └────── 所有者权限（rw-）
│ └──────── 文件类型（- 普通文件，d 目录，l 链接）
```

#### cd — 切换目录

```bash
cd /etc/nginx         # 切换到绝对路径
cd ..                 # 返回上一级目录
cd ~                  # 返回家目录
cd -                  # 返回上次所在目录
cd ../..              # 返回上两级目录
```

#### cp — 复制文件

```bash
cp file.txt backup.txt           # 复制文件
cp -r dir1/ dir2/                # 递归复制目录
cp -a source/ dest/              # 保留属性复制
cp file.txt /etc/nginx/conf.d/   # 复制到指定目录
```

#### mv — 移动/重命名

```bash
mv old.txt new.txt               # 重命名
mv file.txt /tmp/                # 移动文件
mv dir1/ /home/deploy/           # 移动目录
mv *.log /var/log/archive/       # 批量移动
```

#### rm — 删除文件

```bash
rm file.txt                      # 删除文件
rm -r directory/                 # 递归删除目录
rm -rf directory/                # 强制递归删除（危险！）
rm -i file.txt                   # 交互式删除（需确认）
```

> ⚠️ **警告**：`rm -rf /` 会删除整个系统！删除操作不可恢复，请务必确认路径后再执行。

#### cat — 查看文件内容

```bash
cat /etc/os-release              # 查看系统信息
cat -n file.txt                  # 显示行号
cat file1.txt file2.txt          # 连接多个文件
```

#### vim — 文本编辑器

```bash
vim file.txt                     # 打开文件
```

**Vim 基本操作**：

| 模式 | 操作 | 说明 |
|------|------|------|
| 普通模式 | `i` | 进入插入模式 |
| 普通模式 | `:w` | 保存 |
| 普通模式 | `:q` | 退出 |
| 普通模式 | `:wq` | 保存并退出 |
| 普通模式 | `:q!` | 强制退出不保存 |
| 普通模式 | `dd` | 删除当前行 |
| 普通模式 | `yy` | 复制当前行 |
| 普通模式 | `p` | 粘贴 |
| 普通模式 | `/keyword` | 搜索关键词 |
| 普通模式 | `n` | 跳到下一个搜索结果 |
| 普通模式 | `G` | 跳到文件末尾 |
| 普通模式 | `gg` | 跳到文件开头 |
| 插入模式 | `Esc` | 回到普通模式 |

### 其他常用命令

```bash
# 查找文件
find /etc -name "nginx.conf"     # 在 /etc 下查找 nginx.conf
find /var/log -name "*.log"      # 查找所有 .log 文件
find / -size +100M               # 查找大于 100MB 的文件

# 查看磁盘使用
df -h                            # 查看磁盘空间
du -sh /var/log                  # 查看目录大小
du -sh *                         # 查看当前目录各文件大小

# 查看文件内容（部分）
head -n 20 file.txt              # 查看前 20 行
tail -n 20 file.txt              # 查看后 20 行
tail -f /var/log/syslog          # 实时查看日志

# 文本搜索
grep "error" /var/log/syslog     # 在文件中搜索关键词
grep -r "80" /etc/nginx/         # 递归搜索目录
grep -i "error" file.txt         # 忽略大小写搜索
```

---

## 👤 用户与权限管理

### 用户管理

Linux 是多用户操作系统，每个用户有唯一的 UID（User ID）。

#### 用户相关命令

```bash
# 创建用户
useradd -m -s /bin/bash deploy   # 创建用户并建立家目录
passwd deploy                     # 设置用户密码

# 切换用户
su - deploy                       # 切换到 deploy 用户
sudo command                      # 以 root 权限执行命令

# 删除用户
userdel deploy                    # 删除用户（保留家目录）
userdel -r deploy                 # 删除用户及家目录

# 查看用户信息
id deploy                         # 查看 UID、GID 和所属组
whoami                            # 查看当前用户名
w                                 # 查看当前登录用户
```

#### 用户配置文件

```
/etc/passwd    ← 用户信息（用户名:密码占位:UID:GID:描述:家目录:Shell）
/etc/shadow    ← 用户密码（加密存储）
/etc/group     ← 组信息
```

```
# /etc/passwd 示例
root:x:0:0:root:/root:/bin/bash
deploy:x:1000:1000::/home/deploy:/bin/bash
```

### sudo 权限配置

允许普通用户执行管理员命令，无需知道 root 密码。

```bash
# 将用户加入 sudo 组（Ubuntu）
usermod -aG sudo deploy

# 将用户加入 wheel 组（CentOS）
usermod -aG wheel deploy

# 编辑 sudoers 文件
visudo
```

```
# /etc/sudoers 常用配置
deploy ALL=(ALL:ALL) ALL           # deploy 可执行所有命令
deploy ALL=(ALL) NOPASSWD:ALL      # deploy 免密码执行所有命令
deploy ALL=(ALL) /usr/bin/systemctl # deploy 仅可执行 systemctl
```

### 文件权限

#### 权限表示法

```
-rwxr-xr--
│├──┤├──┤├──┤
│ │  │  │  └── 其他用户（r-- = 4）
│ │  │  └────── 组用户（r-x = 5）
│ │  └───────── 所有者（rwx = 7）
│ └──────────── 文件类型
└────────────── 权限位
```

**数字表示法**：

| 权限 | 数字 | 二进制 |
|------|------|--------|
| --- | 0 | 000 |
| --x | 1 | 001 |
| -w- | 2 | 010 |
| -wx | 3 | 011 |
| r-- | 4 | 100 |
| r-x | 5 | 101 |
| rw- | 6 | 110 |
| rwx | 7 | 111 |

#### chmod — 修改权限

```bash
# 数字方式
chmod 755 script.sh              # rwxr-xr-x
chmod 644 file.txt               # rw-r--r--
chmod 600 ~/.ssh/id_rsa          # rw-------

# 符号方式
chmod u+x script.sh              # 给所有者添加执行权限
chmod g-w file.txt               # 移除组的写权限
chmod o= file.txt                # 移除其他用户所有权限
chmod -R 755 /var/www/           # 递归修改目录权限
```

**常用权限组合**：

| 场景 | 权限 | 数字 |
|------|------|------|
| 可执行脚本 | rwxr-xr-x | 755 |
| 普通文件 | rw-r--r-- | 644 |
| 私密文件 | rw------- | 600 |
| SSH 密钥 | rw------- | 600 |
| SSH 目录 | rwx------ | 700 |
| 网站目录 | rwxr-xr-x | 755 |

#### chown — 修改所有者

```bash
chown deploy:deploy file.txt     # 修改所有者和组
chown -R deploy:deploy /var/www/ # 递归修改目录所有者
chown :www-data file.txt         # 仅修改组
```

---

## 📚 软件包管理

### apt（Ubuntu / Debian）

```bash
# 更新软件源索引
sudo apt update

# 升级所有已安装的包
sudo apt upgrade -y

# 安装软件
sudo apt install nginx -y

# 卸载软件
sudo apt remove nginx            # 卸载但保留配置
sudo apt purge nginx             # 卸载并删除配置

# 搜索软件
apt search nginx

# 查看已安装的包
apt list --installed

# 清理缓存
sudo apt autoremove -y           # 移除不再需要的依赖
sudo apt clean                   # 清理下载缓存
```

### yum / dnf（CentOS / Rocky Linux）

```bash
# 更新软件源索引
sudo yum check-update

# 升级所有已安装的包
sudo yum update -y

# 安装软件
sudo yum install nginx -y

# 卸载软件
sudo yum remove nginx -y

# 搜索软件
yum search nginx

# 查看已安装的包
yum list installed

# 清理缓存
sudo yum clean all
```

### 常用软件安装示例

```bash
# Ubuntu 安装 Nginx
sudo apt update
sudo apt install nginx -y
nginx -v

# Ubuntu 安装 Node.js（通过 NodeSource）
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install nodejs -y
node -v

# Ubuntu 安装 Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
docker --version
```

---

## ⚙️ 服务管理（systemctl）

systemd 是现代 Linux 的初始化系统，通过 systemctl 命令管理服务。

### 基本操作

```bash
# 启动服务
sudo systemctl start nginx

# 停止服务
sudo systemctl stop nginx

# 重启服务
sudo systemctl restart nginx

# 重新加载配置（不中断服务）
sudo systemctl reload nginx

# 查看服务状态
sudo systemctl status nginx

# 设置开机自启
sudo systemctl enable nginx

# 取消开机自启
sudo systemctl disable nginx

# 查看服务是否自启
sudo systemctl is-enabled nginx
```

### 常用服务管理

```bash
# Nginx
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx

# MySQL
sudo systemctl start mysql
sudo systemctl enable mysql

# SSH
sudo systemctl restart sshd
sudo systemctl status sshd

# 防火墙
sudo systemctl start ufw
sudo systemctl enable ufw
```

### 查看系统服务

```bash
# 列出所有正在运行的服务
systemctl list-units --type=service --state=running

# 列出所有服务（含未运行）
systemctl list-units --type=service --all

# 查看服务日志
journalctl -u nginx              # 查看 nginx 服务日志
journalctl -u nginx --since today # 今天的日志
journalctl -u nginx -n 50        # 最近 50 条日志
```

---

## 🔄 进程管理

### ps — 查看进程

```bash
# 查看所有进程
ps aux

# 查看指定进程
ps aux | grep nginx

# 以树形结构显示
ps auxf

# 常用组合
ps -ef | grep mysql
```

**输出字段说明**：

```
USER  PID  %CPU  %MEM  VSZ   RSS   TTY  STAT  START  TIME  COMMAND
root  1234  0.1   2.3  12344  5678  ?    Ss   09:00  0:05  nginx: master
www   1235  0.0   1.1  12344  3456  ?    S    09:00  0:02  nginx: worker
```

| 字段 | 含义 |
|------|------|
| PID | 进程 ID |
| %CPU | CPU 使用率 |
| %MEM | 内存使用率 |
| STAT | 进程状态（S 睡眠、R 运行、Z 僵尸） |

### top / htop — 实时监控

```bash
# top 命令（系统自带）
top

# htop 命令（需安装，更友好）
sudo apt install htop -y
htop
```

**top 常用快捷键**：

| 快捷键 | 功能 |
|--------|------|
| `q` | 退出 |
| `M` | 按内存排序 |
| `P` | 按 CPU 排序 |
| `k` | 杀死进程 |
| `1` | 显示每个 CPU 核心 |

### kill — 终止进程

```bash
# 按PID终止
kill 1234                       # 发送 SIGTERM（优雅终止）
kill -9 1234                    # 发送 SIGKILL（强制终止）

# 按名称终止
killall nginx                   # 终止所有 nginx 进程
pkill -f "python app.py"       # 按命令行匹配终止

# 常用信号
kill -l                         # 列出所有信号
kill -HUP 1234                  # SIGHUP（重新加载配置）
kill -TERM 1234                 # SIGTERM（优雅终止）
kill -9 1234                    # SIGKILL（强制终止）
```

> ⚠️ **注意**：优先使用 `kill`（SIGTERM），让进程有机会清理资源；`kill -9`（SIGKILL）是最后手段，可能导致数据丢失。

---

## 🔥 防火墙配置

### UFW（Ubuntu 默认）

UFW（Uncomplicated Firewall）是 Ubuntu 下的简化防火墙工具。

```bash
# 安装
sudo apt install ufw -y

# 基本策略
sudo ufw default deny incoming      # 默认拒绝入站
sudo ufw default allow outgoing     # 默认允许出站

# 放行常用端口
sudo ufw allow 22/tcp               # SSH
sudo ufw allow 80/tcp               # HTTP
sudo ufw allow 443/tcp              # HTTPS

# 放行指定 IP 访问
sudo ufw allow from 1.2.3.4         # 允许指定 IP 访问所有端口
sudo ufw allow from 1.2.3.4 to any port 22  # 允许指定 IP 访问 SSH

# 放行端口范围
sudo ufw allow 6000:6007/tcp        # 端口范围

# 启用防火墙
sudo ufw enable

# 查看状态和规则
sudo ufw status
sudo ufw status verbose
sudo ufw status numbered            # 带编号的规则列表

# 删除规则
sudo ufw delete allow 8080/tcp      # 按规则内容删除
sudo ufw delete 3                   # 按编号删除

# 重置所有规则
sudo ufw reset
```

### firewalld（CentOS / Rocky Linux 默认）

```bash
# 启动并设置自启
sudo systemctl start firewalld
sudo systemctl enable firewalld

# 查看状态
sudo firewall-cmd --state

# 放行服务
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-service=ssh

# 放行端口
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --permanent --add-port=6000-6007/tcp

# 重新加载配置
sudo firewall-cmd --reload

# 查看已放行的服务/端口
sudo firewall-cmd --list-all
sudo firewall-cmd --list-services
sudo firewall-cmd --list-ports

# 移除规则
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --permanent --remove-port=8080/tcp
sudo firewall-cmd --reload
```

### 防火墙配置建议

```
必须放行：
  22   (SSH)    — 远程管理
  80   (HTTP)   — 网站访问
  443  (HTTPS)  — 安全网站访问

按需放行：
  3306 (MySQL)  — 仅限本机或内网访问
  8080 (备用)   — 开发测试用，限制 IP
  6379 (Redis)  — 仅限内网访问

禁止放行：
  数据库端口不要对公网开放
  管理后台端口限制 IP 访问
```

---

## ⏰ 定时任务（crontab）

crontab 用于设置周期性执行的任务，是 Linux 自动化的基础工具。

### cron 表达式格式

```
┌──────── 分钟（0-59）
│ ┌────── 小时（0-23）
│ │ ┌──── 日（1-31）
│ │ │ ┌── 月（1-12）
│ │ │ │ ┌ 星期（0-7，0和7都是周日）
│ │ │ │ │
* * * * * command
```

### 特殊符号

| 符号 | 含义 | 示例 |
|------|------|------|
| `*` | 每个值 | `* * * * *` 每分钟 |
| `,` | 列举值 | `0 8,12,18 * * *` 每天8/12/18点 |
| `-` | 范围 | `0 9-17 * * 1-5` 工作日9-17点 |
| `/` | 步长 | `*/5 * * * *` 每5分钟 |

### 常用定时任务示例

```bash
# 编辑当前用户的 crontab
crontab -e

# 查看当前用户的 crontab
crontab -l

# 删除当前用户的所有定时任务
crontab -r
```

```
# 每天凌晨 2 点备份数据库
0 2 * * * mysqldump -u root -p'password' mydb > /backup/db_$(date +\%Y\%m\%d).sql

# 每 5 分钟检查 Nginx 是否运行，未运行则启动
*/5 * * * * pgrep nginx > /dev/null || systemctl start nginx

# 每周日凌晨 3 点清理日志
0 3 * * 0 find /var/log -name "*.log" -mtime +30 -delete

# 每天早上 8 点发送报告
0 8 * * * /home/deploy/scripts/daily-report.sh

# 每小时同步时间
0 * * * * ntpdate ntp.aliyun.com

# 每月1号凌晨 4 点重启服务
0 4 1 * * systemctl restart nginx
```

### crontab 注意事项

- cron 环境变量与登录 Shell 不同，PATH 较简单
- 建议在脚本中使用绝对路径
- 输出默认通过邮件发送，建议重定向：`command >> /var/log/cron.log 2>&1`
- `%` 在 crontab 中需要转义为 `\%`
- 时间使用系统时区，确保时区设置正确

---

## 📋 日志查看

### journalctl — systemd 日志

```bash
# 查看所有日志
journalctl

# 查看最近的日志
journalctl -n 100                       # 最近 100 条
journalctl -f                           # 实时跟踪日志

# 按服务过滤
journalctl -u nginx                     # Nginx 服务日志
journalctl -u ssh                       # SSH 服务日志

# 按时间过滤
journalctl --since "2024-01-01"         # 指定日期之后
journalctl --since "1 hour ago"         # 最近 1 小时
journalctl --since yesterday            # 昨天至今
journalctl --since "09:00" --until "12:00"  # 时间范围

# 按优先级过滤
journalctl -p err                       # 仅错误级别
journalctl -p warning                   # 警告及以上

# 查看内核日志
journalctl -k
```

### tail — 实时查看日志文件

```bash
# 实时跟踪日志
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log

# 同时跟踪多个日志
tail -f /var/log/nginx/access.log /var/log/nginx/error.log

# 查看最后 N 行
tail -n 100 /var/log/syslog

# 实时跟踪并高亮关键词
tail -f /var/log/nginx/error.log | grep --color "error"
```

### 常用日志文件位置

| 日志文件 | 内容 |
|----------|------|
| `/var/log/syslog` | 系统总日志（Ubuntu） |
| `/var/log/messages` | 系统总日志（CentOS） |
| `/var/log/auth.log` | 认证日志（Ubuntu） |
| `/var/log/secure` | 认证日志（CentOS） |
| `/var/log/nginx/access.log` | Nginx 访问日志 |
| `/var/log/nginx/error.log` | Nginx 错误日志 |
| `/var/log/mysql/error.log` | MySQL 错误日志 |

### 日志分析技巧

```bash
# 统计访问量前 10 的 IP
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -10

# 统计 HTTP 状态码分布
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn

# 查找 500 错误
grep " 500 " /var/log/nginx/access.log

# 统计每分钟请求数
awk '{print substr($4,14,5)}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -20

# 查看失败的 SSH 登录尝试
grep "Failed password" /var/log/auth.log
```

---

## 📝 本章小结

本章介绍了 Linux 服务器管理的核心操作：

| 知识点 | 关键内容 |
|--------|----------|
| 发行版选择 | Ubuntu/CentOS/Debian 的特点与选择 |
| 文件系统 | 目录结构、路径概念 |
| 常用命令 | ls/cd/cp/mv/rm/cat/vim/find/grep |
| 用户权限 | useradd/chmod/chown/sudo 配置 |
| 软件包管理 | apt/yum 安装、卸载、搜索 |
| 服务管理 | systemctl 启停、自启、状态查看 |
| 进程管理 | ps/top/kill 进程查看与终止 |
| 防火墙 | ufw/firewalld 规则配置 |
| 定时任务 | crontab 表达式与任务配置 |
| 日志查看 | journalctl/tail 日志分析 |

> 🎯 **下一步**：掌握 Linux 基础后，继续学习 [常用工具与软件](04-常用工具与软件.md)，了解 SSH 客户端、文件传输、Git 等实用工具。
