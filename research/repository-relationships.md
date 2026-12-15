# 仓库关系与生态结构

首次整理：2026-12-15。

## 1. 目前可以确认的结构

从各仓库 README 的自我描述与公开文件结构看，至少存在几条彼此独立或尚未证实关联的项目线：

- **steamtools-games 线**：ManifestHub3 ↔ steamtools.games。README 描述网站通过 GitHub API 读取 ManifestHub3 的 AppID 分支。
- **steamtoolsapp 线**：steamtoolsapp/ManifestHub ↔ steamtoolsapp.com。README 描述其网站读取该仓库的 AppID 分支。此项目自称“official”，本索引不将其解释为 Valve 官方。
- **旧 ManifestHub 数据线**：SSMG64/ManifestHub2 与 SteamAutoCracks/ManifestHub 都保留了相似的旧式 ManifestHub 说明，但目前没有足够证据确认两者是否同步、是否存在共同维护者或明确上下游关系。
- **SteamTools-Team 线**：GameList 提供游戏目录数据，与 Manifest 存储仓库的职责不同。
- **独立工具线**：SteamRE/DepotDownloader 是下载工具；SteamDB 与 SteamCMD API 是元数据观察/查询来源，并非 Manifest 密钥库。

## 2. 特别容易混淆的仓库名

### ManifestHub2 的 owner 不同

本次用户最初提供的是：

- [SSMG64/ManifestHub2](https://github.com/SSMG64/ManifestHub2)

另一个项目 README 中提到的是：

- [SSMGAlt/ManifestHub2](https://github.com/SSMGAlt/ManifestHub2)

两者 GitHub owner 不同，不能因为仓库名相同就认为它们是同一个仓库。后续如需纳入 SSMGAlt 版本，应单独核验其存在性、README、默认分支和维护状态。

### ManifestHub 不代表同一项目

以下仓库名称相似，但 owner 不同：

- [SteamAutoCracks/ManifestHub](https://github.com/SteamAutoCracks/ManifestHub)
- [steamtoolsapp/ManifestHub](https://github.com/steamtoolsapp/ManifestHub)
- [trionine/ManifestHub](https://github.com/trionine/ManifestHub)

其中 trionine/ManifestHub 是 Web 应用项目，README 列出了多个数据来源；它不应被误记为上述数据仓库的简单 Fork。它提及的上游/备用来源也应视为项目方声明，除非通过提交历史、代码或数据比对进一步验证。

## 3. 当前尚未证实的事项

- 各 ManifestHub 数据库是否共享相同数据源或同步脚本。
- 不同仓库中的条目是否完整一致，是否存在缺失、过期或错误数据。
- 各网站/客户端的实际运营主体、维护者身份与安全审计情况。
- 项目 README 所称的“官方”“已验证”“安全”等说法是否有独立证据支撑。
- 仓库是否有持续自动化更新，是否仅保留历史数据。

## 4. 后续核验方法

1. 比较 README、LICENSE、CONTRIBUTING 与 Actions 工作流。
2. 观察默认分支的最新提交时间、提交频率与维护者响应。
3. 对照仓库历史、Fork 网络与 Git remote 信息，谨慎判断上游关系。
4. 只比较公开的目录结构、文件名、提交元数据与非敏感元信息；不下载、转存或传播密钥、令牌及游戏内容。
5. 对第三方网站的功能与安全声明做独立验证，不直接照搬宣传文案。

## 结论

目前最稳妥的说法不是“ManifestHub3 是 ManifestHub2 的新版”，而是：**它们是不同 owner、不同组织路线下的 Steam Manifest 相关仓库；部分项目可能继承或保存了原始 ManifestHub 数据，但不能仅凭名称和 README 认定存在严格的版本升级关系。**

## 5. 已确认的 ManifestHub3 Fork

[Steam-lua/ManifestHub](https://github.com/Steam-lua/ManifestHub) 的 GitHub 仓库页面明确标记为 Fork 自 [steamtools-games/ManifestHub3](https://github.com/steamtools-games/ManifestHub3)。因此它应归入 ManifestHub3 的 Fork 网络，而不是另一个完全独立的 ManifestHub 数据源。其后续是否有独立提交、是否长期同步，仍需观察提交历史。

另一个需要谨慎处理的线索：trionine/ManifestHub 的 README 提及 `SSMGAlt/ManifestHub2`，但本次通过 GitHub 仓库查询未能确认该路径存在；它不应与已确认存在的 `SSMG64/ManifestHub2` 混为一谈。当前目录只收录已确认存在的 SSMG64 路径，并将 SSMGAlt 记为未验证引用。

