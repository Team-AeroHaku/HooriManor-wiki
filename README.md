# 穗织庄园 2.50 百科

AIGC 内容注意
穗织庄园 Ver.CN 2.50 中文游戏内百科的独立内容仓库，对应 Minecraft 1.21.1、NeoForge 21.1.267。

## 接入服务器

在服务器实例的 `config/flexwiki-github.toml` 中配置本仓库（如服务器访问 GitHub 需要代理，可在 `proxy` 项填写 HTTP 或 SOCKS5 代理地址，或设置环境变量 `FLEXWIKI_GITHUB_PROXY`）：

```toml
[github]
enabled = true
repository = "puranya/HooriManor-wiki-2.50-repo"
ref = "main"
directory = "wiki"
proxy = ""
```

重启服务器后，执行 `/flexwiki status` 查看已采用的仓库提交与代理状态。

## 许可与署名

原创机制说明与 14 张机制示意图沿用 MIT 许可。部分核心机制条目保留了 MC 百科（mcmod.cn）经核验的机制原文与编辑者署名（共 49 处），适用 CC BY-NC-SA 3.0。逐项出处见 [CONTENT-LICENSE.md](CONTENT-LICENSE.md)、[LICENSE-MIT.txt](LICENSE-MIT.txt) 和 [audit/licensed-quotes.json](audit/licensed-quotes.json)。
