---
name: gemini-image
description: |
  用 Gemini 网页（用户的 Pro 会员额度）生图、改图：Playwright 脚本驱动专用 Chrome，
  一条命令发提示词、等出图、取回完整尺寸原图（约 2752×1536），Agent 只读一行 JSON，不截图不读页面，省 Token。
  可附参考图／要改的原图，可选宽高比（1:1、9:16、3:4、4:3、16:9）和格式（图片／GIF）。
  触发词：生图、生成图片、画一张、出图、改图、Gemini 生图、做道具图、做插画、绿底图。
  不用于：生视频（gemini-video）、生音乐（gemini-music）、看懂视频音频（gemini-media-understand）。
---

# Gemini 网页生图

脚本是 `scripts/gemini_web.py`。gemini-video、gemini-music 里有一份完全相同的副本，三个 skill 单独安装都能用。

## 命令

```bash
S=~/.claude/skills/gemini-image/scripts/gemini_web.py
PYTHONIOENCODING=utf-8 python $S --mode image --prompt "…" --out <目录> --name <文件名前缀> [--opt 宽高比=16:9]
PYTHONIOENCODING=utf-8 python $S --mode image --prompt-file 提示词.txt --out <目录> --name 道具_沙漏
PYTHONIOENCODING=utf-8 python $S --mode image --attach 原图.jpg [参考.png …] --prompt "把…改成…，其他不变" --out <目录> --name xxx_v2
PYTHONIOENCODING=utf-8 python $S --check     # 只看登录状态（Pro）和可用工具
```

- 一张图大约 30–90 秒，前台跑就行（timeout 给 400000 ms）。
- 最后一行是 JSON：`{"ok":true,"files":["…_1.jpg"],"chat":"对话网址","text":"回答文字"}`。只读这一行；`ok:false` 时看 `text`（拒绝、额度用尽等）和 `screenshot`。
- 得到的是 JPG。要透明底，提示词写“纯绿色 #00FF00 纯色背景”，再用项目里的 `06_工具/key_green.py` 抠图（白色物体不要用白底）。
- 改图：把上一版作为 `--attach` 传给新对话，在提示词里写清“只改什么、其他不变”。不要回到旧对话里接着改，旧对话重开时经常加载不出来。
- 多个物件可以排在一张图里一起生成（网格排开、互不接触），再切开，省额度。
- `--retries`（默认 1）：没拿到图时会新开对话重试，模型偶尔会莫名回“我只是语言模型”。
- `--model` 默认是“自动”：脚本每次都把模式选择器切回“自动”。这个模式是整个账号共用的，别的会话可能改成 Neon，而在 Neon 下改图实测会被回“我只是一个文本 AI”。网络不稳时页面可能没有模式选择器，脚本会跳过这一步。

## 浏览器、登录、并发与排错

见 [references/浏览器与排错.md](references/浏览器与排错.md)。要点：第一次运行先跑 `--check`，没登录时请用户自己在专用 Chrome 里登录；同一时间只跑一个任务（自动排队）。
