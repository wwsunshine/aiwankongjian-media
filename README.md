# 爱玩空间 · 游戏 ROM 与资源媒体仓库

本仓库为 **https://wwsunshine.github.io/**（爱玩空间静态复刻站）使用的游戏 ROM / 运行时资源托管仓库，目录结构与站点前端请求路径一一对应：

- `data/games/fc/`、`data/games/gba/`、`data/games/arcade/`、`data/games/dos/`、`data/games/flash/`：各平台 ROM / 游戏包（约 921 个文件，4.1GB）。
- 站点通过 `https://raw.githubusercontent.com/wwsunshine/aiwankongjian-media/main/<path>` 加载，并在 jsDelivr / fastly / gitmirror / ghfast / gh-proxy 等镜像间自动回退。
- 单个文件均小于 100MB（最大 神雕侠侣.zip 92.6MB）；大于 19MB 的 43 个文件已列入站点 `window.__AW_BIG_FILES__`，跳过 jsDelivr 主域。

## 缺失文件（原站本身 403 / 超出限制）

`大宋英豪岳飞传.zip`（467.8MB，超 GitHub 100MB 单文件上限）；`gba/我们的太阳.gba`、`gba/火焰纹章-封印之剑.gba`、`gba/699543189584871424.gba`、`fc/697695277259161600.nes`、`fc/701293461034237952.nes`、`flash/701262192795713536.swf`、`arcade/inthunt.zip`、`arcade/doubledr.zip`、`flash/game_1762499226100.swf`（原站 403/404）。

## 版权说明

ROM 与游戏素材版权归各自权利人所有，本仓库仅用于静态站技术研究与学习交流，请勿用于商业用途；如有侵权请联系删除。
