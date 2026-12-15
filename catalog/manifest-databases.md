# Manifest 数据项目索引

首次核验：2026-12-15。仓库存在性与默认分支通过 GitHub 仓库元数据确认；项目功能主要依据各自 README 自述。README 自述不等于独立安全审计。

## 1. ManifestHub3 — steamtools-games

- 仓库：[steamtools-games/ManifestHub3](https://github.com/steamtools-games/ManifestHub3)
- 关联站点：[steamtools.games](https://steamtools.games/)
- 默认分支：`main`
- README 描述：社区维护的 Steam Manifest 缓存；每个 Steam AppID 使用独立 Git 分支，分支内包含 Lua 脚本和 key 文件；网站前端通过 GitHub API 读取对应分支。
- README 还说明 `archive/` 中的旧 JSON 文件属于历史快照，不再是网站当前读取路径。
- 观察结论：目前最值得作为 ManifestHub3 生态主观察对象；仓库体量与分支数量较大，克隆成本可能很高。优先查看 README、提交历史和项目说明，不建议为了“收藏”而完整克隆。
- 关系备注：项目 README 将其描述为原 ManifestHub 的保存镜像。该描述记录为项目自述，不代表对全部历史沿革的独立审计。

## 2. ManifestHub2 — SSMG64

- 仓库：[SSMG64/ManifestHub2](https://github.com/SSMG64/ManifestHub2)
- 默认分支：`main`
- README 描述：原 ManifestHub 数据库被删除后的完整 Fork；README 标注的数据更新时间为 2025-07-24，并提及通过外部 API 查询 Manifest。
- 观察结论：值得保留为历史兼容性与数据结构对照对象；README 中标注的更新时间较旧，不能仅凭仓库仍然公开就认定数据持续更新。
- 特别说明：社区其他项目提到的 `SSMGAlt/ManifestHub2` 与本条 `SSMG64/ManifestHub2` 是不同 owner 路径，不能混为同一个仓库。

## 3. SteamAutoCracks/ManifestHub

- 仓库：[SteamAutoCracks/ManifestHub](https://github.com/SteamAutoCracks/ManifestHub)
- 默认分支：`main`
- README 描述：Steam Depot Manifest Cache；README 同样标注 2025-07-24，并列出外部 Manifest API。
- 观察结论：内容说明与 ManifestHub2 有明显相似之处，但仓库体量、API 域名和仓库身份并不相同。当前没有足够证据证明它与 SSMG64/ManifestHub2 的维护关系或数据同步关系，因此独立登记，不标为镜像或上游。

## 4. steamtoolsapp/ManifestHub

- 仓库：[steamtoolsapp/ManifestHub](https://github.com/steamtoolsapp/ManifestHub)
- 关联站点（README 自述）：[steamtoolsapp.com](https://steamtoolsapp.com/)
- 默认分支：`main`
- README 描述：按 AppID 分支存储 Lua 与 key 文件，并由其网站读取；仓库 README 自称为相关平台的社区维护仓库。
- 观察结论：应视为另一套独立项目/生态入口。README 中的“Official”“Virus-Free”等措辞属于项目自述，未在本次整理中做独立验证；不据此认定其为 Valve 或 Steam 官方项目，也不据此判断客户端安全。

## 5. bsinwhg/ManifestHubLua

- 仓库：[bsinwhg/ManifestHubLua](https://github.com/bsinwhg/ManifestHubLua)
- 默认分支：`main`
- README 极简描述为清单库备份，并指向另一个同名仓库地址。
- 观察结论：作为 Lua 数据库备份线索保留。当前 README 信息不足以独立确认数据覆盖范围、更新频率、来源授权或与其他仓库的同步关系。

## 6. SteamTools-Team/GameList

- 仓库：[SteamTools-Team/GameList](https://github.com/SteamTools-Team/GameList)
- 默认分支：`main`
- README 描述：提供 SteamTools 使用的 `games.json` 游戏列表；文档提到可通过相关 Discord bot 生成或更新条目。
- 观察结论：更接近游戏目录/索引数据，而不是完整 Manifest 二进制文件库。适合作为 AppID 目录与项目生态补充，不应与 Manifest 存储仓库等同。

## 初步分类

| 分类 | 项目 |
|---|---|
| Manifest 缓存/分支型仓库 | ManifestHub3、steamtoolsapp/ManifestHub |
| 历史库/Fork/镜像线索 | SSMG64/ManifestHub2、SteamAutoCracks/ManifestHub |
| Lua 备份线索 | bsinwhg/ManifestHubLua |
| 游戏目录索引 | SteamTools-Team/GameList |

## 重要限制

本索引不保存、不分发任何 Depot 解密密钥、访问令牌、Lua 解锁脚本或游戏内容。项目页面中出现这些文件类型，仅用于识别项目用途与数据组织方式；本仓库不提供获取或使用它们的操作说明。

## 7. Steam-lua/ManifestHub（ManifestHub3 的 Fork）

- 仓库：[Steam-lua/ManifestHub](https://github.com/Steam-lua/ManifestHub)
- 默认分支：`main`
- GitHub 仓库页面标记其 Fork 自 [steamtools-games/ManifestHub3](https://github.com/steamtools-games/ManifestHub3)。
- 观察结论：这是确认存在的 ManifestHub3 Fork，值得作为分支/镜像关系观察对象；不能仅凭 Fork 关系推断其独立维护程度或数据更新频率。

