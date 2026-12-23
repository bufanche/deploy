# 不翻车一键部署

在 VPS 上粘贴一条命令，装好自用的 sing-box 节点。网页上选协议、生成命令：<https://bufanche.com/tools/deploy/>

```bash
curl -fsSLo bfc.sh https://bufanche.com/deploy.sh && sh bfc.sh --reality --hy2
```

不带参数时默认装 VLESS + REALITY（TCP 443）和 Hysteria2（UDP 443），并开启 BBR。

## 支持什么

**协议**（sing-box 1.14 的全部代理入站）：VLESS + REALITY、Hysteria2、TUIC v5、AnyTLS、Shadowsocks 2022、ShadowTLS v3、Trojan、VMess + WebSocket、NaiveProxy、Hysteria v1、Snell v5、SOCKS5，以及 Cloudflare 隧道（sing-box 内置的 cloudflared 入站）。

**系统**：Debian 12、13，Ubuntu 20.04、22.04、24.04，Rocky Linux / AlmaLinux 8、9，CentOS Stream 9，Alpine 3.18 以上。systemd、OpenRC 都支持；没有 init 系统的容器用 crontab 开机启动。CPU 支持 x86_64、ARM64、ARMv7。

**优化**：BBR + fq；按带宽和延迟计算 TCP 缓冲区；小内存机器加 swap。

## 装完给什么

客户端分两类，一类认链接，一类只认配置文件。装完脚本会问你用哪个，也可以在命令里加 `--client=clash` 直接指定：

| 选项 | 客户端 | 给什么 |
|---|---|---|
| `link` 通用链接 | v2rayN、v2rayNG、小火箭 Shadowrocket、NekoBox、Hiddify、Karing | 每个协议一行 `vless://` 这类链接 |
| `clash` Clash 系 | Clash Verge Rev、FlClash、Clash Meta for Android、Clash Mi、Clash Party、OpenClash（都是 mihomo 内核） | 完整配置 `/etc/bfc/clash.yaml`，国内直连、其他走节点 |
| `singbox` | sing-box 官方客户端 SFA、SFI、SFM（1.12 以上） | 完整配置 `/etc/bfc/sing-box-client.json` |
| `surge` | Surge | 装了 Snell 才有，一行 [Proxy] 配置 |

Clash 系不支持 NaiveProxy 和 Snell v5，这两个不会出现在 `clash.yaml` 里。配置里的分流规则文件来自 <https://bufanche.com/tools/rules/>（镜像自 MetaCubeX/meta-rules-dat）。

## 和别的一键脚本有什么不同

- **命令里看得到装了什么。** 选项全写在命令上，加 `--dry-run` 只列清单不改系统。
- **锁定版本。** sing-box 版本和每个架构的 sha256 写死在脚本里，对不上就停止安装。
- **密钥在服务器上生成。** 网页只拼命令，不发请求，也不收集任何数据。
- **不碰别的东西。** 不换内核、不改 SSH；端口被占就换一个；服务名是 `bfc`，和你自己装的 sing-box 不冲突。
- **能撤回。** 本版只记录自己新增的防火墙规则，卸载时保留原有规则。安装、增删协议、更新失败时恢复原配置、程序和服务状态。旧版未标记归属的防火墙规则会保留并提示手动核对。
- **重跑结果不变。** 同一条命令再跑一次，密钥和端口沿用上次的，节点链接不变。
- **代理用户碰不到本机。** 默认拒绝内网地址、配置生成时的本机接口地址和探测到的公网地址。服务器新增或更换 IP 后需执行 `bfc reload` 刷新限制。

## 管理

| 命令 | 作用 |
|---|---|
| `bfc` | 管理菜单 |
| `bfc info` | 问你用哪个客户端，给出对应的链接或配置文件 |
| `bfc info clash` | 直接给某一种，可选 `link`、`clash`、`singbox`、`surge`、`all` |
| `bfc qr` | 二维码 |
| `bfc add --tuic --anytls` | 增加协议 |
| `bfc del tuic` | 删除协议 |
| `bfc restart` / `bfc log` | 重启 / 日志 |
| `bfc update` | 更新脚本和 sing-box，链接不变 |
| `bfc uninstall` | 卸载 |

全部选项：`sh bfc.sh --help`

使用 `--domain` 时，TCP 80 必须保持空闲，并在云安全组中持续放行，供证书签发和续期。脚本会在已开启的系统防火墙里放行 TCP 80。指定 `--ipv6` 时若没有可用公网 IPv6，会明确报错。

`--dry-run` 不会停止服务或写文件；没有 bash 的系统会提示先安装 bash，本次不自动安装。配置变更通过 `/run/bfc-change.lock` 避免同时执行；正常退出会清理锁，被 `kill -9` 或断电中断时需先核对服务及残留备份再处理锁。软件包安装、BBR 和 swap 等系统优化不在配置回滚范围内。

## 文件

| 位置 | 内容 |
|---|---|
| `/usr/local/bin/bfc-sing-box` | sing-box 官方 musl 静态版 |
| `/usr/local/bin/bfc` | 本脚本 |
| `/etc/bfc/` | 配置、密钥、证书、节点链接（仅 root 可读） |
| `/etc/sysctl.d/99-bfc.conf` | BBR、TCP 调优（选了才有） |

## 测试

`tests/docker-test.sh` 在各发行版容器里安装，再用本机 sing-box 和 mihomo 当客户端逐个协议实际连通（mihomo 用的就是生成的 `clash.yaml` 里的节点），最后测 `bfc del`、`bfc add`、重跑和卸载。

```bash
tests/docker-test.sh debian:12 ubuntu:24.04 alpine:3.22
```

针对性回归和真实网络测试（都在隔离容器中运行）：

```bash
docker run --rm -v "$PWD:/src:ro" ubuntu:24.04 bash /src/tests/regression-test.sh
docker run --rm --cap-add NET_ADMIN -v "$PWD:/src:ro" alpine:3.22 sh -c 'apk add --no-cache bash curl >/dev/null && bash /src/tests/safety-test.sh'
docker run --rm --cap-add NET_ADMIN -v "$PWD:/src:ro" bfc-systemd-ubuntu bash /src/tests/firewall-test.sh
```

最后一项使用 `tests/init-test.sh` 构建的、包含 UFW 和 iptables 的 Ubuntu 测试镜像。安全测试覆盖本机公网 IPv4、IPv6、IPv4 映射地址、域名解析、正常公网访问，以及配置、输出、启动和更新失败恢复。

## 许可

MIT。sing-box 本身是 GPL-3.0，本脚本只下载它的官方发布版，不包含其代码。
