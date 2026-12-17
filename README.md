# 语音转文字社媒版

把语音输入、语音转文字结果或口播逐字稿，整理成一篇可以直接发的社媒文字。

这个 skill 不负责把音频转成文字。它处理的是已经转写出来的口述内容：去掉语气词和重复，理顺逻辑，并按社媒阅读习惯排版。

## 它会做什么

- 去掉「嗯」「呃」「然后」这类口头填充
- 合并重复的意思，理顺前后逻辑
- 修正语音识别造成的明显错字，保留原文里的英文词
- 段落之间空一行
- 并列的小点用 1. 2. 3. 4. 编号，每个小点单独一行
- 把结果放进代码框，这样复制时编号不会丢
- 保留说话人的第一人称，不额外加标题、话题标签或原文没有的观点

## 安装

同一份 `SKILL.md` 放在这些位置，方便不同工具直接读到：

- `voice-to-social-post/SKILL.md`：通用副本
- `.claude/skills/voice-to-social-post/SKILL.md`：Claude Code
- `.agents/skills/voice-to-social-post/SKILL.md`：Codex、Cursor / Grok Build、Gemini CLI 等
- `.github/skills/voice-to-social-post/SKILL.md`：GitHub Copilot

### 手机上

手机浏览器打不开终端，所以不要用下面的 `npx` 命令。

1. 下载这个压缩包：[voice-to-social-post-skill.zip](https://github.com/lxu0101/voice-to-social-post/releases/latest/download/voice-to-social-post-skill.zip)。里面是 `voice-to-social-post/SKILL.md`。
2. 在 Grok Bot 里，把仓库链接发给它，并说：请安装这个 skill。手机上的 Grok Bot 对话可以这样做，不需要命令行。
3. 在 Claude 网页版或桌面版里，到技能设置里上传这个压缩包。Claude Code、Codex 这类装在电脑上的工具，仍然要在电脑上安装。

### 电脑上，一次装到多个工具

```bash
npx skills add lxu0101/voice-to-social-post -g -a claude-code -a codex -a cursor -a github-copilot -y
```

只装其中一个时，只保留对应的 `-a`。

也可以手动复制 `voice-to-social-post` 文件夹：

- Claude Code：`~/.claude/skills/voice-to-social-post/`
- Codex：`~/.agents/skills/voice-to-social-post/`
- Cursor / Grok Build：`~/.agents/skills/voice-to-social-post/` 或 `~/.cursor/skills/voice-to-social-post/`
- GitHub Copilot：`~/.copilot/skills/voice-to-social-post/` 或项目里的 `.github/skills/voice-to-social-post/`

## 使用

把一段口述或逐字稿发给 agent，并说明要整理成社媒版本。agent 会按 `voice-to-social-post/SKILL.md` 里的改法输出。

## 在 Grok Bot 里使用

Grok Bot 没有从 GitHub 一键安装的按钮。把这个仓库链接发给你的 Grok Bot，让它读取 `voice-to-social-post/SKILL.md` 并保存到 skill 库即可。

## 许可证

MIT
