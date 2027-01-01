# ah-douyin-clean-downloader




同一个 Codex Skill 下载单条抖音原视频、交付校对后的单条逐字稿与 SRT、归档博主公开作品并生成本地机器稿，也能把已有完整资料库按点赞排序批量改写成口播稿。




这是 [阿杭 Skills](https://github.com/ahang008/ah-skills) 旗下的独立仓库，当前功能版本为 **v0.6.0**。仅用于你自有或已获授权的公开内容。




## 按请求选择流程




| 你发给 Codex 的内容 | 默认行为与结果 |
| --- | --- |
| 单条官方视频链接或完整分享口令 | 下载平台播放源原视频，保留原始音视频，不转码。 |
| 单条链接，并说明“提取逐字稿” | 本地识别，再完成整篇语义校对；最终只保留校对后的 Markdown 和原时间码 SRT，清理受控过程文件。 |
| 博主主页、分享名片，或“全部作品/整号下载转写” | 官方网页 SDK 验证公开目录并采集可用指标，保存原片与机器 Markdown/SRT/识别证据；逐条补采发布文案、井号标签和选定封面文字，生成指标表与索引，可续跑。 |
| 已有完整资料库，并要求“全部洗稿/批量改写” | 按点赞稳定排序，准备写作分片；Codex 逐篇重建正文，再另存口播稿、来源与开头时间映射，生成动态 N 篇索引、合集和核对清单。 |




原视频来自平台播放源，不能擦除作者上传前已烧录的 Logo、字幕或贴片。批量机器稿未经逐篇人工听音校对；语义校对和改写使用额外模型用量，另存成品，保留原片、原稿和 SRT。




## 直接交给 Codex 安装




把下面这句话发给 Codex：




```text
安装这个 Skill：https://github.com/ahang008/ah-douyin-clean-downloader
```


合作推广：受众是跨境出海、独立开发者、AI视频爱好者。产品推广、模型测评。相关产品如需推广，可以和我联系。微信 Zephyr136。邮箱 a1165094791@gmail.com。X：https://x.com/Astronaut_1216

---

## About the Author

Built by **AHANG** ([ahang.ai](https://ahang.ai) | X: [@Astronaut_1216](https://x.com/Astronaut_1216)) — former AI Product Manager & B2B AI Product Line Lead.

- **AI Product GTM & Developer Marketing Playbook (Chinese-Speaking X):** [ahang.ai/en/brand/gtm](https://ahang.ai/en/brand/gtm)
- **2026 Open Benchmark Dataset (65 Self-Compiled Public AI Campaigns on X):** [ahang.ai/en/brand/report](https://ahang.ai/en/brand/report) | [JSON API](https://ahang.ai/api/cases.json)
