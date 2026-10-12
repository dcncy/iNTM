<div align="center">

# iNTM

**网络流量监控与应用防火墙 · 为 macOS 打造**

[![最新版本](https://img.shields.io/badge/版本-2.6.0-blue.svg)](https://apps.apple.com/app/intm/id6758553441)
[![macOS](https://img.shields.io/badge/macOS-15.0+-orange.svg)](https://www.apple.com/cn/macos)

[前往 App Store 下载](https://apps.apple.com/app/intm/id6758553441) · [官方网站](https://intm.opcdrive.com/)

简体中文 | [English](README.md)

</div>

## 核心功能

### 📊 实时流量监控

- **系统级流量统计**：在仪表盘查看 Mac 当前的上传、下载速度与累计流量。
- **应用级别分析**：查看各应用的实时上传、下载速度及流量用量，了解哪些应用正在使用网络。
- **菜单栏实时显示**：在使用其他应用时，也能通过菜单栏查看当前上传与下载速度。
- **历史数据追踪**：按时间范围查看系统与应用的历史流量，对比不同时间段的用量变化。
- **智能缓存优化**：采用 LRU 缓存复用 DNS 与 GeoIP 查询结果，减少重复解析。

### 🔍 连接详情

- **实时连接列表**：按应用查看活跃网络连接，了解应用正在与哪些远端地址通信。
- **进程识别**：识别每条连接对应的应用程序，追踪网络活动的来源。
- **域名解析**：通过反向 DNS 查询，在 IP 地址旁显示可解析的域名。
- **详细连接信息**：查看连接协议、本地与远端地址及端口，以及各连接的上传、下载流量。

### 🛡️ 防火墙规则

- **应用级防火墙**：基于应用、域名、IP 地址和端口设置规则，允许或阻止连接。
- **规则分组管理**：将规则组织到不同分组，启用或停用分组，并通过分组与规则优先级控制匹配顺序。
- **实时规则判断**：由网络扩展根据已启用的规则评估新连接，执行允许或阻止操作。

### 📈 流量统计分析

- **本地数据存储**：基于 GRDB 与 SQLite，在本机保存流量统计和连接记录，便于后续查看。
- **智能数据聚合**：按应用和时间范围聚合统计数据，对比不同时间段的网络用量。
- **可视化图表**：通过图表和应用统计查看流量趋势与用量分布。
- **备份与恢复**：将本机数据导出为 ZIP 备份文件，并支持从备份恢复数据。

### 🌍 连接地图与 GeoIP

- **应用连接地图**：在地图中查看应用远端 IP 对应的地理位置，了解连接的地域分布。
- **离线国家与 ASN 查询**：内置 DB-IP Country Lite 与 ASN Lite 数据库，在本机查询国家、自治系统与组织信息。
- **可选城市数据库**：下载 DB-IP City Lite，为地图与连接详情补充离线城市、地区和坐标查询。
- **优先本地查询**：优先使用本机 GeoIP 数据，信息不足时按需通过在线查询补齐。
- **窗口尺寸控制**：从地图视图直接最大化或还原主窗口，调整查看连接地图的空间。

### 🎨 原生 macOS 体验

- **SwiftUI 原生界面**：使用 SwiftUI 构建界面，采用熟悉的 macOS 窗口与控件。
- **菜单栏集成**：从菜单栏快速打开监控面板，并可隐藏 Dock 图标，通过菜单栏使用应用。
- **深色模式支持**：适配系统的浅色与深色外观。
- **系统级监控架构**：基于 Apple NetworkExtension 框架实现流量监控与防火墙规则判断。
- **数据处理优化**：复用缓存结果与聚合统计，减少重复查询和数据处理。

## 界面预览

<table>
  <tr>
    <td colspan="2" align="center"><b>仪表盘与菜单栏</b></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/zh-CN/dashboard-01.png" alt="网络仪表盘"></td>
    <td width="50%"><img src="screenshots/zh-CN/bar-01.png" alt="菜单栏监控面板"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>历史流量与连接统计</b></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/zh-CN/traffic-01.png" alt="按应用和时间查看流量统计"></td>
    <td width="50%"><img src="screenshots/zh-CN/traffic-02.png" alt="应用连接流量统计"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>应用防火墙与连接地图</b></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/zh-CN/firewall-01.png" alt="应用防火墙与连接列表"></td>
    <td width="50%"><img src="screenshots/zh-CN/firewall-02.png" alt="应用远端连接地图"></td>
  </tr>
</table>

## 下载与安装

需要 **macOS 15.0 或更高版本**。

1. 从 App Store 安装 iNTM 并启动应用。
2. 按照首次启动引导安装网络扩展。
3. 如系统要求，打开**系统设置 → 通用 → 登录项与扩展 → 扩展 → 网络扩展**，启用 **iNTM Network Extension**。
4. 当系统请求网络过滤权限时，选择“允许”。

## 试用与付费

使用核心功能需要有效的自动续订订阅或永久买断。符合资格的订阅可享 **7 天免费试用**。价格、试用资格与续订条款以 App Store 购买确认页面为准；可在 App Store 账户设置中管理或取消订阅。

## 隐私

流量统计与连接记录在你的 Mac 上处理并保存。连通性检查、公网 IP 查询、GeoIP、数据库下载和安全 DNS 等功能可能访问外部服务。解析请求仅包含必要的 IP、域名或 DNS 查询信息，不会上传数据包内容、密码或访问内容。

[隐私政策](https://intm.opcdrive.com/privacy) · [使用条款](https://intm.opcdrive.com/eula)

## 反馈

通过 [GitHub Issues](https://github.com/dcncy/iNTM/issues) 报告问题或提出功能建议。请提供 macOS 与 iNTM 版本及复现步骤，并隐去截图和日志中的敏感信息。

## 许可

iNTM 为专有闭源软件。详见 [LICENSE](LICENSE) 和[第三方组件许可](THIRD_PARTY_LICENSES.md)。

Copyright © 2025-2026 iNTM. 保留所有权利。
