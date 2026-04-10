# xmove - 产品数据迁移工具

## 项目说明
xmove 是一个 Claude Code skill 项目，提供产品间数据一键迁移能力。

## 当前支持的迁移路径
- OpenClaw → Hermes Agent (`/migrate-product`)

## 使用方式
在 Claude Code 中调用 `/migrate-product` 即可启动 OpenClaw 到 Hermes Agent 的一键迁移流程。

## 迁移数据范围
- 记忆文件: SOUL.md, MEMORY.md, USER.md
- 技能: skills/ 目录下所有 SKILL.md 及附属文件
- 配置: config.yml, gateway.yml, .env
- 频道: Telegram, WhatsApp, Slack, Discord, Signal 等
- API 密钥: OpenAI, Anthropic, OpenRouter, ElevenLabs 等
- 定时任务: cron 配置
- TTS 资产: 语音合成资源
- 工作区指令: workspace 目录
- 命令白名单: 审批模式配置

## 关键原则
- 迁移前自动备份源数据
- 复制不移动，源数据完整保留
- 冲突时询问用户选择
- API 密钥脱敏显示
- 二进制文件不做文本替换
