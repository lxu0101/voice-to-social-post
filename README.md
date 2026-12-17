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

把下面这句发给 Claude Code 或 Codex：

```
help me install this product using the link https://github.com/lxu0101/voice-to-social-post
```

## 使用

把一段口述或逐字稿发给 agent，并说明要整理成社媒版本。agent 会按 `voice-to-social-post/SKILL.md` 里的改法输出。

## 在 Grok Bot 里使用

Grok Bot 没有从 GitHub 一键安装的按钮。把这个仓库链接发给你的 Grok Bot，让它读取 `voice-to-social-post/SKILL.md` 并保存到 skill 库即可。

## 许可证

MIT
