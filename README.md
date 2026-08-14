# 针管笔速写 · 马克笔淡彩 · Ink Sketch & Marker Wash

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

一个给 AI 编程/agent 工具用的图像生成 skill：把任意照片变成**针管笔速写 + 局部马克笔淡彩的手绘原稿**——图生图完整保留原图主体结构与构图，钢笔线条为主导，仅局部薄涂淡彩、大面积白纸留白。

> 内容不动、只换媒介：原图还是那张图，只是每一件物体都变成了一根根钢笔线。

## 效果

（示例图见 `examples/`——街景、静物、人像三类示例。）

## 安装

**Kimi Code / Claude Code / Codex 等 agent 工具**：把本仓库的 `SKILL.md` 复制到你的 skills 目录（如 `~/.kimi-code/skills/ink-sketch-marker-wash/`），agent 会在你说"把这张照片做成速写风"时自动调用。

**任何生图工具（通义万相 / 即梦 / ChatGPT / Midjourney 等）**：不用安装，直接按下面的配方手写 prompt。

## 用法（30 秒版）

1. 选一张照片，判断画面复杂度：复杂场景 / 静物单一 / 想复刻随性草稿感
2. 定重绘强度：0.5 保留外形 / 0.65 笔触更明显（默认 0.55 起步）
3. 按模板拼 prompt：

**中文（通义万相 / 即梦 / LiblibAI / SD 国内）：**

正向：
```
图生图，完整保留原图主体结构、构图与物体位置，针管笔钢笔速写，随性灵动手绘轮廓线，线条粗细富有变化，带有自然飞白，线条可以不完全闭合；仅局部薄涂马克笔淡彩，大面积白纸留白，色彩淡雅克制，平涂色块，不晕染；速写写生手绘原稿质感，线条作为画面主体，弱化明暗阴影，白底素描纸，干净清爽，速写笔触自由松弛
```

反向：
```
照片质感，3D渲染，CG，厚涂油画，二次元动漫，大面积晕染水彩，高饱和浓烈色彩，厚重阴影，强烈光影，噪点肌理，模糊失真，额外新增物体，扭曲变形
```

**英文（Midjourney / Stable Diffusion 原版）：**

正向：
```
img2img, keep the original composition and object structure, fine liner pen ink sketch, free loose hand-drawn lines, variable line thickness, natural sketch dry brush strokes, partially unclosed outlines, light partial marker color wash, large white blank space on sketch paper, low saturation flat color blocks, line art is dominant, minimal shadow, hand drawn plein air sketch, clean white background
```

反向：
```
photograph, 3d render, CGI, oil painting, anime, heavy watercolor bleeding, vivid oversaturated colors, heavy dark shadows, dramatic lighting, noisy texture, blurry, distorted objects
```

完整规则（决策优先级、微调档、纠偏表、质量门）见 `SKILL.md`。

## 核心规则速览

- **内容不动**：完整保留原图主体结构、构图与物体位置，不新增、不扭曲
- **线条主导**：钢笔速写线条是画面主体，弱化明暗阴影（是速写，不是素描）
- **留白克制**：大面积白纸留白，淡彩只是局部点缀
- **平涂不晕染**：色块平涂、淡雅克制，不做水彩湿画
- **手绘松弛**：线条粗细有变化、自然飞白、可不完全闭合

## 重绘强度（关键实操参数）

- **0.5 左右**：最大限度保留物体外形（照片感更多，笔触较轻）
- **0.65 左右**：速写笔触更明显，风格化更强
- 默认 0.55 起步，不够手绘往上加

## 微调档（按画面复杂度选）

| 画面类型 | 追加微调词 |
|----------|-----------|
| 复杂场景（街景/建筑群/多人） | 线条疏密对比丰富 |
| 静物/单一物体 | 简洁概括轮廓，少量排线 |
| 想复刻随性凌乱氛围 | 穿插辅助速写结构线，随性草稿感 |

## 关联

本 skill 是 `surreal-pop-collage`（超现实波普拼贴）的**媒介转换变体**——那是「内容改造」（换背景+一个巨物），这是「媒介转换」（不改构图只换画风）。

## License

MIT
