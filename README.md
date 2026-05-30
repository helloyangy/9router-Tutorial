# 9router

<p align="center">
  <strong>免费 AI 路由器 —— 统一多模型入口</strong>
</p>

<p align="center">
  <img src="./_resources/bd8ef1e4c9e95b0297ba646e1b72930e.png" alt="9router 概览" width="80%">
</p>

<p align="center">
  <a href="https://github.com/decolua/9router"><img src="https://img.shields.io/badge/GitHub-9router-blue?logo=github" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/免费-开源-green" alt="免费开源">
  <img src="https://img.shields.io/badge/OpenAI-兼容-orange" alt="OpenAI 兼容">
  <img src="https://img.shields.io/badge/Docker-部署-blue?logo=docker" alt="Docker">
</p>

---

## 简介

**9router** 是一个免费的 AI 路由器，能够将多个订阅、低价和免费模型统一接到一个 **OpenAI 兼容** 的 API 入口。

### 推荐免费模型

低成本路线可以先使用 **Qoder**、**OpenCode Free** 这类免费层：

<p align="center">
  <img src="./_resources/e30bafe495a3ea5853d0e32c2460890d.png" alt="免费模型推荐" width="70%">
</p>

> **项目地址：** [https://github.com/decolua/9router](https://github.com/decolua/9router)

---

## 服务器推荐

推荐服务器部署，**不要选择国内地区**，选择 Linux 版本 Docker 上手更快。

### 推荐配置

- **地区：** 首尔（推荐）、新加坡、硅谷、东京
- **配置：** 2核 4G 30M带宽，60GB SSD 盘，1.5T 月流量
- **系统：** Ubuntu 24
- **价格：** 199元/年（腾讯云可以同价续费）

<p align="center">
  <img src="./_resources/72d493eab65af6588b3ed9cb7585b177.png" alt="服务器推荐" width="70%">
</p>

> **购买地址：** [https://curl.qcloud.com/oyWDLkRJ](https://curl.qcloud.com/oyWDLkRJ)

---

## 快速部署教程

### 1. 安装 Docker（Ubuntu 24）

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run hello-world
```

<p align="center">
  <img src="./_resources/a574344baf10d455c32ec479ede1d270.png" alt="Docker 安装" width="70%">
</p>

---

### 2. Docker 部署项目

**建议至少这样启动：**
设置固定密码、JWT 密钥、数据目录，并开启 API Key 强制校验。

```bash
sudo docker run -d \
  --name 9router \
  --restart=unless-stopped \
  -p 20128:20128 \
  -v "$HOME/.9router:/app/data" \
  -e DATA_DIR=/app/data \
  -e JWT_SECRET='换成超长随机字符串' \
  -e INITIAL_PASSWORD='换成强密码' \
  -e HOSTNAME=0.0.0.0 \
  -e REQUIRE_API_KEY=true \
  decolua/9router:latest
```

**示例命令：**

```bash
sudo docker run -d \
  --name 9router \
  --restart=unless-stopped \
  -p 20128:20128 \
  -v "$HOME/.9router:/app/data" \
  -e DATA_DIR=/app/data \
  -e JWT_SECRET='9router-prod-jwt-2026-05-30-x8FvK2mQp7Nz4LdRc1TwUa6Hy9Sb3JeM' \
  -e INITIAL_PASSWORD='123456' \
  -e HOSTNAME=0.0.0.0 \
  -e REQUIRE_API_KEY=true \
  decolua/9router:latest
```

<p align="center">
  <img src="./_resources/06e37bbb8c3ce09e8f33e6230a2a7f34.png" alt="Docker 部署" width="70%">
</p>

---

### 3. 浏览器访问

**放通防火墙 20128 端口后，访问：**

```
http://你的服务器IP:20128
```

<p align="center">
  <img src="./_resources/319688db3326ac1e384d36372961264c.png" alt="浏览器访问" width="70%">
</p>

---

### 4. 配置反向代理

登录之后，去反代 **Qoder**（阿里巴巴旗下的 AI 智能体编程平台）；如果不想反代，使用 **OpenCode Free** 即可。

<p align="center">
  <img src="./_resources/7326ef9aaf261686b91ebfc34805907e.png" alt="配置反代" width="70%">
</p>

---

### 5. 模型列表

反代成功后，可用的模型包括：

- **Qwen 3.6 Plus**
- **DeepSeek V4 Pro**
- 更多模型等待探索

<p align="center">
  <img src="./_resources/ba70beaec8b39755a9a038d6964ef662.png" alt="模型列表" width="70%">
</p>

---

### 6. 创建 API 密钥

在 **Endpoint** 页面创建密钥：

<p align="center">
  <img src="./_resources/76259815a2693c5fc5cb32b768f4beff.png" alt="创建密钥" width="70%">
</p>

---

### 7. 调用测试

**接口地址：**
```
http://你的服务器IP:20128/v1
```

**模型名称：**
```
qd/gm51model
```

<p align="center">
  <img src="./_resources/5d8b53049d2277bf8aa2c65c5e09d576.png" alt="调用成功" width="70%">
</p>

---

## 许可证

本项目遵循开源协议，详情请查看 [GitHub 仓库](https://github.com/decolua/9router)。
