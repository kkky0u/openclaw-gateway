# openclaw-gateway网络配置（WSL 自用流程）
## 环境：Windows + WSL + Docker Desktop + Clash（TUN 模式）
## 0. 前提
- Windows 开 Clash（TUN 模式）
- Docker Desktop = Running

---

## 1. 重启 WSL（出问题先做）

WSL：
```bash
exit
```

Windows：
```powershell
wsl --shutdown
wsl
```

---

## 2. 启动服务

WSL 窗口 1：
```bash
openclaw gateway
```

WSL 窗口 2：
```bash
docker start zerogravity
```

---

## 3. 网络检查（必须）

基础网络：
```bash
ping 8.8.8.8
```

DNS：
```bash
ping ipinfo.io
```

翻墙是否成功：
```bash
curl https://ipinfo.io
```

OpenAI 是否可用：
```bash
curl -I https://api.openai.com
```

必须返回：
```
HTTP/2 401
```

---

## 原则

## 常见报错速查

| 报错 | 原因 | 处理方式 |
|------|------|----------|
| LLM request timed out | 网络不通 | 3个ping检查网络 |
| API rate limit reached | 触发速率限制 / Business 账号用不了 API key | 等几分钟 / 改用 OAuth 登录|
| SSL_ERROR_SYSCALL | 没走代理 / 节点被墙 | 先看 Windows 网络能不能用 |
| Dashboard 显示 disconnect | Provider 未正确登录 | 执行 `docker start zerogravity` 并重新登录 |
