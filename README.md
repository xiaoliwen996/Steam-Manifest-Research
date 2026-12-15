# Steam Manifest Research

一个面向 Steam 应用、Depot、Manifest 与相关开源项目的**研究索引**。本仓库保存项目入口、用途说明、来源关系、维护状态观察与安全边界；不镜像第三方仓库中的游戏文件、Depot 解密密钥、访问令牌或其他访问凭证。

> **范围说明**：公开的 App/Depot 元数据、Manifest ID 与实际游戏内容/解密权限不是一回事。公开索引不授予游戏许可，也不意味着可以绕过 Steam 的授权或访问控制。

## 目录

- [Manifest 数据项目](catalog/manifest-databases.md)：ManifestHub 系列及相关社区数据仓库。
- [元数据与工具](catalog/metadata-and-tools.md)：SteamDB、SteamCMD API、AppID 列表与 DepotDownloader。
- [项目关系分析](research/repository-relationships.md)：不同仓库的关系、相似点与尚未证实之处。
- [安全与研究边界](research/security-and-scope.md)：客户端风险、账号安全、数据保存原则。
- [更新记录](history/CHANGELOG.md)：本索引的每次维护记录。
- [贡献说明](CONTRIBUTING.md)：如何补充与核验项目。

## 首批收录

| 项目 | 定位 | 本库中的处理 |
|---|---|---|
| [steamtools-games/ManifestHub3](https://github.com/steamtools-games/ManifestHub3) | 社区 Manifest 缓存，按 AppID 分支组织 | 核心观察对象 |
| [SSMG64/ManifestHub2](https://github.com/SSMG64/ManifestHub2) | 原 ManifestHub 数据库的 Fork | 历史/兼容性观察 |
| [SteamAutoCracks/ManifestHub](https://github.com/SteamAutoCracks/ManifestHub) | Steam Depot Manifest Cache | 单独记录，关系待核实 |
| [steamtoolsapp/ManifestHub](https://github.com/steamtoolsapp/ManifestHub) | 另一套 SteamTools 相关 Manifest 仓库 | 独立项目观察，不默认视为官方 |
| [SteamTools-Team/GameList](https://github.com/SteamTools-Team/GameList) | SteamTools 使用的游戏目录数据 | 元数据补充 |
| [bsinwhg/ManifestHubLua](https://github.com/bsinwhg/ManifestHubLua) | Lua 清单数据库备份 | 备份/上游关系待核实 |
| [SteamRE/DepotDownloader](https://github.com/SteamRE/DepotDownloader) | Steam Depot 下载工具 | 合法授权下载工具参考 |
| [jsnli/steamappidlist](https://github.com/jsnli/steamappidlist) | Steam AppID 列表，README 声明每日更新 | App 元数据来源 |

## 维护策略

- 每次核验记录日期、仓库地址、README 说明、默认分支和可观察到的维护迹象。
- 区分“仓库存在”“README 自述”“独立验证”三种证据等级。
- 不把项目自称的“官方”“安全”“已验证”等营销表述直接当作事实。
- 不复制访问令牌、Depot 解密密钥或游戏文件；只保留研究所需的项目元数据与链接。
- 后续更新通过 Git commit 追加，历史版本可回溯。

**首次整理日期：2026-12-15**
