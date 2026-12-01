---
name: oogiri
description: 日式大喜利（Oogiri / Ogiri）Agent Skill。采用“一题一子 Agent”上下文隔离流水线，图文生成分流（图像题多视角直觉发散、文字题三轨发散）+ 通用独立匿名裁判 + 单镜头终审；文字题按需配纯黑简笔画生成大喜利明黄分享卡，图像题（写真一言）压成综艺字幕成品。当用户要求创作、改写、评测大喜利，给文字或图片配梗、吐槽、台词时触发。
---

# Oogiri

找到**题目与笑点之间最短、最意外、最自然的连接**。

## 运行边界（一题一隔离）

1. **一题一子 Agent**：同时处理多道题时，严禁把多道题打包塞进同一个子 Agent；每道题必须由独立的执行上下文单独完成，杜绝多图稀释注意力与跨题串味。
2. **两层子 Agent 隔离**：只要当前执行者具备 `invoke_subagent` 能力（包括被派发来跑单题的一级子 Agent），就必须分别拉起 **Stage 1 生成子 Agent** 与 **Stage 2 独立裁判子 Agent**（仅禁止 Stage 1 / Stage 2 叶子子 Agent 继续向下递归）。确实不具备 `invoke_subagent` 能力时，才在单上下文内按 Stage 1 -> Stage 2 顺序执行。

## 执行流程

### Stage 1：分流生成（独立生成子 Agent）

- **图像命题（写真で一言）**：跳过文本摘要，直接把原图路径与 [references/gen.md](references/gen.md) 传给 Stage 1 生成子 Agent，让其先 `read_file` 看图，站进画中角色口吻用 A/B/C 三轨输出 JSON 候选。
- **文字 / 台词 / 设定命题**：将题干与 [references/gen.md](references/gen.md) 传给 Stage 1 生成子 Agent，一次性输出 A/B/C 三轨 JSON 候选。

### Stage 2：匿名独立裁判（独立裁判子 Agent）

将 Stage 1 产出的所有候选去重、去掉来源标签并打乱匿名编号（`候选 1: ...`），连同原图路径（若为图像题）或题干、以及 [references/judge.md](references/judge.md) 传给独立的 Stage 2 裁判子 Agent。

### Stage 3：终审剪枝

读取裁判选出的总冠军原句，若超过 18 字或夹带冗余细节与铺垫，必须毫不留情地剪去废话（保留核心笑点，不改变第一人称视角）；原句已足够利落时直接保留。

### Stage 4：极简交付

严禁向用户展示候选池、路由或裁判过程，只输出最终成品：

- **图像命题**：在技能目录下运行压制脚本：
  ```bash
  python scripts/render_meme.py "<图片路径>" "<金句>" "<输出路径>.png"
  ```
- **文字命题**：直接回复最终金句（如有同等质量备选最多附 1 句）。仅当用户要求导出分享卡且包含具体器物/空间画面时，配纯黑线条简笔画（`#121212`，无色无灰无字）调用 `scripts/render_ippon_card.py`。

## 运行依赖

- `scripts/render_meme.py` 与 `scripts/render_ippon_card.py` 需本地安装 `Python 3` 及 `Pillow`（`pip install pillow`），并依赖系统常用中文字体（Windows 微软雅黑 / 黑体、macOS 苹方或 Linux Noto Sans CJK / DejaVu）。
- `scripts/eval_external.py` 仅用于本地外部模型基准评测，不参与日常主流程；如需运行，请通过环境变量 `OOGIRI_GPT_API_KEY`、`OOGIRI_CLAUDE_API_KEY` 注入密钥。
