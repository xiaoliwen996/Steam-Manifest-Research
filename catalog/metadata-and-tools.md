# Steam 元数据与工具索引

首次核验：2026-12-15。

这些项目并非都属于“Manifest 解锁库”。它们分别承担应用目录、Steam 元数据查询、历史追踪或在授权范围内下载 Depot 的功能。

## 1. SteamDB

- 网站：[https://steamdb.info/](https://steamdb.info/)
- FAQ：[SteamDB FAQ](https://steamdb.info/faq/)
- 定位：Steam 应用、Package、Depot、Build 等信息与变更历史的观察平台。
- 关键边界：SteamDB FAQ 明确说明其为信息展示平台，不提供游戏下载；获取 Depot Manifest 仍需要账户拥有相应内容。SteamDB 也明确限制未经许可的自动抓取。
- 推荐用途：人工查阅 App、Package、Depot、Build 的公开信息与更新历史；不要把 SteamDB 当作公开下载授权或官方 API。

## 2. SteamCMD API

- 网站：[https://www.steamcmd.net/](https://www.steamcmd.net/)
- FAQ：[SteamCMD API FAQ](https://www.steamcmd.net/)
- 定位：提供可程序化查询的 Steam 应用信息接口。站点说明其数据通过 SteamCMD 获取，并提供开源组件入口。
- 推荐用途：研究应用元数据、查询接口可用性与项目依赖关系。
- 注意：第三方 API 的可用性、速率限制与数据完整性可能变化；关键数据应与 Steam 官方接口交叉核对。

## 3. jsnli/steamappidlist

- 仓库：[jsnli/steamappidlist](https://github.com/jsnli/steamappidlist)
- 默认分支：`master`
- README 描述：通过 Steam Store API 获取 AppID 列表，按类别保存；GitHub Actions 每日运行并提交更新。
- 推荐用途：AppID 名称目录、分类列表、自动更新流程的参考。
- 注意：每日更新是 README 自述；维护时应查看 Actions 最近运行状态与最近提交，而不是只看文档。

## 4. SteamRE/DepotDownloader

- 仓库：[SteamRE/DepotDownloader](https://github.com/SteamRE/DepotDownloader)
- 默认分支：`master`
- 定位：基于 SteamKit2 的命令行 Steam Depot 下载工具，支持 App、Depot、Manifest 等参数。
- 推荐用途：在拥有相应 Steam 内容访问权限的前提下，备份或下载可访问的 Depot；也可作为 SteamKit 生态的技术参考。
- 授权边界：工具本身不授予游戏许可。受限内容需要相应账户权限；不要将它理解为绕过授权的工具。

## 5. Steam 官方资料

- Steamworks 文档：[Steamworks Documentation](https://partner.steamgames.com/doc/home)
- Steam API 文档：[ISteamApps / Steamworks API](https://partner.steamgames.com/doc/api)
- 推荐用途：核对 App、Depot、Build、Manifest 等概念与官方接口行为。出现争议时优先以 Valve 官方文档及实际授权结果为准。

## 使用建议

- AppID 目录：优先使用 Steam 官方接口或有明确自动更新机制的目录项目。
- 应用/Depot 变更历史：人工查阅 SteamDB。
- 最新公开应用元数据：可交叉参考 SteamCMD API。
- 授权下载与备份：使用 Steam 官方客户端或 DepotDownloader，并遵守账户权限与内容许可。
