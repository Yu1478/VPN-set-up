# 自建VPN节点流程总结

## 1. 购买服务器

- 平台：Vultr
- 步骤：
  1. 登录 Vultr → Products → Deploy Instance
  2. 选择服务器类型：Shared CPU
  3. 地区：Tokyo / Singapore
  4. 系统：Ubuntu 22.04 x64
  5. 配置：$5/月（1核1GB）
  6. 给服务器起名字 → Deploy
- 注意：GPU或Dedicated CPU不适合普通自建VPN。

## 2. 安装节点面板（x-ui）

- 使用 SSH 工具连接服务器
- 安装命令：
```
bash <(curl -Ls https://raw.githubusercontent.com/vaxilu/x-ui/master/install.sh)
```
- 安装过程中设置面板用户名/密码和面板端口（如54321）
- 安装完成后访问：http://IP:面板端口
- 登录面板

## 3. 创建节点

- x-ui 面板 → 入站列表（Inbounds） → 添加入站
- 节点配置：
  - 协议：VLESS
  - 端口：10086
  - UUID：生成
  - 传输：WebSocket (ws)
  - 路径：/vpn
  - TLS：先关闭
- 保存 → 获取节点链接或二维码
- 导入客户端（Shadowrocket / Clash Verge）

## 4. 放行端口 / 防火墙配置

- 服务器端：
```
ufw allow 10086
ufw reload
```
- Vultr 云防火墙：
  - 创建 Firewall Group
  - 添加规则：TCP 10086，Source 0.0.0.0/0
  - 绑定实例（Attach Instance → 选服务器）

## 5. 客户端测试

- 手机 / iPad：扫描二维码或导入节点链接，开启系统代理 / TUN模式
- Clash Verge（电脑端）：导入 config.yaml，开启系统代理，测试延迟

## 遇到的问题与解决方法

| 问题 | 原因 | 解决方法 |
|------|------|----------|
| 面板打不开 | 防火墙端口没放行 / 面板没启动 | ufw allow 面板端口 + x-ui restart；检查 Vultr Firewall 绑定 |
| 节点导入后延迟 -1 | 客户端端口或路径不一致 / 防火墙拦住 | 确认端口一致（服务器与客户端）、路径一致（/vpn）、开放端口 |
| Clash提示 “unsupport proxy type: vless” | Clash版本不支持VLESS | 换 Clash Verge / Clash Meta 内核 |
| 端口不一致导致连接失败 | 面板端口与节点端口不同 | 保证节点端口与服务器端口一致，重新生成节点链接 |
| 手机无法直接导入 VLESS | 系统不支持 VLESS 协议 | 使用代理软件（Shadowrocket / Quantumult X / Kitsunebi） |
| 外网无法访问端口 | Vultr 云防火墙没开放 / ufw没放行 | 在 Vultr 防火墙添加端口规则 + ufw allow 并重载 |

## 小结

1. 核心流程：购买服务器 → 安装 x-ui → 创建节点 → 放行端口 → 导入客户端 → 测试
2. 关键点：
   - 云服务器防火墙必须放行端口
   - 客户端端口、路径、传输方式要和服务器一致
   - Clash Verge / Meta 内核支持 VLESS
3. 常见坑：
   - 端口不一致
   - 云防火墙忘记绑定实例
   - 客户端没开系统代理

