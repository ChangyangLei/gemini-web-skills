---
name: gemini-video
description: |
  用 Gemini 网页（用户的 Pro 会员额度，Veo）生成短视频：Playwright 脚本驱动专用 Chrome，选“制作视频”，
  发提示词（可附首帧／参考图），等几分钟取回 mp4，Agent 只读一行 JSON，省 Token。
  触发词：生成视频、做一段视频素材、AI 视频、Veo、Gemini 生视频、图生视频、让这张图动起来。
  不用于：生图（gemini-image）、生音乐（gemini-music）、看懂视频内容（gemini-media-understand）。
---

# Gemini 网页生视频

脚本是本 skill 自带的 `scripts/gemini_web.py`（和 gemini-image、gemini-video、gemini-music 里的完全相同，单独安装也能用）。浏览器、登录、排队锁和排错见 [references/浏览器与排错.md](references/浏览器与排错.md)；第一次运行先跑 `--check`。

## 命令

```bash
S=~/.claude/skills/gemini-video/scripts/gemini_web.py
PYTHONIOENCODING=utf-8 python $S --mode video --prompt-file 镜头提示词.txt --out <目录> --name 镜头03 --retries 0
PYTHONIOENCODING=utf-8 python $S --mode video --attach 首帧.png --prompt "让画面中的…缓缓…" --out <目录> --name 镜头03
```

- 一条可能要 3–15 分钟（默认最多等 900 秒），一律用 `run_in_background` 跑，跑完会收到通知，不要轮询。
- Pro 的视频额度很少（每天只有几条），而且高峰期常回“需求激增，系统已达到容量上限，请稍后再试”。这时 JSON 里是 `ok:false` 加这句原话：告诉用户，换个时间再跑。不要连续重试，所以建议 `--retries 0`。
- 提示词写清：主体、动作、镜头运动、光线、时长感、画面里不要有文字。系列规则里“永不加慢推／漂移”同样适用于生成的视频素材。
- 输出 `…_1.mp4`。取文件顺序：先点结果里的下载按钮抓网络响应（有菜单时选“视频”），抓不到就在页面里直接 fetch `<video>` 的地址。

## 状态

- 2026-12-03 实测跑通：拿到 `…_1.mp4`，H.264 1280×720、10 秒，带 AAC 音轨（Veo 会自带环境声）。要用进片里时按需去掉声音（`ffmpeg -an`）。高峰期也可能遇到“容量已满”，换个时间再跑。
