# 鸡尾酒类设计 skill

`$cocktail-poster` 是一个用于 Codex 的生图技能。它用暗调暖光的酒吧摄影风格生成或编辑鸡尾酒单杯图、酒单主视觉和海报，适合制作菜单单品图和酒款宣传图。

## 能做什么

- 根据酒款表现杯型、酒液颜色和装饰，用杯缘高光、接触阴影和台面反射体现玻璃质感。
- 用果皮回卷、签子斜挑或杯壁走势引导视线，为酒名和副标题留出清晰的排版空间。
- 默认生成无字竖版。可以指定横竖比例、留白位置、标题文案和副标题，也可以上传现有图片，请 Codex 按同一套规则修改。

## 安装与使用

1. 在 GitHub 仓库页面选择 **Code → Download ZIP**，解压后将包含 `SKILL.md` 的目录重命名为 `cocktail-poster`。
2. 将目录放到 `~/.codex/skills/cocktail-poster`，确保入口文件是 `~/.codex/skills/cocktail-poster/SKILL.md`。也可将目录放到单个项目的 `.agents/skills/cocktail-poster` 下。
3. 在 Codex 对话中输入 `$cocktail-poster`，给出酒名和用途。若技能未出现在列表里，重启 Codex。生成或编辑成图需要当前会话具备可用的图像工具。

可以直接复制这条提示词，再换成你的酒款和文案。

> $cocktail-poster 给 Sidecar（边车）做一张竖版酒单图。用浅碟高脚杯、琥珀色酒液和卷起的橙皮。背景用近黑棕色，左后方打暖光，保留木台倒影。右上留出排版空间，主标题写「边车」，副标题写「sidecar」。

想先要无字底图，可以追加「只出图，保留右上方的字位」。编辑现有图片时，附上原图并说明要保留的部分和需要调整的细节。

## 效果示例

两张图均为 Sidecar 酒单的成图示例，展示同一酒款的两种构图与排版。

| 暖光酒单版 | 竖排酒名版 |
| --- | --- |
| ![琥珀色边车鸡尾酒配卷橙皮，右上方为酒名](examples/sidecar-menu.png) | ![琥珀色边车鸡尾酒单杯图，杯右侧为竖排酒名](examples/sidecar-vertical.png) |
| 橙皮从杯口向左卷起，右上保留标题区，木台承接杯脚倒影。 | 细长杯脚带出纵向构图，酒名沿杯身右侧竖排。 |

## 文件

- [SKILL.md](SKILL.md) 包含可直接调用的技能说明、风格规则和成图检查表。
- [warm-bar-style.md](warm-bar-style.md) 记录四张参考图的风格拆解。
- [agents/openai.yaml](agents/openai.yaml) 配置 Codex 中显示的技能名称。
