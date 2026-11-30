# 开拍 Skills

美图开拍的 9 个 AI 媒体处理技能，提供图片与视频修复、文字及水印消除、动态字幕、去水词、智能混剪和网感模板包装，适用于支持 [Agent Skills](https://agentskills.io/specification) 的 AI 助手。

## 快速开始

在需要使用技能的项目目录安装全部技能：

```bash
npx skills add meitu/kaipai-skills --skill '*' -y
```

安装后在 AI 助手中发送素材和需求，例如：

- “把这张模糊的老照片修复清楚”
- “给这段口播视频加上动态字幕”
- “把这些旅行素材剪成一条 Vlog”

首次处理时，技能会自动准备开拍 CLI，并给出开拍登录链接。完成授权后，技能会继续处理当前任务。

## 技能列表

| 技能 | 用途 |
| --- | --- |
| **图片** | |
| [kaipai-image-repair](skills/kaipai-image-repair/SKILL.md) | 修复模糊、低清图片，提升清晰度与细节 |
| [kaipai-image-remove-watermark](skills/kaipai-image-remove-watermark/SKILL.md) | 消除图片中的文字和文字水印 |
| **视频处理** | |
| [kaipai-video-repair](skills/kaipai-video-repair/SKILL.md) | 提升视频清晰度，改善画面噪点 |
| [kaipai-video-remove-subtitle](skills/kaipai-video-remove-subtitle/SKILL.md) | 消除视频中的烧录字幕 |
| [kaipai-video-remove-watermark](skills/kaipai-video-remove-watermark/SKILL.md) | 消除视频水印 |
| [dynamic-caption](skills/dynamic-caption/SKILL.md) | 根据语音或字幕时间轴制作动态字幕 |
| [kaipai-video-remove-filler](skills/kaipai-video-remove-filler/SKILL.md) | 口播粗剪，去除水词和气口；单段视频不超过 10 分钟、512 MB |
| **剪辑与包装** | |
| [smart-montage](skills/smart-montage/SKILL.md) | 将 1–20 个图片、视频或混合素材剪辑成片，先展示方案再生成 |
| [smart-template](skills/smart-template/SKILL.md) | 用网感模板为已有视频添加字幕、音乐和贴纸 |

列出可安装的技能，或只安装其中一个：

```bash
npx skills add meitu/kaipai-skills --list
npx skills add meitu/kaipai-skills --skill kaipai-image-repair
```

## 环境要求

- Node.js 20.3 或更高版本，建议使用 24 LTS。
- npm 和网络访问，用于安装 CLI 和调用开拍服务。
- 开拍账号。部分能力会消耗美豆或会员权益，权益不足时技能会提示购买。

## 工作方式

技能通过 [开拍 CLI](https://www.npmjs.com/package/meitu-kaipai-skills-cli)（`meitu-kaipai-skills-cli`，命令 `kaipai`）调用开拍服务：

1. **准备 CLI**：首次使用时，随包脚本会检查本机 CLI。已有兼容版本时直接复用，缺失时全局安装技能声明的版本，不会自动升级或覆盖已有版本。安装技能文件本身不会安装 CLI。
2. **登录**：需要登录的操作会给出授权链接，在浏览器完成授权即可，无需提供 Token 或密码。凭据保存在 `~/.kaipai`，设置了 `KAIPAI_CONFIG_DIR` 时保存在该目录。
3. **处理**：素材会上传到美图服务器处理，结果以文件或链接形式返回。断线或超时后，技能会查询原任务，不会重复提交。

如需提前手动准备 CLI：

```bash
npm install -g --include=optional meitu-kaipai-skills-cli@latest
kaipai auth login
kaipai auth status --check
```

视频校验依赖的 `ffprobe` 随 CLI 的 npm 可选依赖一起安装，安装时不要省略 `--include=optional`。

## 常见问题

**已安装的 CLI 版本不兼容？** 技能会停止并说明冲突，不会自动覆盖。可以按提示升级到技能声明的版本，或把兼容版本安装到独立目录，再告诉 AI 助手该 CLI 的路径。

**登录后任务没有继续？** 用 `kaipai auth status --check` 确认状态为 `connected`，再让 AI 助手继续原任务。

**如何退出登录？** 执行 `kaipai auth logout`。

## 反馈

问题和建议请提交到 [Issues](https://github.com/meitu/kaipai-skills/issues)。
