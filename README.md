# gemini-web-skills

三个 Agent Skill（Claude Code / Codex 等可用）：用 **Gemini 网页版**和你自己的会员额度（Pro / Ultra）**生图、生视频、生音乐**。

| Skill | 做什么 | 产物 |
|---|---|---|
| `gemini-image` | 生图、带参考图改图，可选宽高比（1:1／9:16／3:4／4:3／16:9） | 完整尺寸 JPG（约 2752×1536） |
| `gemini-video` | 文生视频、图生视频 | MP4（实测 1280×720、10 秒，带音轨） |
| `gemini-music` | 生成音乐，可选时长、人声、流派 | MP3（192 kbps） |

## 为什么不用浏览器自动化工具让 Agent 直接点

让 Agent 自己截图、读页面再点击，每一步都要消耗几千到上万 token。这里改成一个 Playwright 脚本完成全部操作：选工具、上传附件、发提示词、等待生成、从网络响应里取回原始文件。Agent 只读脚本最后输出的一行 JSON：

```json
{"ok": true, "files": ["out/apple_1.jpg"], "chat": "https://gemini.google.com/app/…", "text": "回答文字"}
```

## 安装

```bash
git clone https://github.com/ChangyangLei/gemini-web-skills
cp -r gemini-web-skills/gemini-* ~/.claude/skills/            # 三个都装
cp -r gemini-web-skills/gemini-music ~/.claude/skills/        # 或者只装需要的那个
pip install playwright                                        # 只用来连本机 Chrome，不需要 playwright install
```

还需要：Google Chrome；`gemini-music` 只拿到 mp4 时会用 `ffmpeg` 抽出 MP3。

每个 skill 都自带一份完全相同的 `scripts/gemini_web.py`（三种模式都支持）和 `references/浏览器与排错.md`，**单独安装哪一个都能用**。三份脚本共用同一个 Chrome 配置和锁文件，所以同时装了也会互相排队，不会冲突。

## 使用

```bash
S=~/.claude/skills/gemini-image/scripts/gemini_web.py      # 三个 skill 里的脚本都一样，用哪份都行
python $S --check                                                      # 第一次运行：拉起专用 Chrome，检查登录和可用工具
python $S --mode image --prompt "一个红苹果，扁平插画，纯绿色背景" --out out --name apple --opt 宽高比=16:9
python $S --mode image --attach out/apple_1.jpg --prompt "把苹果改成绿色，其他不变" --out out --name apple_v2
python $S --mode music --prompt "创作一段舒缓的电子氛围纯音乐" --opt 时长=短版 --opt 人声=纯音乐 --out out --name bgm
python $S --mode video --prompt "红苹果放在白色桌面上，柔和自然光" --out out --name clip --retries 0
```

第一次运行会用一个独立的 Chrome 配置（`~/.video-publish/chrome-profile`，远程调试端口 9333，只监听 127.0.0.1）启动 Chrome。请在弹出的窗口里**自己登录** Google 账号；之后登录状态会一直保留，脚本不处理账号密码。

## 设计要点

- **真 Chrome + CDP 接入**：不用 Playwright 自带的浏览器，没有自动化标记，Google 登录不会被拦。
- **从网络响应取原始文件**：点页面上的下载按钮，接住它拉取的原始文件响应，拿到的是完整尺寸。经 CDP 接入时，浏览器自己的下载会卡住，所以每个结果只点一次下载。
- **跨进程排队锁** `~/.gemini-web/chrome.lock`：多个 Agent 会话同时调用时会排队，不会争抢同一个页面。
- **每次新开标签页**：成功后关掉，失败的留着排查，同时输出截图路径。
- **模式默认“自动”**：模式选择是整个账号共用的；在“更深入的分析”模式下，生图和改图常被回“我只是一个文本 AI”。
- **附件等处理完再发送**：会等每张附件卡片都不再转圈；视频等大文件上传后还要处理几十秒。

## 注意

- 用的是你自己的会员额度，视频额度尤其少。高峰期 Gemini 可能回“容量已满，请稍后再试”，脚本会原样返回这句话。
- 选择器对应 2026-12 的**中文界面**。Gemini 改版后需要更新 `gemini_web.py`；出错时脚本会报错并留下截图。
- 自动化操作网页可能不符合服务条款，请控制频率，自行承担风险。
