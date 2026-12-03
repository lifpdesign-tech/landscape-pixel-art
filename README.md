# Landscape Pixel Art · 风景像素图

一个用来制作像素风景海报的 Codex 技能。输入一句场景描述，或上传一张照片，内置 ImageGen 会生成一张默认 3∶4 的竖版 PNG。上半幅是写实场景，下半幅是在暖白底上重画的同场景像素插画。

## 效果示例

| 海边咖啡店 | 赛博朋克酒吧 |
| :---: | :---: |
| [<img src="examples/seaside-coffee.png" width="300" alt="海边咖啡店 Seaside Coffee">](examples/seaside-coffee.png) | [<img src="examples/cyberpunk-bar-after-hours.png" width="300" alt="赛博朋克酒吧 After Hours">](examples/cyberpunk-bar-after-hours.png) |

| 水畔乡居与风车 | 雪山晨光 |
| :---: | :---: |
| [<img src="assets/03-quiet-waters.png" width="300" alt="水畔乡居与风车 Quiet Waters">](assets/03-quiet-waters.png) | [<img src="assets/02-alpine-light.png" width="300" alt="雪山晨光 Alpine Light">](assets/02-alpine-light.png) |

## 开始使用

下载或克隆此仓库，把技能文件夹放到 `~/.codex/skills/landscape-pixel-art/`，确保 `SKILL.md` 在该目录下，并保留 `assets/` 和 `agents/`。

在 Codex 对话中任选一种方式。

- **文字生成**：输入 `$landscape-pixel-art 晨雾中的湖边木屋，湖面有倒影。`
- **照片生成**：上传照片，再输入 `$landscape-pixel-art`。可以补充要保留的招牌、门窗等细节。

底部标题可自定义，也可留空。
