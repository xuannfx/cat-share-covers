<div align="center">

# Cat Share Covers

**校园猫谱 · 微信小程序分享封面设计 Skill**

[![CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](LICENSE)

<a href="sample/png/genealogy.png"><img src="sample/png/genealogy.png" alt="校园猫谱，三只猫一起举起图鉴" width="31%"></a>
<a href="sample/png/recognize.png"><img src="sample/png/recognize.png" alt="拍照识猫，长毛猫出现在取景框里" width="31%"></a>
<a href="sample/png/map.png"><img src="sample/png/map.png" alt="喵地图，沿着爪印寻找校园猫咪" width="31%"></a>

[全部封面](#全部封面) · [安装](#安装) · [用法](#用法) · [素材下载](#素材下载)

</div>

这套分享封面基于 [中大猫谱（笃行猫谱）](https://github.com/sysucats/zhongdamaopu) 的页面与功能设计。感谢原项目团队和社区贡献者。

这里有 13 张可以直接使用的封面，也有一套让 AI 助手创作新场景的设计方法。你可以换上自己学校的猫、校树或建筑，也可以为新的功能、节日和校园活动从头构图。

## 安装

把下面这句话发给 Codex。

> 请从 https://github.com/xuannfx/cat-share-covers 安装仓库内的 `cat-share-covers` 技能。

也可以下载仓库，将包含 [SKILL.md](cat-share-covers/SKILL.md) 的整个 `cat-share-covers/` 子目录复制到 `~/.agents/skills/`。在新会话中用 `$cat-share-covers` 调用。若技能没有出现，重启 Codex 后再试。详见 [Codex 技能安装说明](https://developers.openai.com/codex/skills/)。

只想用现成图片，可以直接[选择分享图](#素材下载)。原创和位图修改需要助手能读取本地参考图并调用 ImageGen。

## 用法

**自由创作一张首页图**

> 使用 $cat-share-covers，为我们学校的校园猫谱设计一张首页分享图。附件是校门和两只常驻猫的照片，保留它们的花色，其他自由发挥。

**让已有页面换个场景**

> 使用 $cat-share-covers，重新画一张「喵地图」。从猫咪的视角看校园，让一串爪印带着我们走到湖边。保留系列画风，构图可以完全改变。

**为新活动设计封面**

> 使用 $cat-share-covers，给毕业季活动画一张「毕业合影」。戴学士帽的三花猫正在调相机，后排的橘猫还没睡醒。先给我看一张原画。

**在原画定稿后追加 SVG**

> 请把刚才确认的原画做成可编辑 SVG，分开标题、猫咪和道具。保留原始 PNG，提供同尺寸的原画与 SVG 渲染对比图。

## 创作流程

1. 选取高清原画作为风格参考，依据页面功能安排猫咪的动作、道具和视角。
2. 用 ImageGen 生成高清插画，在原尺寸和约 300 像素宽的缩略图下检查标题、表情、爪子和遮挡关系。
3. 保留高清原画，导出横向 5∶4 的 **1000 × 800 PNG**，用于小程序分享。
4. 如需 SVG，再按定稿分色、拟合轮廓、修整细节并与原画对照。渐变、细线和共用轮廓可能有差异。

## 推荐模型

| 任务 | 推荐模型或工具 | 思考程度 |
| --- | --- | --- |
| 创意构思与场景设计 | Sol 6.2 或 Astra 6.3 | 高 |
| 高清原画生成与局部重绘 | ImageGen | — |
| SVG 矢量化与细节修复 | Astra 6.3 | 高 |

以上配置来自本项目的制作经验，仅供参考。也可以选用其他具备相应能力的模型。

## 全部封面

点击下方图片查看原画总览。各页面的分享图、高清原画和矢量稿可分别下载。

[![校园猫谱系列 13 张通用封面总览](cat-share-covers/assets/preview.png)](cat-share-covers/assets/preview.png)

## 素材下载

小程序可直接使用[分享 PNG](sample/png)。创作新封面时，参考[高清原画](cat-share-covers/assets/references/png)。如需修改标题、配色或图层，下载[可编辑 SVG](cat-share-covers/assets/references/svg)。

| 页面 | 分享 PNG · 1000 × 800 | 原画 PNG · 1402 × 1122 | 可编辑 SVG |
| --- | --- | --- | --- |
| 校园猫谱 | [分享图](sample/png/genealogy.png) | [原画](cat-share-covers/assets/references/png/genealogy.png) | [矢量稿](cat-share-covers/assets/references/svg/genealogy.svg) |
| 拍照识猫 | [分享图](sample/png/recognize.png) | [原画](cat-share-covers/assets/references/png/recognize.png) | [矢量稿](cat-share-covers/assets/references/svg/recognize.svg) |
| 喵地图 | [分享图](sample/png/map.png) | [原画](cat-share-covers/assets/references/png/map.png) | [矢量稿](cat-share-covers/assets/references/svg/map.svg) |
| 喵友圈 | [分享图](sample/png/followFeed.png) | [原画](cat-share-covers/assets/references/png/followFeed.png) | [矢量稿](cat-share-covers/assets/references/svg/followFeed.svg) |
| 猫乐园 | [分享图](sample/png/joy.png) | [原画](cat-share-covers/assets/references/png/joy.png) | [矢量稿](cat-share-covers/assets/references/svg/joy.svg) |
| 徽章口袋 | [分享图](sample/png/badge.png) | [原画](cat-share-covers/assets/references/png/badge.png) | [矢量稿](cat-share-covers/assets/references/svg/badge.svg) |
| 我的成就 | [分享图](sample/png/myAchievement.png) | [原画](cat-share-covers/assets/references/png/myAchievement.png) | [矢量稿](cat-share-covers/assets/references/svg/myAchievement.svg) |
| 榜单 | [分享图](sample/png/leaderboard.png) | [原画](cat-share-covers/assets/references/png/leaderboard.png) | [矢量稿](cat-share-covers/assets/references/svg/leaderboard.svg) |
| 数据看板 | [分享图](sample/png/dashboard.png) | [原画](cat-share-covers/assets/references/png/dashboard.png) | [矢量稿](cat-share-covers/assets/references/svg/dashboard.svg) |
| 猫咪科普 | [分享图](sample/png/science.png) | [原画](cat-share-covers/assets/references/png/science.png) | [矢量稿](cat-share-covers/assets/references/svg/science.svg) |
| 公告 | [分享图](sample/png/news.png) | [原画](cat-share-covers/assets/references/png/news.png) | [矢量稿](cat-share-covers/assets/references/svg/news.svg) |
| 投喂罐头 | [分享图](sample/png/reward.png) | [原画](cat-share-covers/assets/references/png/reward.png) | [矢量稿](cat-share-covers/assets/references/svg/reward.svg) |
| 成为特邀用户 | [分享图](sample/png/inviteUser.png) | [原画](cat-share-covers/assets/references/png/inviteUser.png) | [矢量稿](cat-share-covers/assets/references/svg/inviteUser.svg) |

## 目录

```text
cat-share-covers/          安装时复制这个目录
├── SKILL.md               创作流程、画风规范、模型建议与交付检查
├── agents/openai.yaml     显示名称与调用提示
└── assets/
    ├── preview.png        原画总览
    └── references/
        ├── png/           13 张高清原画
        └── svg/           13 份可编辑矢量稿
sample/
├── png/                   13 张通用分享图（1000 × 800）
└── hnu/                   湖南大学首页定制示例
```

## 许可

本仓库采用 [CC BY-NC 4.0](LICENSE)。转载或改编时请署名、附上[许可链接](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)，并注明所做的修改。商业授权请通过 [Issue](https://github.com/xuannfx/cat-share-covers/issues) 联系。
