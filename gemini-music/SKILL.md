---
name: gemini-music
description: |
  用 Gemini 网页（用户的 Pro 会员额度）生成音乐：Playwright 脚本驱动专用 Chrome，选“制作音乐”，
  可设时长（短版≈1 分钟／标准）、人声（纯音乐／开启人声）、流派，取回 MP3（192 kbps），Agent 只读一行 JSON，省 Token。
  触发词：生成音乐、做一段配乐、做 BGM、背景音乐、作曲、Gemini 生音乐、来段纯音乐。
  不用于：生图（gemini-image）、生视频（gemini-video）、听懂音频内容（gemini-media-understand）。
---

# Gemini 网页生音乐

脚本是本 skill 自带的 `scripts/gemini_web.py`（和 gemini-image、gemini-video、gemini-music 里的完全相同，单独安装也能用）。浏览器、登录、排队锁和排错见 [references/浏览器与排错.md](references/浏览器与排错.md)；第一次运行先跑 `--check`。

## 命令

```bash
S=~/.claude/skills/gemini-music/scripts/gemini_web.py
PYTHONIOENCODING=utf-8 python $S --mode music \
  --prompt "创作一段舒缓的电子氛围纯音乐，适合作为科普视频的背景音乐" \
  --opt 时长=短版 --opt 人声=纯音乐 [--opt 流派=电影配乐] \
  --out <目录> --name bgm_候选1
```

- 一首大约 1–4 分钟，用 `run_in_background` 跑，或者前台 timeout 给 590000 ms。
- `--opt` 的取值以菜单原文为准。时长：`短版`、`标准`；人声：`纯音乐`、`开启人声`、`自定义`；流派：`流行`、`嘻哈与说唱`、`摇滚`、`韩国流行音乐`、`拉丁`、`电子`、`R&B`、`乡村`、`非洲节拍`、`雷鬼`、`爵士与布鲁斯`、`古典`、`民谣`、`低保真`、`原声`、`电影配乐`、`氛围音乐`。值写错了，脚本会列出可选项。
- 输出 `…_1.mp3`。下载菜单选的是“纯音频 MP3 音轨”；只拿到 mp4（带封面的视频版）时，脚本会用 ffmpeg 抽成 MP3，原 mp4 保留。
- 提示词要写成“创作一段……音乐”这种明确的动作句。只写“轻快的钢琴背景音乐”这类名词短语时，模型有时会回“我只是语言模型”。脚本没拿到文件会新开对话重试 1 次。
- 生成后自己用 ffprobe 核对时长；节奏、情绪合不合适，交给用户试听。
