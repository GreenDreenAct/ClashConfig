# ClashConfig

> 自用 **Mihomo (Clash.Meta)** 分流配置 —— 基于 [SukkaW Ruleset](https://ruleset.skk.moe/)、Fake-IP（ARC 缓存）、MIPS TUN 协议栈与精细化场景策略组构建。

![Core](https://img.shields.io/badge/Core-Mihomo%20(Clash.Meta)-blue?style=flat-square)
![Ruleset](https://img.shields.io/badge/Ruleset-ruleset.skk.moe-00b894?style=flat-square)
![TUN Stack](https://img.shields.io/badge/TUN%20Stack-MIPS-6c5ce7?style=flat-square)
![DNS](https://img.shields.io/badge/DNS-Fake--IP%20%2B%20ARC-fdcb6e?style=flat-square)

---

## 核心特性

- **高性能内核参数调优**：开启 `unified-delay` 统一延迟测速与 `tcp-concurrent` TCP 并发连接；启用 `store-selected` 与 `store-fake-ip` 持久化状态；`find-process-mode: strict` 实现严格进程匹配。
- **现代 TUN 模式与协议嗅探**：
  - 默认启用 `TUN` 模式并采用 `mips`（mihomo IP stack）纯 Go 用户态协议栈，配合 `strict-route`、`auto-route`、`auto-detect-interface` 与 `53` 端口 DNS 劫持（UDP/TCP）。
  - 启用 `sniffer` 流量嗅探（`force-dns-mapping` + `parse-pure-ip`），覆盖 HTTP（`80`, `8080-8880`，开启目标覆盖）、TLS（`443`, `8443`）与 QUIC（`443`, `8443`）。
- **Fake-IP + ARC DNS 架构**：
  - 采用 `fake-ip`（`198.18.0.1/16`）与 `ARC`（Adaptive Replacement Cache）缓存算法提升命中率；上游全部走加密 DoH（阿里 `223.5.5.5` + 腾讯 DNSPod `1.12.12.12`）。
  - 内置经过整理的 `fake-ip-filter` 放行列表，覆盖局域网域名、NTP 时间同步、Windows / Android / 三星国行连通性检测、STUN 联机与语音通话、微信 / QQ 本地快速登录以及 AdGuard 桌面端。
- **零硬编码节点的订阅编排**：
  - 通过 `proxy-providers` 托管订阅（默认 24 小时同步，每小时懒加载 `generate_204` 健康检查），仓库中不包含任何私有订阅链接或密钥。
  - 所有策略组均开启 `include-all: true`，自动聚合节点并按正则划分为 5 个地区组与 10 个业务分流组。
- **「先非 IP、后 IP」低开销分流体系**：
  - 完整接入 21 组 [SukkaW Ruleset (`ruleset.skk.moe`)](https://ruleset.skk.moe/) 规则集（每 12 小时自动更新并本地缓存至 `./sukkaw_ruleset/`），优先通过进程与域名完成分流，最大程度减少不必要的 DNS 解析开销。

---

## 架构与流量路由

```mermaid
flowchart TD
    IN["入站流量 (Mixed :7890 / TUN MIPS)"] --> SNIFF["协议嗅探 Sniffer (HTTP / TLS / QUIC)"]
    SNIFF --> PROC{"进程匹配 (Emby 客户端)"}
    PROC -->|"小幻影视 / Android Hills"| G_EMBY["Emby 策略组"]
    PROC -->|未命中| NONIP["Non-IP 域名规则阶段 (16 组 Rule-Set)"]

    NONIP -->|直连 / Apple CN / 国内 / 内网| DIRECT1["DIRECT"]
    NONIP -->|CDN / 流媒体 / TG / 下载 / 苹果微软 / AIGC / 海外| BIZ["对应业务策略组"]
    NONIP -->|未命中| IPSTAGE["IP / CIDR 规则阶段 (5 组 Rule-Set)"]

    IPSTAGE -->|Telegram IP / 流媒体 IP| BIZ2["Telegram / 流媒体"]
    IPSTAGE -->|局域网 IP / 国内 IP / China IP| DIRECT2["DIRECT"]
    IPSTAGE -->|未命中| MATCH["MATCH 兜底 -> 默认策略组"]
```

---

## 策略组设计

所有策略组均为 `select` 手动可控模式，并启用 `include-all: true`，既可指向地区子组，也可直接单选任意节点。

### 业务场景组（10 组）

| 策略组 | 默认候选顺序 | 说明 |
| :--- | :--- | :--- |
| **默认** | `DIRECT` → 5 地区组 → 全部节点 | 最终 `MATCH` 兜底策略 |
| **Emby** | `默认` → `DIRECT` → 5 地区组 → 全部节点 | 进程级分流：Windows 小幻影视 (`RodelPlayer.Sprout.exe`)、Android Hills (`com.mountains.hills`) |
| **静态 CDN** | `默认` → `DIRECT` → 5 地区组 → 全部节点 | 静态资源与公共 CDN 域名 |
| **流媒体** | `默认` → `DIRECT` → 5 地区组 → 全部节点 | 海外流媒体域名与 IP |
| **Telegram** | `默认` → `DIRECT` → 5 地区组 → 全部节点 | Telegram 域名与 IP 段 |
| **Apple & Microsoft 国内 CDN** | `默认` → `DIRECT` → 5 地区组 → 全部节点 | 苹果与微软国内可直连 CDN |
| **软件、游戏和驱动的下载和更新** | `默认` → `DIRECT` → 5 地区组 → 全部节点 | 大流量更新与下载服务 |
| **苹果和微软服务** | `默认` → `DIRECT` → 5 地区组 → 全部节点 | Apple / Microsoft 核心海外服务 |
| **AIGC 类服务** | `默认` → `DIRECT` → 5 地区组 → 全部节点 | AI 聊天、API 与生成式服务 |
| **常见海外** | `默认` → `DIRECT` → 5 地区组 → 全部节点 | 通用海外常见站点 |

### 地区筛选组（5 组）

通过不区分大小写的正则表达式自动匹配国旗 Emoji、中文地名/专线前缀及常见英文/机场三字码：

| 地区组 | 匹配关键词示例 |
| :--- | :--- |
| **香港** | `🇭🇰` / 香港 / 深港 / 沪港 / 广港 / 京港 / `HK` / `HKG` / `Hong Kong` |
| **台湾** | `🇹🇼` / 台湾 / 台灣 / 台北 / 新北 / 台中 / 高雄 / 彰化 / `TW` / `TWN` / `Taiwan` |
| **日本** | `🇯🇵` / 日本 / 东京 / 大阪 / 名古屋 / 埼玉 / 川日 / 沪日 / 深日 / 广日 / `JP` / `JPN` / `Tokyo` / `Osaka` |
| **美国** | `🇺🇸` / 美国 / 美國 / 洛杉矶 / 圣何塞 / 西雅图 / 芝加哥 / 达拉斯 / 硅谷 / 纽约 / 凤凰城 / 波特兰 / `US` / `USA` |
| **新加坡** | `🇸🇬` / 新加坡 / 狮城 / 坡县 / 沪新 / 深新 / 广新 / `SG` / `SGP` / `Singapore` |

---

## 规则集清单

<details>
<summary>点击展开全部 21 组 Rule Providers（按匹配优先级排列）</summary>

| 阶段 | Provider 名称 | Behavior | 命中策略 | 规则源 |
| :---: | :--- | :---: | :--- | :--- |
| Non-IP | `direct_non_ip` | `classical` | `DIRECT` | `non_ip/direct.txt` |
| Non-IP | `cdn_domainset` | `domain` | `静态 CDN` | `domainset/cdn.txt` |
| Non-IP | `cdn_non_ip` | `classical` | `静态 CDN` | `non_ip/cdn.txt` |
| Non-IP | `stream_non_ip` | `classical` | `流媒体` | `non_ip/stream.txt` |
| Non-IP | `telegram_non_ip` | `classical` | `Telegram` | `non_ip/telegram.txt` |
| Non-IP | `apple_cdn` | `domain` | `Apple & Microsoft 国内 CDN` | `domainset/apple_cdn.txt` |
| Non-IP | `microsoft_cdn_non_ip` | `classical` | `Apple & Microsoft 国内 CDN` | `non_ip/microsoft_cdn.txt` |
| Non-IP | `download_domainset` | `domain` | `软件、游戏和驱动的下载和更新` | `domainset/download.txt` |
| Non-IP | `download_non_ip` | `classical` | `软件、游戏和驱动的下载和更新` | `non_ip/download.txt` |
| Non-IP | `apple_cn_non_ip` | `classical` | `DIRECT` | `non_ip/apple_cn.txt` |
| Non-IP | `apple_services` | `classical` | `苹果和微软服务` | `non_ip/apple_services.txt` |
| Non-IP | `microsoft_non_ip` | `classical` | `苹果和微软服务` | `non_ip/microsoft.txt` |
| Non-IP | `ai_non_ip` | `classical` | `AIGC 类服务` | `non_ip/ai.txt` |
| Non-IP | `global_non_ip` | `classical` | `常见海外` | `non_ip/global.txt` |
| Non-IP | `domestic_non_ip` | `classical` | `DIRECT` | `non_ip/domestic.txt` |
| Non-IP | `lan_non_ip` | `classical` | `DIRECT` | `non_ip/lan.txt` |
| IP | `telegram_ip` | `classical` | `Telegram` | `ip/telegram.txt` |
| IP | `stream_ip` | `classical` | `流媒体` | `ip/stream.txt` |
| IP | `lan_ip` | `classical` | `DIRECT` | `ip/lan.txt` |
| IP | `domestic_ip` | `classical` | `DIRECT` | `ip/domestic.txt` |
| IP | `china_ip` | `ipcidr` | `DIRECT` | `ip/china_ip.txt` |

> 所有规则集均来自 `https://ruleset.skk.moe/Clash/`，格式为 `text`，更新间隔 `43200` 秒（12 小时）。

</details>

---

## 快速开始

### 1. 环境要求

本配置使用了 `stack: mips`、`cache-algorithm: arc` 与 `include-all` 等现代特性，需使用较新版本的 **Mihomo (Clash.Meta)** 内核及其客户端，例如：

- **Windows / macOS / Linux**：Clash Verge Rev、Mihomo Party (Clash Party)、FlClash
- **Android**：Clash Meta for Android、FlClash

### 2. 获取配置

直接下载 [config.yaml](./config.yaml) 或在客户端中导入 Raw 地址：

```text
https://raw.githubusercontent.com/GreenDreenAct/ClashConfig/main/config.yaml
```

### 3. 填入机场订阅

在 `config.yaml` 中找到 `proxy-providers` 区块，将你的订阅链接填入 `url` 字段：

```yaml
proxy-providers:
  provider:
    url: "https://your-subscription-url-here"
    type: http
    interval: 86400
    health-check:
      enable: true
      url: https://www.gstatic.com/generate_204
      interval: 3600
      lazy: true
```

### 4. 按需微调

| 参数 | 默认值 | 调整建议 |
| :--- | :---: | :--- |
| `mixed-port` | `7890` | 本地混合代理端口，与其他软件冲突时可修改 |
| `allow-lan` | `false` | 需要局域网其他设备共享代理时改为 `true` |
| `ipv6` | `false` | 宽带与节点均支持 IPv6 时可同时开启全局与 `dns.ipv6` |
| `tun.stack` | `mips` | 如旧版内核不支持 `mips`，可回退为 `mixed` 或 `system` |
| `rules` 顶部进程规则 | Emby 客户端 | 可参考 `PROCESS-NAME` 语法补充自定义应用分流 |

---

## 致谢

- [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo) — 核心代理引擎
- [SukkaW Ruleset (`ruleset.skk.moe`)](https://ruleset.skk.moe/) — 精细化 Non-IP / IP 规则集
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) & [xishang0128/geoip](https://github.com/xishang0128/geoip) — GeoIP / GeoSite / ASN 数据库
