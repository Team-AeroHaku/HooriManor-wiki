# 穗织庄园 2.50 中文游戏内百科（FlexModWiki 内容仓库）

本仓库为 **Hoori Manor Ver.CN 2.50**（Minecraft 1.21.1 / NeoForge）的独立游戏内百科内容源，配合 **FlexModWiki `0.1.0-alpha.14+`** 使用。服务端启动时自动拉取本仓库并向所有在线客户端增量分发，玩家端无需手工复制百科文件。

- **收录规模**：**14,904 篇条目**、**12,818 条配方**、**122 个模组**（共 27,725 个文件）
- **覆盖重点**：沉浸工程、拔刀剑：重锋、丛雨、机械动力及全系列附属（空气动力/实体动力/越野动力/蒸汽铁道/柴油动力/龙+等）、车万女仆与万法皆通、汤姆的简易存储、奇点迭代、穗织料理、农夫乐事、手作乐事、作物盛景、屠宰工艺、MrCrayfish 家具重制版、精妙背包、铁魔法、沉浸式飞机、简易镜子+、原版及回溯扩展等全部注册物品、方块与流体。

## 服务端接入配置

在服务端根目录创建或编辑 `config/flexwiki-github.toml`，将 `repository` 改为本仓库的 `用户名/仓库名`：

```toml
[github]
enabled = true
repository = "<你的GitHub用户名>/<你的仓库名>"
ref = "main"
directory = "wiki"
proxy = ""
```

- **代理支持**：如服务器访问 GitHub 需要代理，在 `proxy` 填入如 `"http://127.0.0.1:7890"` 或 `"socks5://127.0.0.1:7891"`，或在启动环境中设置 `FLEXWIKI_GITHUB_PROXY`。
- **私有仓库**：如将本仓库设为 Private，在服务端启动环境中设置环境变量 `FLEXWIKI_GITHUB_TOKEN`（需具备仓库 `Contents: Read-only` 权限）。
- **验证同步**：重启服务器后执行 `/flexwiki status` 查看已采用的提交哈希、条目总数与代理状态。

## 许可与署名

原创中文机制说明沿用 MIT 许可。《热空气燃烧室》的物品页和方块页保留了 MC 百科原文与署名，适用 CC BY-NC-SA 3.0。详见 [CONTENT-LICENSE.md](CONTENT-LICENSE.md)、[LICENSE-MIT.txt](LICENSE-MIT.txt) 与 [audit/licensed-quotes.json](audit/licensed-quotes.json)。
