<div align="center">

<img src="assets/app-icon.png" width="96" height="96" alt="iNTM 应用图标">

# iNTM

**看清每次连接，掌控 Mac 网络。**

为 macOS 打造的网络流量监控与应用防火墙。

[![支持 macOS 14 及以上版本](https://img.shields.io/badge/macOS-14%2B-147ce5?style=flat-square)](https://apps.apple.com/cn/app/intm/id6758553441)
[![免费提供，含 App 内购买](https://img.shields.io/badge/免费提供-含_App_内购买-347d39?style=flat-square)](https://intm.opcdrive.com/zh-CN/editions)

**[在 Mac App Store 获取 iNTM](https://apps.apple.com/cn/app/intm/id6758553441)** · [体验官网交互演示](https://intm.opcdrive.com/zh-CN) · [使用帮助](https://intm.opcdrive.com/zh-CN/faq)

[English](README.md) · 简体中文

</div>

![iNTM 3.0 工作区：可展开的应用与域名列表、上传和下载图表，以及应用实时网速](screenshots/v3/01-realtime-overview.png)

iNTM 将实时流量、应用连接、历史统计和防火墙控制整合到一个原生工作区。找到占用带宽的应用，展开它的连接目标，再决定哪些连接可以通过。

**基础功能永久免费。** Pro 提供更长的历史范围、更多防火墙模式、连接条件规则和显示自定义。截图展示 iNTM 3.0 英文界面，包含部分 Pro 功能。[对比免费版与 Pro](#免费版与-pro) · [查看全部截图](screenshots/README.md)。

## 找到流量背后的应用

按上传速度、下载速度或最近活动排序，逐级展开应用、域名和具体连接，也可以直接搜索应用名、域名或 IP。选中应用后，查看实时流量、连接协议与端口，以及本机应用身份和代码签名信息。

![在 iNTM 中选中应用，查看实时流量曲线和 TCP、UDP 连接详情](screenshots/v3/02-per-app-live-connections.png)

## 在同一个工作区管理联网权限

在黑名单模式下，从应用行直接阻止或解除阻止受支持的应用。Pro 进一步支持按域名、IP 地址、IPv4 网段、端口、协议和连接方向设置允许或阻止规则，并可分组管理、包含子域名或设置有效期。

![iNTM 连接树中的已阻止目标，以及父级应用的部分阻止状态](screenshots/v3/03-granular-firewall.png)

根据自己的使用方式，选择未命中规则时如何处理连接：

| 模式 | 行为 | 适用版本 |
| --- | --- | --- |
| **黑名单** | 默认允许，阻止命中阻止规则的连接。 | 免费版与 Pro |
| **白名单** | 默认阻止受管连接，放行命中允许规则的连接。 | Pro |
| **授权** | 对系统豁免之外、未命中规则的受管连接询问；超时未处理则放行。 | Pro |
| **静默** | 默认允许；仅对未命中规则，且已确认程序缺少受信任证书签名的出站连接询问。 | Pro |

[预览模式选择面板](screenshots/v3/04-protection-modes.png) · [防火墙常见问题与当前应用支持范围](https://intm.opcdrive.com/zh-CN/faq)

## 在地图上查看连接去向

切换全部应用或单个应用，查看远端 IP 的近似地理位置。同一位置的连接会合并为一条路线。Pro 提供连接列表、国家与城市详情和路线选择，完整展示已定位位置，不设固定路线数量上限。

![iNTM 连接地图：远端位置、流量路线，以及按国家分组的连接列表](screenshots/v3/05-global-connection-map.png)

IP 位置是近似值，可能对应 CDN、代理或网络出口。部分连接可能无法定位，绘制路线也需要本机位置可用。地图连线用于展示连接两端，并非数据包实际经过的物理路径。

## 回看一段时间的网络用量

按应用或时间比较上传与下载总量。免费版可查看当天统计；Pro 扩展到最近 24 小时、7 天、30 天、一年或全部已有记录。查看流量较大的应用，并进一步检查其主要连接。

![iNTM 历史统计：累计上传、下载总量与按时间分组的流量图表](screenshots/v3/08-time-traffic-history.png)

## 在菜单栏随时查看网速

无需打开主窗口，即可看到上传与下载速度。点开菜单栏面板查看实时图表和活跃应用，需要时固定面板，或快速回到工作区。

![iNTM 菜单栏网速与监控面板，包含流量图表和活跃应用](screenshots/v3/09-menubar-monitor.png)

基于 SwiftUI 与 AppKit 构建，支持深浅色外观、可调整大小的面板、登录时启动、菜单栏运行和 **21 种界面语言**，并提供本机数据的手动备份与恢复。

## 免费版与 Pro

Pro 包含免费版的全部功能。

| 功能 | 免费版 | Pro |
| --- | --- | --- |
| 菜单栏网速、分应用流量、域名与连接目标 | 支持 | 支持 |
| 实时趋势范围 | 最近 1 分钟 | 最近 1、3、5 或 10 分钟 |
| 历史统计 | 当天，自动粒度 | 当天、最近 24 小时、7 天、30 天、一年或全部记录 |
| 防火墙 | 在黑名单模式中阻止或解除阻止受支持的整个应用 | 四种模式、连接条件规则、显式允许与自定义规则组 |
| 连接地图 | 地图概览；单个应用最多同时显示 10 条路线，全部应用最多 100 条 | 展示全部已定位位置，无固定路线数量上限；支持连接列表、城市详情与路线高亮 |
| 监控更新间隔 | 1 秒 | 0.5、1 或 5 秒 |
| 显示设置 | 默认流量配色、紧凑列表与字节每秒 | 自定义配色、列表密度、网速单位，以及应用曲线和防火墙快捷按钮的显示 |

路线按位置聚合，不等同于连接数量；免费版路线额度不限制位置标注与统计。详见[完整版本对比](https://intm.opcdrive.com/zh-CN/editions)。

符合资格的订阅用户可 **免费使用 Pro 14 天**。试用后按所选套餐自动续订，除非至少在试用或计费周期结束前 24 小时取消。永久 Pro 许可为单独的一次性购买。试用资格、实际期限、价格与条款以 App Store 购买确认页为准。可在 App Store 账户中管理订阅，在 App 内 Pro 面板中恢复购买。

## 开始使用

需要 **macOS 14.0 或更高版本**。

1. [从 Mac App Store 安装 iNTM](https://apps.apple.com/cn/app/intm/id6758553441)。
2. 启动应用，按引导阅读隐私政策，在 macOS 中启用 iNTM 网络扩展，并允许网络过滤。
3. 打开工作区查看流量，或让 iNTM 常驻菜单栏。

引导会根据 macOS 版本展示相应步骤。授权、修复、恢复购买与移除网络扩展的说明见[常见问题](https://intm.opcdrive.com/zh-CN/faq)。

## 隐私

流量历史、连接记录和防火墙规则在 Mac 本机处理和保存。使用 iNTM 无需注册 iNTM 账号，应用不提供流量历史或规则的云同步。

为识别域名及匹配规则，iNTM 会在本机有限解析 DNS 报文、TLS 服务器名称（SNI）和明文 HTTP Host 头。不解密 HTTPS，不保存或上传请求正文、网页内容或密码。

部分功能会使用外部服务，包括公网 IP 查询、GeoIP 位置补全与数据库更新、域名解析、公共后缀清单更新、Apple 地图和 App Store 购买验证。接受隐私政策后，定位及相关 DNS 查询可能发送必要的公网 IP 或域名。服务列表、请求元数据和同意范围详见[隐私政策](https://intm.opcdrive.com/zh-CN/privacy)。

## 帮助与反馈

| 需求 | 入口 |
| --- | --- |
| 首次授权、防火墙行为、地图位置或购买问题 | [常见问题](https://intm.opcdrive.com/zh-CN/faq) |
| 可复现的程序问题 | [报告问题](https://github.com/dcncy/iNTM/issues/new?template=bug_report.yml) |
| 功能或使用流程建议 | [提出建议](https://github.com/dcncy/iNTM/issues/new?template=feature_request.md) |
| 涉及个人信息或购买信息的支持 | [联系支持](https://intm.opcdrive.com/zh-CN/contact) |

Issues 内容公开。请提供 macOS 版本、iNTM 版本与构建号，以及复现步骤；上传截图或日志前，请隐去私密 IP、域名、文件路径和账户信息。

本仓库用于 iNTM 的公开产品介绍和问题反馈。Mac 应用为专有闭源软件，详见 [LICENSE](LICENSE)、[第三方组件许可](THIRD_PARTY_LICENSES.md)与[最终用户许可协议](https://intm.opcdrive.com/zh-CN/eula)。

Copyright © 2025–2026 iNTM. 保留所有权利。
