# AWS EC2 + sing-box + Hysteria2 完整部署文档

## 目录
1. [服务器环境准备](#一服务器环境准备)
2. [AWS 安全组配置](#二aws-安全组配置)
3. [SSH 连接服务器](#三ssh-连接服务器)
4. [安装 sing-box](#四安装-sing-box)
5. [生成 Hysteria2 密码和 TLS 证书](#五生成-hysteria2-密码和-tls-证书)
6. [创建 sing-box 配置文件](#六创建-sing-box-配置文件)
7. [启动并验证服务](#七启动并验证服务)
8. [网络性能优化](#八网络性能优化)
9. [Windows 客户端配置](#九windows-客户端配置)
10. [故障排查](#十故障排查)

---

## 一、服务器环境准备

### 1.1 AWS EC2 实例配置

| 项目 | 配置 |
|------|------|
| 区域 | 东京 ap-northeast-1 |
| 系统 | Amazon Linux 2023 |
| 机型 | t3.small (2 vCPU, 2GB RAM) |
| 公网 IP | 54.249.135.38 |
| 内网 IP | 172.31.17.251 |
| 主机名 | ip-172-31-17-251.ap-northeast-1.compute.internal |
| 密钥对 | SASD.pem |

### 1.2 更新系统

```bash
sudo dnf update -y --skip-broken
```

### 1.3 安装基础工具

```bash
sudo dnf install -y wget vim tar unzip socat openssl --skip-broken
```

---

## 二、AWS 安全组配置

### 2.1 添加入站规则

进入 AWS EC2 → 安全组 → 编辑入站规则，添加以下规则：

| 类型 | 协议 | 端口范围 | 源 | 说明 |
|------|------|----------|-----|------|
| SSH | TCP | 22 | 0.0.0.0/0 | 远程登录 |
| 自定义 UDP | UDP | 443 | 0.0.0.0/0 | Hysteria2 核心（必须） |
| 自定义 TCP | TCP | 443 | 0.0.0.0/0 | HTTPS 兼容 |

**重要：UDP 443 是 Hysteria2 必须的！**

---

## 三、SSH 连接服务器

### 3.1 Windows PowerShell 连接

```powershell
ssh -i "C:\Users\backh\Downloads\SASD.pem" ec2-user@54.249.135.38
```

或使用域名：
```powershell
ssh -i "C:\Users\backh\Downloads\SASD.pem" ec2-user@ec2-54-249-135-38.ap-northeast-1.compute.amazonaws.com
```

### 3.2 验证连接

```bash
hostname
whoami
uptime
```

---

## 四、安装 sing-box

### 4.1 官方脚本安装

```bash
bash <(curl -fsSL https://sing-box.app/install.sh)
```

### 4.2 验证安装

```bash
sing-box version
```

**当前版本**: sing-box 1.13.12

---

## 五、生成 Hysteria2 密码和 TLS 证书

### 5.1 生成密码

```bash
openssl rand -base64 32
```

**当前密码**: `mPbiqVttbU1ECYE097t4YvFe8gzGk9ZKsWflkYMYMtw=`

### 5.2 生成 TLS 证书

```bash
# 创建证书目录
sudo mkdir -p /etc/sing-box/certs

# 生成自签名证书
sudo openssl req -x509 -nodes -newkey rsa:2048 \
  -keyout /etc/sing-box/certs/private.key \
  -out /etc/sing-box/certs/cert.crt \
  -days 3650 \
  -subj '/C=JP/ST=Tokyo/L=Tokyo/O=SingBox/CN=singbox.local'

# 设置权限
sudo chmod 644 /etc/sing-box/certs/cert.crt
sudo chmod 600 /etc/sing-box/certs/private.key
```

---

## 六、创建 sing-box 配置文件

### 6.1 配置文件路径

`/etc/sing-box/config.json`

### 6.2 完整配置

```json
{
  "log": {
    "level": "info",
    "timestamp": true
  },
  "dns": {
    "servers": [
      {
        "tag": "google",
        "type": "tls",
        "server": "8.8.8.8"
      },
      {
        "tag": "local",
        "type": "local"
      }
    ]
  },
  "inbounds": [
    {
      "type": "hysteria2",
      "tag": "hy2-in",
      "listen": "::",
      "listen_port": 443,
      "users": [
        {
          "password": "mPbiqVttbU1ECYE097t4YvFe8gzGk9ZKsWflkYMYMtw="
        }
      ],
      "tls": {
        "enabled": true,
        "certificate_path": "/etc/sing-box/certs/cert.crt",
        "key_path": "/etc/sing-box/certs/private.key",
        "alpn": ["h3"]
      },
      "ignore_client_bandwidth": false,
      "up_mbps": 100,
      "down_mbps": 100
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct",
      "domain_resolver": {
        "server": "google"
      }
    }
  ],
  "route": {
    "auto_detect_interface": true,
    "final": "direct",
    "default_domain_resolver": {
      "server": "google"
    }
  }
}
```

### 6.3 检查配置

```bash
sudo sing-box check -c /etc/sing-box/config.json
```

---

## 七、启动并验证服务

### 7.1 开机自启

```bash
sudo systemctl enable sing-box
```

### 7.2 启动服务

```bash
sudo systemctl restart sing-box
```

### 7.3 查看状态

```bash
systemctl status sing-box
```

### 7.4 验证端口

```bash
# UDP 443
sudo ss -lunp | grep 443

# 输出应包含:
# UNCONN 0 0 *:443 *:* users:(("sing-box",pid=xxx,fd=x))
```

---

## 八、网络性能优化

### 8.1 优化系统网络参数

创建 `/etc/sysctl.d/99-network-optimize.conf`:

```bash
sudo tee /etc/sysctl.d/99-network-optimize.conf > /dev/null << EOF
net.core.rmem_max = 67108864
net.core.wmem_max = 67108864
net.ipv4.tcp_rmem = 4096 87380 67108864
net.ipv4.tcp_wmem = 4096 65536 67108864
net.ipv4.tcp_congestion_control = bbr
net.core.default_qdisc = fq
net.ipv4.tcp_fastopen = 3
EOF

sudo sysctl -p /etc/sysctl.d/99-network-optimize.conf
```

### 8.2 优化说明

| 参数 | 值 | 说明 |
|------|-----|------|
| rmem_max/wmem_max | 64MB | 最大接收/发送缓冲区 |
| tcp_rmem/tcp_wmem | 4K-87K-64M | TCP 缓冲区自动调整 |
| tcp_congestion_control | bbr | Google BBR 拥塞控制 |
| default_qdisc | fq | 公平队列调度 |
| tcp_fastopen | 3 | TCP 快速打开 |

---

## 九、Windows 客户端配置

### 9.1 下载 FlClash

https://github.com/chen08209/FlClash/releases

### 9.2 创建 Clash 配置文件

创建文件 `hysteria2_aws_tokyo.yaml`:

```yaml
mixed-port: 7890
allow-lan: false
mode: global
log-level: info
external-controller: 127.0.0.1:9090

dns:
  enable: true
  listen: 0.0.0.0:1053
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  nameserver:
    - https://223.5.5.5/dns-query
    - https://119.29.29.29/dns-query
  fallback:
    - https://8.8.8.8/dns-query
    - https://1.1.1.1/dns-query
  fallback-filter:
    geoip: true
    geoip-code: CN

tun:
  enable: true
  stack: system
  auto-route: true
  auto-detect-interface: true
  dns-hijack:
    - any:53
    - tcp://any:53

proxies:
  - name: "AWS-Tokyo-HY2"
    type: hysteria2
    server: 54.249.135.38
    port: 443
    password: mPbiqVttbU1ECYE097t4YvFe8gzGk9ZKsWflkYMYMtw=
    sni: singbox.local
    skip-cert-verify: true
    alpn:
      - h3
    up: 50 Mbps
    down: 200 Mbps
    fast-open: true

proxy-groups:
  - name: PROXY
    type: select
    proxies:
      - AWS-Tokyo-HY2

rules:
  - MATCH,PROXY
```

### 9.3 导入配置

1. 打开 FlClash
2. 点击左侧 **配置文件** 图标
3. 点击 **"+"** → **文件**
4. 选择 `hysteria2_aws_tokyo.yaml`

### 9.4 启用代理

1. 选择刚导入的配置
2. 出站模式选择 **"全局"**
3. 开启 **"系统代理"**
4. 开启 **"虚拟网卡"** (TUN 模式)

### 9.5 验证连接

1. 点击 **网络检测** 刷新
2. IP 应显示为日本 IP (54.249.135.38)
3. 访问 https://www.google.com 测试

---

## 十、故障排查

### 10.1 客户端无法连接

**检查清单**:
1. AWS 安全组是否放行 UDP 443
2. sing-box 服务是否运行: `systemctl status sing-box`
3. 端口是否监听: `sudo ss -lunp | grep 443`
4. 密码是否正确
5. 客户端配置格式是否为 Clash YAML

### 10.2 连接成功但速度慢

**优化措施**:
1. 检查服务器带宽 (t3.small 默认较低)
2. 升级实例类型 (t3.medium 或更高)
3. 检查 BBR 是否启用: `sysctl net.ipv4.tcp_congestion_control`
4. 客户端配置添加带宽限制: `up: 50 Mbps`, `down: 200 Mbps`

### 10.3 查看服务器日志

```bash
# 实时日志
sudo journalctl -u sing-box -f --no-pager

# 最近 50 条
sudo journalctl -u sing-box -n 50 --no-pager
```

### 10.4 重启服务

```bash
sudo systemctl restart sing-box
```

### 10.5 测试 UDP 连通性

Windows PowerShell:
```powershell
Test-NetConnection -ComputerName 54.249.135.38 -Port 443 -Udp
```

---

## 附录：关键信息汇总

| 项目 | 值 |
|------|-----|
| 服务器 IP | 54.249.135.38 |
| Hysteria2 端口 | 443 (UDP) |
| 密码 | mPbiqVttbU1ECYE097t4YvFe8gzGk9ZKsWflkYMYMtw= |
| sing-box 版本 | 1.13.12 |
| 配置文件 | /etc/sing-box/config.json |
| 证书路径 | /etc/sing-box/certs/ |
| SSH 密钥 | SASD.pem |

---

## 部署时间线

| 时间 | 事件 |
|------|------|
| 2026-05-29 14:19 | 首次部署 sing-box |
| 2026-05-29 14:56 | 重启服务 |
| 2026-05-29 17:26 | 优化配置并启用 BBR |

---

## 常见问题

### Q1: 为什么 FlClash 不能用 JSON 配置？
A: FlClash 基于 Clash Meta (mihomo) 内核，使用 YAML 格式配置，不是 sing-box 格式。

### Q2: 为什么必须用 UDP 443？
A: Hysteria2 协议核心基于 QUIC (UDP)，TCP 443 只是兼容 HTTPS 伪装。

### Q3: 如何更换密码？
A: 重新生成密码后，同时修改服务器配置和客户端配置，然后重启服务。

### Q4: 如何备份配置？
A: 备份以下文件：
- `/etc/sing-box/config.json`
- `/etc/sing-box/certs/` 目录
- 客户端 YAML 配置文件
