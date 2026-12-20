# Harbor — 日本家宽出口服务（自维护）

状态：2026-12-20 实测延时 900 多毫秒，用户决定暂停，实例已删除省额度；代码保留，按本文可重建。

部署于 Unikraft Cloud 新加坡区（sin），512MiB 常驻实例，镜像 `alan/harbor:latest`。
架构：Caddy（edge，:8080，平台 TLS 443 转发）+ Mihomo（core，用户态 OpenVPN 出口）+ refresh（每 45 分钟拉 VPN Gate 公开列表、热重载换血）。

国家：全部日本（2026-12-20 用户决定；美国/台湾志愿者太少且认证失败/超时，新加坡无志愿者）。三个入口 `/ch/jp`、`/ch/jp2`、`/ch/jp3` 同走 HOME-JP url-test 组（自动挑延时最低线路），合并订阅在 `/feed-<TOKEN>`，节点名 JP-Home-1/2/3。

## 仓库里有什么 / 没有什么

- 有：Kraftfile、Dockerfile、scripts/（种子生成、订阅生成、逐国验真）、refresh/ 源码、core.yaml / edge.conf 模板（占位符 `<YOUR_UUID>` / `<YOUR_FEED_TOKEN>`）、start.sh。
- 没有（故意不入库，公开仓库）：真实 UUID、feed token、生成的订阅文件、种子节点文件、二进制（core=Mihomo、edge=Caddy、refresh 编译产物、busybox）、CA 证书包。这些只存在于部署镜像和维护者的私有配置里。

## 重新部署要点（2026-12-20 实测）

1. 生成种子：`python3 scripts/build_seeds.py --countries JP --out rootfs/etc/app/seeds`。某国无可达 TCP 网关时脚本不写文件，需手动放 `proxies: []` 占位，容器内 refresh 会自动补齐。
2. 替换 core.yaml 的 `<YOUR_UUID>`、edge.conf 的 `<YOUR_FEED_TOKEN>`；用 make_feed.py 按最终域名生成 `rootfs/etc/app/feed/list.txt`。
3. 放入二进制：Mihomo linux-amd64（需 with_gvisor 构建）→ `rootfs/usr/local/bin/core`；Caddy linux-amd64 → `edge`；`cd refresh && CGO_ENABLED=0 go build -o ../rootfs/usr/local/bin/refresh .`。
4. rootfs 里必须自带 shell：静态 busybox 放 `rootfs/bin/busybox`，并建 `sh/mkdir/cp/basename` 软链；CA 证书放 `rootfs/etc/ssl/certs/ca-certificates.crt`。否则实例启动即 exit 1（/bin/sh 不存在）。
5. 构建推送：`unikraft build . --output alan/harbor:latest`（本地构建；远程 builder 需 org:builds 权限，免费组织没有）。/tmp 空间小，构建时设 `TMPDIR` 到大磁盘目录。
6. 运行：`unikraft run --metro sin --name harbor --domain <label> -p 443:8080/http+tls -m 512M --image alan/harbor:latest`。域名固定 label，订阅链接不变。
7. 交付前逐国验真：`python3 scripts/verify_countries.py --feed-url https://<domain>/feed-<TOKEN> --xray <xray路径>`，只交付 204 通过、出口国家一致、isResidential=true 的国家。

## 日常维护（Muse 负责）

- 每日巡检：实例状态、订阅可达、逐国验真抽查、免费额度消耗（$5 额度，512MiB 常驻按量计费，额度耗尽前提醒用户，不绑卡）。
- 异常（实例挂掉、多国失效、额度将尽）才通知用户；正常静默。
- 出口为 VPN Gate 公开志愿者家宽：只进普通浏览分组，不用于银行/支付/主力账号/AI 账号登录。
