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
| `Rule/Reject.lsr` | `AdGuard` | PCDN / 追踪 / 运营商劫持与假软件域名拦截（已剔除过时公有云 IP-CIDR 及与可莉去广告插件重复项，补充 HTTPDNS 规则与异常 IP 拦截） |
| `Rule/Google.lsr` | `Google` | Google 非 AI 服务补充（`amp.akamaized.net` 及 `8.8.8.8`/`8.8.4.4` DNS，不含广域 GCP IP；Google AI 已归入 `AI`） |
| `Rule/AI.lsr` | `AI` | AI 补充代理规则（Google AI 子域补集 / Cursor / Windsurf / Codeium / JetBrains AI / Copilot 补集 / Dify / Cloudflare AI Gateway / 创作工具等，已剔除可莉 `AI.lsr` 已收录项；需置于 `Google.lsr` / `Microsoft.lsr` 之前） |
| `Rule/Dev.lsr` | `GitHub` | 开发平台补集（GitLab Pages / Docker R2 & S3 / Homebrew / Rust，配合可莉 `GitHub.lsr`、`GitLab.lsr`、`Docker.lsr` 使用） |
| `Rule/Proxy.lsr` | `Proxy` | 自定义代理、Apple 海外受限服务与全量 iCloud Private Relay、Tailscale 控制面/登录域名、网盘补集（需置于 `Apple.lsr` 之前，已与可莉 `Proxy.lsr` 去重） |
| `Rule/Direct.lsr` | `DIRECT` | 高优防误代理直连、自定义直连、AWS 中国区 DNS 通配符、BT/PT 站点、UDP 直连端口与 FakeIP 防回环（需置于 `Proxy.lsr` 之前，已与可莉直连集安全去重；不含 `ts.net` 以兼容 Loon 原生 Tailscale 节点） |
| `Rule/GeoIP_CN.lsr` | `DIRECT` | 中国大陆 GeoIP 兜底规则（`GEOIP,CN`，挂载于 `[Remote Rule]` 末尾） |

## 推荐搭配的可莉 ShuntRules

- **专项代理**：`TikTok.lsr`、`AI.lsr`、`TestFlight.lsr`、`OneDrive.lsr`、`Dropbox.lsr`、`MEGA.lsr`、`GitHub.lsr`、`GitLab.lsr`、`Docker.lsr`、`YouTube.lsr`、`GlobalMedia.lsr`、`Telegram.lsr`、`GoogleFCM.lsr`、`Google.lsr`、`Proxy.lsr`
- **国内与基础服务直连**：`DouYin.lsr`、`Apple.lsr`、`SteamCN.lsr`、`GlobalSign.lsr`、`NTPService.lsr`、`Microsoft.lsr`、`ChinaMaxNoIP.lsr`、`Direct.lsr`、`Lan.lsr`

> 本地主配置 `*.lcf`（含订阅链接、私有节点/DDNS、Tailnet 域名与 MITM 证书）已由 `.gitignore` 与本地 `pre-commit` 钩子双重隔离，**不会提交或上传至本仓库**。
