# 大冰的小屋音乐热点工作台

**标签：大冰的小屋** · 音乐热点 · 短视频选题

给音乐和短视频创作者的 Agent Skill。把热门歌曲、飙升 BGM、跨平台话题和可复拍视频整理成一份可按日期切换的 HTML 日报。每条线索可追溯到原帖或榜单，页面展示采集时间与核验状态。

## 怎么用

- **Codex**　下载并解压安装包，将其中的 `music-hotspot-workbench` 文件夹放到 `~/.agents/skills/`，然后在新会话里输入 `$music-hotspot-workbench 跑一份今天的音乐热点日报`。[下载 Codex 安装包](./music-hotspot-workbench-codex.zip?raw=true)
- **WorkBuddy**　在「专家 · 技能 · 连接器」打开「技能 → 添加技能 → 上传技能」，选择安装包。在对话里选中该 Skill，说「跑一份今天的音乐热点日报，放在当前目录」。[下载 WorkBuddy 安装包](./music-hotspot-workbench-workbuddy.zip?raw=true)

生成的 `热点监控工作台.html` 可以直接用浏览器打开。以后在同一个目录继续跑，就能按日期查看之前的日报。

## 运行条件

需要 Python 3.9 或更新版本和网络。部分平台的原帖、试听或互动数据需要使用者已有的平台访问权限。榜单记录与原帖互动分开显示，缺失数据会标明核验状态。日报和历史归档保存在使用者指定的目录。

[打开工作台演示](https://summer-hotspot-workbench.hillydhole6.chatgpt.site/)
