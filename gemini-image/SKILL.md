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

三个 Gemini 网页 skill（本 skill、gemini-video、gemini-music）共用 `scripts/gemini_web.py`。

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

## 浏览器、登录与并发

- 和 video-publish 共用同一个专用 Chrome（配置在 `~/.video-publish/chrome-profile`，调试端口 9333），Google 已经在这里登录。
- 脚本输出 `NOT_LOGGED_IN` 时，请用户自己在那个 Chrome 窗口里登录，Agent 不碰账号密码。
- **同一时间只能跑一个任务**：脚本用 `~/.gemini-web/chrome.lock` 排队，被别的会话占用时会自动等（最多 30 分钟），超时会报 `BUSY`。不要并行起多个生成任务，也不要在别的会话跑着的时候用 pwexec 去点 Gemini 页面。
- 每次运行都新开一个标签页；成功后关掉，失败的留着给人看。
- 上传附件后，脚本会等每张附件卡片（`uploader-file-preview`）都不再转圈才发送；大图或视频附件要处理几十秒，提前发送的话 Gemini 会当作没有附件。

## 排错（页面改版时）

- 选择器都写在 `gemini_web.py` 里，界面是 2026-12 的中文版：“上传和工具”菜单 →“制作图片”（视频、音乐在“更多工具”二级菜单里，用 ArrowRight 键打开）；输入框是 `rich-textarea [contenteditable]`；结果图在 `model-response generated-image`；下载按钮是“下载完整尺寸的图片”。
- 取图原理：点下载按钮，抓它拉取的 `*usercontent*` 图片响应。经 CDP 接入时，浏览器自己的下载会卡住，按钮之后一直是灰的，所以**每个结果只能点一次**。抓不到时从页面里取 `img`（画到 canvas 再导出），尺寸会小一些。
- 现场探查用 video-publish 的 `scripts/pwexec.py gemini.google.com < code.py`，探查前确认没有生成任务在跑。
- 代理偶尔断连，表现为页面只加载出一半（侧边栏没有历史、没有模式选择器）。生成照样能做；完全打不开时，脚本会刷新重试 3 次。
