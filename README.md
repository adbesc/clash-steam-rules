# Steam 直连规则集（Clash Verge Rev / mihomo）

面向 **Clash Verge Rev**（内核 mihomo，本机实测 v1.19.34）。只覆盖 Steam 的**游戏内容下载、游戏更新/DLC、联机**，全部走 `DIRECT`。

**明确不含**：商店、社区、视频/直播、客户端更新、创意工坊、云存档。

## 文件

| 文件 | 覆盖范围 | 条目 |
| --- | --- | --- |
| `steam-direct.yaml` | 合并版（推荐） | 24 |
| `steam-download.yaml` | 仅游戏内容下载 CDN | 17 |
| `steam-update.yaml` | 仅游戏补丁 / DLC 通道 | 5 |
| `steam-network.yaml` | 仅联机与客户端服务 | 7 |

多 CDN：Valve 自营（steamcontent / steamserver）、Akamai SteamPipe（含 KR 节点）、SteamPipe `*.cdn.steampipe.steamcontent.com`、蒸汽平台三朵云（阿里/腾讯/网宿）、金山云、白山云、国区 manlaxy、阿里云内容节点（queniujq / pphimalayanrt）、澳新俄 ISP 缓存、Comcast 边缘缓存。

> **游戏更新与下载在域名层无法区分**：Steam 的补丁、DLC 与整包下载共用同一套内容 CDN（`steamcontent.com` / `steamserver.net` / SteamPipe），所以 `steam-update.yaml` 只是这套 CDN 的子集。要保留游戏更新就必须用它，反之亦然。

## 与社区最新清单的比对（2026-12-02）

拉取并对齐了三家清单：

- **blackmatrix7/ios_rule_script** `rule/Clash/Steam/Steam.yaml` —— 69 条，标注更新于 **2026-10-24**
- **v2fly/domain-list-community** `data/steam` —— 61 条
- **MetaCubeX/meta-rules-dat** `geo/geosite/steam.yaml`

本次**新增 3 条**（社区有、我们原先没有，且实测存活、属于允许的三类）：

| 新增 | 归类 | 实测 |
| --- | --- | --- |
| `steampipe-kr.akamaized.net` | 下载 | 23.211.177.140（CNAME a1507.dscd.akamai.net），命中 RuleSet(steam-download)，HTTP 200 |
| `edge.steam-dns.top.comcast.net` | 下载 | 69.241.104.172 存活，规则命中正确；该节点只服务 Comcast 用户，本机 dial 超时属预期 |
| `steamconnecttest.com` | 联机 | 2.17.106.210，命中 RuleSet(steam-network)，HTTP 200 |

**未采纳**的社区条目，分四类：

1. **已失效（社区仍在抄）**：`steam.apac/eca/naeu/ru.qtlglb.com`、`dl.steam.ksyna.com`、`steamcontent.tnkjmec.com`、`steamcloud.akamaized.net`、`a4e8s8k3.map2.ssl.hwcdn.net`、`f3b7q2p3.ssl.hwcdn.net`、`st.dl.pinyuncloud.com`（指向停放 IP）、`steamstatic.com.8686c.com` / `steampowered.com.8686c.com`（NXDOMAIN）、`steam-api.com`（无 A 记录）、`steamos.cloud`（无 A 记录）
2. **属你排除的六类**：`steamstatic.com`、`steamcdn-a.akamaihd.net`、`client-update.queniuqe.com`、`steamstore-a.akamaihd.net`（客户端更新/商店）；`steamcloudsweden.blob.core.windows.net`、`steamugcquincy.blob.core.windows.net`（云存档/UGC）；`steamcommunity*`（社区）；`steambroadcast.akamaized.net`、`steam.tv`、`steammobile.akamaized.net`、`steamvideo-a.akamaihd.net`（视频/直播）；`steamuserimages*`、`steamusercontent*`（社区/创意工坊）
3. **非 Steam 域名**：`dota2.com`、`dota2.com.cn`、`csgo.com.cn`、`csgo.wmsj.cn`、`dota2.wmsj.cn`、`wmsjsteam.com`（完美世界国服启动器）、`steamunlocked.net`（第三方站点）、`steamstat.us`（第三方状态站）、`humblebundle.com` / `fanatical.com`（第三方商店）
4. **只有父域、会误伤**：`steampowered.com`（会连带商店）、`steamcommunity.com`（社区）、`s.team` / `steamdeck.com`（商店短链与产品站）

## 接入 Clash Verge Rev

### 方式一：rule-providers + RULE-SET（推荐）

1. 把 yaml 复制到配置目录（设置里可「打开配置目录」）：

   `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\RuleSet\`

2. 订阅卡片右键 → **编辑全局扩展配置（Merge）**：

   ```yaml
   rule-providers:
     steam-direct:
       type: file
       behavior: classical
       path: ./RuleSet/steam-direct.yaml
   ```

3. 同一订阅 → **编辑规则（Rules）**：

   ```yaml
   prepend:
     - RULE-SET,steam-direct,DIRECT
   append: []
   delete: []
   ```

4. 保存后重启内核。日志可见 `match RuleSet(steam-direct) using DIRECT`。

> mihomo 对 `type: file` 有路径限制，只能读内核 home 目录内的文件（否则报 `path is not subpath of home directory`）。放 Verge 的 `RuleSet/` 用 `./RuleSet/xxx.yaml` 最稳，不要写盘符绝对路径。
> 想让下载/联机分别走不同策略，就用三张分文件各挂一条 RULE-SET。

### 方式二：远程 URL 托管

```yaml
rule-providers:
  steam-direct:
    type: http
    behavior: classical
    url: https://raw.githubusercontent.com/<user>/<repo>/main/steam-direct.yaml
    path: ./ruleset/steam-direct.yaml
    interval: 86400
```

### 方式三：不用 rule-provider（零依赖）

把下面 24 行写进 **Rules override 的 `prepend`**（每条补 `,DIRECT`）：

```yaml
prepend:
  - DOMAIN-SUFFIX,steamcontent.com,DIRECT
  - DOMAIN-SUFFIX,steamserver.net,DIRECT
  - DOMAIN-SUFFIX,steampipe.akamaized.net,DIRECT
  - DOMAIN-SUFFIX,steampipe-partner.akamaized.net,DIRECT
  - DOMAIN-SUFFIX,steampipe-kr.akamaized.net,DIRECT
  - DOMAIN-SUFFIX,dl.steam.clngaa.com,DIRECT
  - DOMAIN-SUFFIX,st.dl.eccdnx.com,DIRECT
  - DOMAIN-SUFFIX,st.dl.bscstorage.net,DIRECT
  - DOMAIN-SUFFIX,gstore.val.manlaxy.com,DIRECT
  - DOMAIN-SUFFIX,lv.queniujq.cn,DIRECT
  - DOMAIN-SUFFIX,xz.pphimalayanrt.com,DIRECT
  - DOMAIN-SUFFIX,steamchina.com,DIRECT
  - DOMAIN-SUFFIX,steam.cdn.on.net,DIRECT
  - DOMAIN-SUFFIX,steam.cdn.orcon.net.nz,DIRECT
  - DOMAIN-SUFFIX,steam.cdn.slingshot.co.nz,DIRECT
  - DOMAIN-SUFFIX,steam.cdn.webra.ru,DIRECT
  - DOMAIN-SUFFIX,edge.steam-dns.top.comcast.net,DIRECT
  - DOMAIN,api.steampowered.com,DIRECT
  - DOMAIN,login.steampowered.com,DIRECT
  - DOMAIN-SUFFIX,steamgames.com,DIRECT
  - DOMAIN-SUFFIX,steam-chat.com,DIRECT
  - DOMAIN-SUFFIX,steamconnecttest.com,DIRECT
  - DOMAIN-SUFFIX,valvesoftware.com,DIRECT
  - DOMAIN-SUFFIX,valve.net,DIRECT
append: []
delete: []
```

## 校验（本机实测）

```powershell
& "D:\Clash Verge\verge-mihomo.exe" -t -d <含yaml的目录> -f <测试config>
# -> configuration file ... test is successful
```

真实流量匹配（`MATCH,REJECT` 兜底，用来证明范围）：

| 探测域名 | 归属 | 命中 |
| --- | --- | --- |
| cache1-hkg1.steamcontent.com | 游戏下载 | RuleSet(steam-download) DIRECT，HTTP 200 |
| steampipe-kr.akamaized.net | 游戏下载 | RuleSet(steam-download) DIRECT，HTTP 200 |
| steamconnecttest.com | 联机 | RuleSet(steam-network) DIRECT，HTTP 200 |
| steamgames.com | 联机 | RuleSet(steam-network) DIRECT，HTTP 301 |
| api.steampowered.com | 联机/客户端服务 | RuleSet(steam-network) DIRECT，HTTP 404 |
| store.steampowered.com | 商店 | **MATCH REJECT** |
| steamcommunity.com | 社区 | **MATCH REJECT** |
| cdn.akamai.steamstatic.com | 客户端更新 | **MATCH REJECT** |
| steambroadcast.akamaized.net | 视频/直播 | **MATCH REJECT** |
| steamusercontent.com | 创意工坊 | **MATCH REJECT** |
| steamcloud.com | 云存档 | **MATCH REJECT** |

## 收录依据（2026-12-02 公共 DNS 实测）

| 域名 | 解析结果 | 角色 |
| --- | --- | --- |
| steamcontent.com | cache1-hkg1 → 103.28.54.136 | Valve 主力内容 CDN |
| steamserver.net | 子域在用（apex 无 A，suffix 覆盖） | 内容服务器 / 调度 |
| steampipe.akamaized.net | 23.55.179.141 | Akamai SteamPipe |
| steampipe-partner.akamaized.net | 23.55.179.134 | Akamai 合作节点 |
| steampipe-kr.akamaized.net | 23.211.177.140 | Akamai 韩国节点 |
| alibaba.cdn.steampipe.steamcontent.com | 43.109.70.194 | 阿里云 SteamPipe（被 steamcontent.com 覆盖） |
| dl.steam.clngaa.com | 120.232.174.140 | 金山云 |
| st.dl.eccdnx.com | 183.61.239.179 | 白山云 |
| st.dl.bscstorage.net | 39.137.108.194 | 白山云 |
| gstore.val.manlaxy.com | 175.6.52.123 | 国区下载 CDN |
| lv.queniujq.cn | 183.240.239.20 | 阿里云 |
| xz.pphimalayanrt.com | 124.225.125.166 | 阿里云 |
| steamchina.com | 111.8.3.217 | 蒸汽平台（含 cdn-ali / cdn-qc / cdn-ws） |
| steam.cdn.on.net | 192.231.203.169 | 澳洲 ISP 缓存 |
| steam.cdn.orcon.net.nz | 101.98.5.185 | 新西兰 ISP 缓存 |
| steam.cdn.slingshot.co.nz | 101.98.5.185 | 新西兰 ISP 缓存 |
| steam.cdn.webra.ru | 93.92.70.34 | 俄罗斯 ISP 缓存 |
| edge.steam-dns.top.comcast.net | 69.241.104.172 | Comcast 边缘缓存 |
| api.steampowered.com | 23.54.118.49 | 客户端 API |
| login.steampowered.com | 184.24.154.161 | 登录 |
| steamgames.com | 104.89.103.51 | 游戏服务器 / 匹配 |
| steam-chat.com | 23.200.180.209 | 聊天语音中继 |
| steamconnecttest.com | 2.17.106.210 | 网络连通性检测 |
| valvesoftware.com | 23.55.44.142 | Valve 服务端 |
| valve.net | 无 apex A（兜底保留） | Valve 基础设施 |

## 注意

- **fake-ip**：本机 DNS 为 `enhanced-mode: fake-ip`，DIRECT 域名由内核用 nameserver 解析后直连，域名类规则不受影响。
- **SDR（Steam Datagram Relay）** 走 UDP + IP，域名规则覆盖不到；联机若要整客户端直连，需另加 `PROCESS-NAME,steam.exe,DIRECT`（会把商店/社区一起直连，超出本规则集范围，默认不给）。
- 客户端更新与云存档**故意不收录**。
- 社区清单拉取与比对用的原始文件留在 `.community/`，便于下次比对。
