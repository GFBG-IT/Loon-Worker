# Loon 分流规则与 DNS/CDN 加速仓库（Loon-Worker）

本仓库提供面向 [Loon](https://nsloon.app/) 的精简分流规则集与纯 DNS/CDN 加速插件，与可莉 [ShuntRules](https://github.com/luestr/ShuntRules) 协同使用并完成去重与防误杀优化。

## 目录结构

- `Rule/`：Loon 远程分流规则集（`.lsr`，按策略组与优先级精确合并）
- `Script/`：Loon 插件（`.lpx`，含纯 DNS/CDN 加速插件与跳过代理检测插件）

## 文件清单（`GFBG-IT/Loon-Worker`）

| 路径 | 推荐策略 | 说明 |
|---|---|---|
| `Script/DNS_CDN_Acceleration.lpx` | —（纯 `[Host]` 插件） | Apple/Microsoft 国内 CDN 阿里+腾讯双上游竞速、iOS 下载加速、政务教育网及局域网/路由器域名解析优化（不含任何 `[Rule]`，无需 `pin=true`） |
| `Script/skip-proxy.lpx` | —（`[General]` + `[Rule]` + `[MitM]` 插件） | 绕过部分 iOS 应用代理/Fake-IP 检测、补充运营商一键登录真实 IP、拦截农行检测域名（`msmp.abchina.com.cn`）并排除 TestFlight MitM |
| `Rule/Reject.lsr` | `AdGuard` | PCDN / 追踪 / 手机隐私遥测 / 运营商劫持与假软件域名拦截（已剔除内部通配符覆盖项、插件精确后缀重复项与整站误杀域名 `xunlei.com`） |
| `Rule/Google.lsr` | `Google` | Google 补充规则（显式 `*.google` AI 子域、`g.ai`、`antigravity-unleash.goog`、`cloud.cupronickel.goog`、`amp.akamaized.net` 及 `8.8.8.8`/`8.8.4.4` DNS，已剔除被上游精确后缀覆盖项；需置于 `AI.lsr` 之前） |
| `Rule/AI.lsr` | `AI` | AI 补充代理规则（Cursor / Windsurf / Codeium / Copilot 补集 / Dify / Cloudflare AI Gateway / 创作工具等，零 `DOMAIN-KEYWORD`，已与可莉 `AI.lsr` 去重） |
| `Rule/Meta.lsr` | `Proxy` | Meta 全业务补充代理规则（Meta Muse & AI 优先于 AI 规则集，含 Threads 新主域 / 短链 / 支付与业务补集，配合可莉 `Facebook.lsr` / `Threads.lsr` 使用，零 `DOMAIN-KEYWORD`） |
| `Rule/Dev.lsr` | `GitHub` | 开发平台补集（GitLab Pages / Docker R2 & S3 / Homebrew / Rust，零 `DOMAIN-KEYWORD`，已移除退役域名 `homebrew.bintray.com`） |
| `Rule/TikTok.lsr` | `TikTok` | TikTok 补充规则（海外特效 CDN 补集，零 `DOMAIN-KEYWORD`，配合可莉 `TikTok.lsr` 使用并置于其后） |
| `Rule/Proxy.lsr` | `Proxy` | 自定义代理、Stripe 支付、OneDrive 个人版全量精确域名（替代含 `DOMAIN-KEYWORD` 的上游 `OneDrive.lsr`/`Stripe.lsr`）、Apple 海外受限服务与全量 iCloud Private Relay（6 条）、Tailscale 控制面/登录域名、网盘补集（零 `DOMAIN-KEYWORD`） |
| `Rule/Apple.lsr` | `Apple` | Apple 补充规则（可莉 `Apple.lsr` 未收录的 Apple 服务域名补集，零 `DOMAIN-KEYWORD`，置于 `Apple.lsr` 之后） |
| `Rule/Direct.lsr` | `DIRECT` | 高优防误代理直连、自定义直连、AWS 中国区 DNS 通配符、BT/PT 站点、UDP 直连端口与 FakeIP 防回环（`28.0.0.0/8` 规范归零，已移除与可莉 `Proxy.lsr` 冲突的 `dmhy.org`） |
| `Rule/GeoIP_CN.lsr` | `DIRECT` | 中国大陆 GeoIP 兜底规则（`GEOIP,CN`，挂载于 `[Remote Rule]` 末尾） |

## 推荐搭配的可莉 ShuntRules

- **专项代理**：`TikTok.lsr`、`AI.lsr`、`TestFlight.lsr`、`OneDrive.lsr`、`Dropbox.lsr`、`MEGA.lsr`、`GitHub.lsr`、`GitLab.lsr`、`Docker.lsr`、`YouTube.lsr`、`GlobalMedia.lsr`、`Telegram.lsr`、`GoogleFCM.lsr`、`Google.lsr`、`Proxy.lsr`
- **国内与基础服务直连**：`DouYin.lsr`、`Apple.lsr`、`SteamCN.lsr`、`GlobalSign.lsr`、`NTPService.lsr`、`Microsoft.lsr`、`ChinaMaxNoIP.lsr`、`Direct.lsr`、`Lan.lsr`
