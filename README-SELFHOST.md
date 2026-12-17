# 小手机 · 单机自托管版

这个仓库是小手机的自托管分支：**不连任何云端服务，跑在自己的机器上**。形式上跟酒馆（SillyTavern）一样——一个常驻的 Node 进程，前面挂反代或隧道，没有平台额度这回事。

## 跟上游的差别

- 删除 `supabase/functions/`（推送、微信助手、屏幕速聊等 edge function 源码）
- 删除 `netlify.toml`（不再走 Netlify）
- 删除 `scripts/build-*-dist.mjs`，`npm run build` 不再依赖它们
- 固定单机模式：`NEXT_PUBLIC_SELF_HOSTED_MODE=true`，跳过账号/激活码门禁，使用本地单机账号

## 跑起来

```bash
npm ci

# 构建（变量必须在构建时注入，它会被内联进前端 bundle）
NEXT_PUBLIC_SELF_HOSTED_MODE=true npm run build

# 启动（默认 127.0.0.1:3001）
NEXT_PUBLIC_SELF_HOSTED_MODE=true PORT=3001 HOST=0.0.0.0 npm run start
```

需要在局域网/公网访问时：

- 局域网：`HOST=0.0.0.0`，用 `http://<本机IP>:3001`
- 公网：前面挂反向代理（Nginx / Caddy / Traefik），或者用 Cloudflare Tunnel / Tailscale，参考酒馆那套做法

想换端口：`PORT=8080`。

## 单机模式下哪些不可用

账号系统、应用市场云端列表、游戏大厅联机、黑市/便签墙/特调广场的云端部分、离线推送与定时消息，这些都依赖云端，单机模式下一律不可用；聊天、朋友圈、剧情、地图、主题、本地数据全部照常。

## 换 APK 壳的域名时注意

壳里的站点地址是等长替换的（`android-shell/user-shell/patch_apk.py`），新地址必须和 `ai-virtual-phone-6ip1.netlify.app` 一样是 34 个字符，否则 dex 偏移会坏。
