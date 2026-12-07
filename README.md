# 穗织庄园百科（HooriManor-wiki）

**Hoori Manor Ver.CN 2.50**（Minecraft 1.21.1 / NeoForge 21.1.267）的官方中文游戏内百科内容仓库，由 **Team-AeroHaku** 统一维护，配合 **FlexModWiki `0.1.0-alpha.14+`** 自动拉取并向在线客户端增量分发。

- **当前版本收录**：**14,959 篇条目**、**12,853 条配方**、**123 个模组**（共 27,814 个文件）
- **历史归档**：原穗织庄园 2.5 基线保留在标签 `v2.5-legacy`（`a57dac0`），本次合并整合了 2.50 全量重写及 `foxdream`（车万女仆：狐梦伴岁）等全部更新内容。

## 服务端接入配置

在服务端根目录放置 `config/flexwiki-github.toml`：

```toml
[github]
enabled = true
repository = "Team-AeroHaku/HooriManor-wiki"
ref = "main"
directory = "wiki"
proxy = ""
```

- **代理支持**：如服务器访问 GitHub 需要代理，在 `proxy` 项填写如 `"http://127.0.0.1:7890"` 或 `"socks5://127.0.0.1:7891"`，或在服务端启动环境中设置 `FLEXWIKI_GITHUB_PROXY`。
- **私有仓库**：如需设为私有，在服务端启动环境设置 `FLEXWIKI_GITHUB_TOKEN`。
- **验证同步**：重启服务器后执行 `/flexwiki status` 查看当前提交哈希、条目总数与代理状态。

## 许可与署名

原创中文机制说明沿用 MIT 许可。《热空气燃烧室》的物品页和方块页保留了 MC 百科原文与署名，适用 CC BY-NC-SA 3.0。详见 [CONTENT-LICENSE.md](CONTENT-LICENSE.md)、[LICENSE-MIT.txt](LICENSE-MIT.txt) 与 [audit/licensed-quotes.json](audit/licensed-quotes.json)。
