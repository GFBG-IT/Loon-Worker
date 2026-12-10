# Loon 分流规则与脚本/插件仓库（Loon-Worker）

本仓库文件与 OpenWrt 旁路由（PassWall2 + OxiDNS）分流及 DNS/CDN 加速逻辑对齐，遵循 [Loon 官方规范](https://nsloon.app/)。

## 目录结构

- `Rule/`：Loon 远程分流规则集（`.lsr`）
- `Script/`：Loon 插件与脚本（`.lpx` / `.js`）

## 文件清单（`GFBG-IT/Loon-Worker`）

| 路径 | 用途 | 说明 |
|---|---|---|
| `Script/DNS_CDN_Acceleration.lpx` | DNS & CDN 加速插件 | Apple/Microsoft 国内 CDN 阿里+腾讯竞速、iOS 下载加速、局域网/Tailscale MagicDNS 走系统 DNS、置顶防误杀直连放行（`pin=true`） |
| `Rule/PassWall2_Reject.lsr` | 拦截规则（策略 `AdGuard`） | PCDN / 追踪拦截，不含 geosite 广告；已剔除与 `Block_HTTPDNS` / `BlockAdvertisers` / `Remove_ads_by_keli` 及白名单冲突项，含异常测试 IP 拦截 |
| `Rule/PassWall2_Hijacking.lsr` | 劫持与假软拦截（策略 `AdGuard`） | 运营商劫持与恶意假软件域名拦截（已剔除过时公有云 IP-CIDR 防误杀） |
| `Rule/PassWall2_Google_AI.lsr` | Google AI & 服务补充（策略 `Google`） | Gemini / AI Studio / NotebookLM / Jules / Antigravity / Vertex AI + `pki.goog` / Google FCM + 仅 `8.8.8.8`/`8.8.4.4`（不含 `geoip:google` 防 GCP 误劫持） |
| `Rule/PassWall2_AI_Extra.lsr` | AI 补充代理（策略 `AI`） | Microsoft Copilot / Bing AI（优先于 Microsoft 直连）、Cursor / Windsurf / Zed / OpenCode / JetBrains AI、OpenRouter / Grok / Groq / Poe / Meta AI 等 |
| `Rule/PassWall2_GitHub_Dev.lsr` | 开发平台代理（策略 `GitHub`） | GitLab / Docker / npm / Homebrew / Rust / `ghcr.io`（Go 官方域名已归入 Google 规则） |
| `Rule/PassWall2_Proxy_Custom.lsr` | 自定义代理（策略 `Proxy`） | PassWall2 `Proxy_Custom` + 原 `Break_Proxy.list` + 网盘补充 + 本地迁入拓展规则（YouPlay / Honeygain / Amiao / RC Backup / Tailwind） |
| `Rule/PassWall2_Apple_Proxy.lsr` | Apple 海外代理（策略 `Proxy`） | Apple TV / News / Books / iCloud Private Relay 等区域受限或专用中继域名 |
| `Rule/PassWall2_Direct_Custom.lsr` | 自定义直连（策略 `DIRECT`） | PassWall2 `Direct_Custom` + 原 `Break_Direct.list`（IHG/Marriott/Mapbox 等）+ Tailscale (`ts.net`) + 全量 BT/PT 站点 + UDP 端口直连 + FakeIP 防回环 |
| `Rule/PassWall2_CN_Services.lsr` | `@cn` 服务直连（策略 `DIRECT`） | `category-dev-cn` / `amazon@cn` / `category-cas@cn`（已移除空标签 `epicgames@cn`，修复通配符语法） |
| `Rule/GeoIP_CN.lsr` | GeoIP 中国直连兜底（策略 `DIRECT`） | `GEOIP,CN`，挂载于 `[Remote Rule]` 末尾 |

> - 原 `Break_Direct.list`、`Break_Proxy.list`、`Break_Reject.list`、`GEOIP.lsr` 均已融合或替代，主配置不再单独引用。
> - 本地主配置 `*.lcf`（含订阅链接、私有机场/节点防回环、家庭 DDNS 与 MITM 证书）已由 `.gitignore` 严格隔离在本地，**不会提交或上传至本仓库**。
