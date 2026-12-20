# Shadowrocket-Modules-

个人 Shadowrocket 配置与节点订阅仓库，由 Muse 日常维护。所有链接保持不变，更新订阅/配置即可。

## 目录

| 路径 | 内容 | 维护方式 |
|---|---|---|
| `Shadowrocket_AI_Stable_3.1.conf` | 手机版配置（9 组：默认代理 UDP 优先、海外故障切换、日本/新加坡/美国自动、ChatGPT/Muse/Gemini 稳定） | 每周检查，低风险改动直接推送 |
| `Shadowrocket_Computer_WiFi.conf` | 电脑版配置（与手机版分开维护，互不同步） | 每周检查 |
| `nodes/` | SG/JP 免费节点订阅（`sub.txt` 订阅、`nodes.txt` 明文清单） | 每天自动重新筛选推送 |
| `harbor/` | 日本家宽出口服务代码（Unikraft Cloud 部署，2026-12-20 因延时过高已暂停，代码保留可重建） | 暂停中 |

## 订阅与配置链接

节点订阅（Shadowrocket 添加订阅）：

- 主：https://gh-proxy.com/https://raw.githubusercontent.com/18822369904a-coder/Shadowrocket-Modules-/main/nodes/sub.txt
- 备用：https://cdn.jsdelivr.net/gh/18822369904a-coder/Shadowrocket-Modules-@main/nodes/sub.txt

手机版配置：

- https://gh-proxy.com/https://raw.githubusercontent.com/18822369904a-coder/Shadowrocket-Modules-/main/Shadowrocket_AI_Stable_3.1.conf

电脑版配置：

- https://gh-proxy.com/https://raw.githubusercontent.com/18822369904a-coder/Shadowrocket-Modules-/main/Shadowrocket_Computer_WiFi.conf

## 安全基线

- 免费节点只要新加坡/日本，不要美国节点；美国/AI 策略组只用自有稳定节点，共享免费节点不进 AI 组。
- IPv6 保持开启且优先。
- DNS 不做打包加固，任何改动逐项实测。
- 手机版已删除 Claude（换 Muse 稳定组），不要加回；电脑版保留 Claude，两版互不同步。
- 共享免费节点只适合临时应急和日常浏览，不要登录银行、支付、主邮箱、工作或 AI 账号。
- 真实密钥、订阅 token、节点种子不入库（公开仓库）。
