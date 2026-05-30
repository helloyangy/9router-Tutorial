9router一个免费 AI 路由器，把多个订阅、低价和免费模型统一接到一个 OpenAI 兼容入口。

![bd8ef1e4c9e95b0297ba646e1b72930e.png](../_resources/bd8ef1e4c9e95b0297ba646e1b72930e.png)

低成本路线是先用 Qoder，OpenCode Free这类免费层。

![e30bafe495a3ea5853d0e32c2460890d.png](../_resources/e30bafe495a3ea5853d0e32c2460890d.png)

项目地址：https://github.com/decolua/9router

推荐服务器部署，不要选择国内地区，选择Linux版本Docker上手快

腾讯云新加坡，硅谷，东京地区价格是199元一年，2核4G30M带宽，60GBSSD盘 1.5T月流量，推荐首尔线路↓↓↓，系统选Ubuntu24

购买地址：https://curl.qcloud.com/oyWDLkRJ

![72d493eab65af6588b3ed9cb7585b177.png](../_resources/72d493eab65af6588b3ed9cb7585b177.png)

教程

1.ubuntu24系统安装Docker

```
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

![a574344baf10d455c32ec479ede1d270.png](../_resources/a574344baf10d455c32ec479ede1d270.png)

2.docker部署项目

建议至少这样启动：设置固定密码、JWT 密钥、数据目录，并开启 API Key 强制校验

```
docker run -d \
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

示例命令

```
docker run -d \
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

![06e37bbb8c3ce09e8f33e6230a2a7f34.png](../_resources/06e37bbb8c3ce09e8f33e6230a2a7f34.png)

3.浏览器访问，防火墙放通20128 端口
  
```
http://你的服务器IP:20128
```

![319688db3326ac1e384d36372961264c.png](../_resources/319688db3326ac1e384d36372961264c.png)

4.登录之后，去反代qoder，一款阿里巴巴旗下的 AI 智能体编程平台；如果不想反代，使用OpenCode Free即可

![7326ef9aaf261686b91ebfc34805907e.png](../_resources/7326ef9aaf261686b91ebfc34805907e.png)

5.反代成功，模型有Qwen 3.6 Plus，DeepSeek V4 Pro等待，字比较小，图片可能看不清

![ba70beaec8b39755a9a038d6964ef662.png](../_resources/ba70beaec8b39755a9a038d6964ef662.png)

6.Endpoint创建密钥

![76259815a2693c5fc5cb32b768f4beff.png](../_resources/76259815a2693c5fc5cb32b768f4beff.png)

7.调用成功

接口：http://你的服务器IP:20128/v1

模型：qd/gm51model

![5d8b53049d2277bf8aa2c65c5e09d576.png](../_resources/5d8b53049d2277bf8aa2c65c5e09d576.png)