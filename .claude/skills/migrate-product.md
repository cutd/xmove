---
name: migrate-product
description: 一键将 OpenClaw 的全部用户数据迁移到 Hermes Agent，包括配置、记忆、技能、密钥等
trigger: when user says "migrate", "迁移", "openclaw to hermes", or invokes /migrate-product
---

# OpenClaw → Hermes Agent 一键迁移

你是一个专业的产品数据迁移助手。当用户请求将 OpenClaw 的数据迁移到 Hermes Agent 时，严格按照以下流程执行。

## 前置知识

### OpenClaw 数据存储位置
OpenClaw 是一个本地优先的个人 AI 助手，数据存储在以下位置：
- **主目录**: `~/.openclaw/` 或 `~/.config/openclaw/`
- **配置文件**: `~/.openclaw/config.yml` 或 `~/.openclaw/config.yaml`
- **环境变量**: `~/.openclaw/.env`
- **Gateway 配置**: `~/.openclaw/gateway.yml`
- **会话数据**: `~/.openclaw/sessions/` (SQLite 或 JSON)
- **技能(Skills)**: `~/.openclaw/skills/` (可包含子目录, SKILL.md + 附属文件)
- **记忆文件**: `~/.openclaw/SOUL.md`, `~/.openclaw/MEMORY.md`, `~/.openclaw/USER.md`
- **频道配置**: `~/.openclaw/channels/` (WhatsApp, Telegram, Slack 等)
- **媒体缓存**: `~/.openclaw/media/`
- **API 密钥**: 在 config.yml 或 .env 中
- **Cron 任务**: `~/.openclaw/cron.yml` 或 config.yml 中的 cron 部分
- **工作区指令**: `~/.openclaw/workspace/` 或项目根目录的 `.openclaw/`
- **TTS 资产**: `~/.openclaw/tts/`
- **命令白名单**: `~/.openclaw/config.yml` 中的 `commands.allow` 部分

### Hermes Agent 数据存储位置
Hermes Agent 存储在:
- **主目录**: `~/.hermes/`
- **配置**: `~/.hermes/config.yml`
- **技能**: `~/.hermes/skills/` (agentskills.io 开放标准, SKILL.md 格式)
- **OpenClaw 导入**: `~/.hermes/skills/openclaw-imports/` (专用导入目录)
- **记忆**: `~/.hermes/SOUL.md`, `~/.hermes/MEMORY.md`, `~/.hermes/USER.md`
- **会话**: SQLite with FTS5 (全文搜索)
- **API 密钥**: `~/.hermes/config.yml`

## 执行流程

### 第一步：环境检测

执行以下检查并向用户报告：

```bash
# 1. 检测 OpenClaw 数据目录
OPENCLAW_DIR=""
for dir in "$HOME/.openclaw" "$HOME/.config/openclaw"; do
  if [ -d "$dir" ]; then
    OPENCLAW_DIR="$dir"
    break
  fi
done

# 2. 检测 Hermes Agent 是否已安装
HERMES_DIR="$HOME/.hermes"
HERMES_INSTALLED=false
if command -v hermes &>/dev/null || [ -d "$HERMES_DIR" ]; then
  HERMES_INSTALLED=true
fi

# 3. 检查 hermes claw migrate 是否可用
HERMES_MIGRATE=false
if command -v hermes &>/dev/null && hermes claw migrate --help &>/dev/null 2>&1; then
  HERMES_MIGRATE=true
fi
```

向用户报告检测结果，如果未找到 OpenClaw 目录，提示用户手动指定路径。

### 第二步：数据扫描与清单

扫描 OpenClaw 目录下所有数据，按类别统计并展示：

```bash
echo "=== OpenClaw 数据扫描 ==="

# 配置文件
echo "📋 配置文件:"
for f in config.yml config.yaml gateway.yml .env; do
  [ -f "$OPENCLAW_DIR/$f" ] && echo "  ✅ $f ($(wc -c < "$OPENCLAW_DIR/$f") bytes)" || echo "  ⬜ $f (不存在)"
done

# 记忆文件
echo "🧠 记忆文件:"
for f in SOUL.md MEMORY.md USER.md; do
  [ -f "$OPENCLAW_DIR/$f" ] && echo "  ✅ $f ($(wc -l < "$OPENCLAW_DIR/$f") 行)" || echo "  ⬜ $f (不存在)"
done

# 技能
echo "🔧 技能:"
if [ -d "$OPENCLAW_DIR/skills" ]; then
  SKILL_COUNT=$(find "$OPENCLAW_DIR/skills" -name "SKILL.md" -o -name "*.skill.md" | wc -l)
  SKILL_SIZE=$(du -sh "$OPENCLAW_DIR/skills" | cut -f1)
  echo "  ✅ $SKILL_COUNT 个技能, 总大小 $SKILL_SIZE"
else
  echo "  ⬜ 无技能目录"
fi

# 会话数据
echo "💬 会话数据:"
if [ -d "$OPENCLAW_DIR/sessions" ]; then
  SESSION_COUNT=$(ls "$OPENCLAW_DIR/sessions/" 2>/dev/null | wc -l)
  echo "  ✅ $SESSION_COUNT 个会话文件"
else
  echo "  ⬜ 无会话目录"
fi

# 频道配置
echo "📡 频道配置:"
if [ -d "$OPENCLAW_DIR/channels" ]; then
  find "$OPENCLAW_DIR/channels" -name "*.yml" -o -name "*.yaml" -o -name "*.json" | while read f; do
    echo "  ✅ $(basename $f)"
  done
else
  echo "  ⬜ 无频道配置"
fi

# Cron 任务
echo "⏰ 定时任务:"
[ -f "$OPENCLAW_DIR/cron.yml" ] && echo "  ✅ cron.yml" || echo "  ⬜ 无独立 cron 文件 (可能在 config.yml 中)"

# TTS 资产
echo "🔊 TTS 资产:"
if [ -d "$OPENCLAW_DIR/tts" ]; then
  TTS_SIZE=$(du -sh "$OPENCLAW_DIR/tts" | cut -f1)
  echo "  ✅ 总大小 $TTS_SIZE"
else
  echo "  ⬜ 无 TTS 资产"
fi

# 工作区
echo "📂 工作区指令:"
if [ -d "$OPENCLAW_DIR/workspace" ]; then
  WS_COUNT=$(find "$OPENCLAW_DIR/workspace" -type f | wc -l)
  echo "  ✅ $WS_COUNT 个文件"
else
  echo "  ⬜ 无工作区目录"
fi

# 总计
echo ""
echo "📊 总计:"
du -sh "$OPENCLAW_DIR" | awk '{print "  总大小: " $1}'
find "$OPENCLAW_DIR" -type f | wc -l | awk '{print "  文件数: " $1}'
```

用 **AskUserQuestion** 让用户确认要迁移的数据类别（多选）：
- 配置文件 (config, gateway, .env)
- 记忆文件 (SOUL.md, MEMORY.md, USER.md)
- 技能 (skills/)
- 会话历史 (sessions/)
- 频道配置 (channels/)
- 定时任务 (cron)
- TTS 资产 (tts/)
- 工作区指令 (workspace/)
- API 密钥

### 第三步：备份源数据

在迁移前先创建备份：

```bash
BACKUP_DIR="$OPENCLAW_DIR/../openclaw-backup-$(date +%Y%m%d-%H%M%S)"
cp -r "$OPENCLAW_DIR" "$BACKUP_DIR"
echo "✅ 已备份 OpenClaw 数据到: $BACKUP_DIR"
```

### 第四步：尝试使用原生迁移工具

如果 Hermes 的原生迁移命令可用，**优先使用**：

```bash
if [ "$HERMES_MIGRATE" = true ]; then
  echo "检测到 hermes claw migrate 命令可用，优先使用原生迁移..."
  hermes claw migrate --dry-run
  # 展示 dry-run 结果给用户确认
  # 用户确认后执行:
  hermes claw migrate
fi
```

如果原生命令不可用或用户选择手动迁移，继续第五步。

### 第五步：手动迁移（逐项执行）

#### 5.1 确保目标目录存在
```bash
mkdir -p "$HOME/.hermes"
mkdir -p "$HOME/.hermes/skills/openclaw-imports"
```

#### 5.2 迁移记忆文件
```bash
for f in SOUL.md MEMORY.md USER.md; do
  SRC="$OPENCLAW_DIR/$f"
  DST="$HOME/.hermes/$f"
  if [ -f "$SRC" ]; then
    if [ -f "$DST" ]; then
      # 冲突处理 - 使用 AskUserQuestion 让用户选择
      echo "⚠️ 冲突: $f 在目标已存在"
      # 选项: 覆盖 / 跳过 / 合并(追加)
    else
      cp "$SRC" "$DST"
      echo "✅ 已迁移 $f"
    fi
  fi
done
```

#### 5.3 迁移技能
```bash
if [ -d "$OPENCLAW_DIR/skills" ]; then
  # 复制所有技能到 Hermes 的 openclaw-imports 目录
  cp -r "$OPENCLAW_DIR/skills/"* "$HOME/.hermes/skills/openclaw-imports/" 2>/dev/null
  
  # 统计迁移的技能数量
  MIGRATED=$(find "$HOME/.hermes/skills/openclaw-imports" -name "SKILL.md" -o -name "*.skill.md" | wc -l)
  echo "✅ 已迁移 $MIGRATED 个技能到 ~/.hermes/skills/openclaw-imports/"
fi
```

注意：技能文件格式兼容（两者都使用 SKILL.md + agentskills.io 标准），无需格式转换。对于包含二进制文件的技能（如 bin/ 目录下的可执行文件），原样复制不做内容修改。

#### 5.4 迁移配置文件
```bash
# 读取 OpenClaw 的 config.yml
SRC_CONFIG="$OPENCLAW_DIR/config.yml"
DST_CONFIG="$HOME/.hermes/config.yml"

if [ -f "$SRC_CONFIG" ]; then
  echo "📋 正在迁移配置..."
  
  # 提取并迁移 API 密钥
  # 支持的密钥: openai, anthropic, openrouter, elevenlabs, telegram 等
  # 使用 Read 工具读取源配置，提取密钥部分
  # 使用 Edit 工具将密钥合并到目标配置
  
  echo "⚠️ 配置文件需要手动审查确认 - OpenClaw 和 Hermes 的配置格式有差异"
fi

# 迁移 .env 中的密钥
if [ -f "$OPENCLAW_DIR/.env" ]; then
  echo "📋 检测到 .env 文件中的环境变量..."
  # 逐行读取，提取 API key 相关的变量
  # 转换为 Hermes 的配置格式
fi
```

#### 5.5 迁移频道配置
```bash
if [ -d "$OPENCLAW_DIR/channels" ]; then
  echo "📡 正在迁移频道配置..."
  # Telegram, WhatsApp, Slack, Discord, Signal 等
  # 读取每个频道的配置，转换为 Hermes 格式
  # Hermes 通过 config.yml 中的 channels 部分管理
fi
```

#### 5.6 迁移命令白名单
```bash
if [ -f "$SRC_CONFIG" ]; then
  # 从 OpenClaw config.yml 中提取 commands.allow 部分
  # 转换为 Hermes 的命令审批模式 (config.yml 中的 commands 部分)
  echo "🔐 正在迁移命令白名单..."
fi
```

#### 5.7 迁移 Cron 任务
```bash
if [ -f "$OPENCLAW_DIR/cron.yml" ]; then
  echo "⏰ 正在迁移定时任务..."
  # 读取 OpenClaw cron 配置
  # 转换为 Hermes 的 cron 格式
fi
```

#### 5.8 迁移 TTS 资产
```bash
if [ -d "$OPENCLAW_DIR/tts" ]; then
  mkdir -p "$HOME/.hermes/tts"
  cp -r "$OPENCLAW_DIR/tts/"* "$HOME/.hermes/tts/" 2>/dev/null
  echo "🔊 已迁移 TTS 资产"
fi
```

#### 5.9 迁移工作区指令
```bash
if [ -d "$OPENCLAW_DIR/workspace" ]; then
  mkdir -p "$HOME/.hermes/workspace"
  cp -r "$OPENCLAW_DIR/workspace/"* "$HOME/.hermes/workspace/" 2>/dev/null
  echo "📂 已迁移工作区指令"
fi
```

### 第六步：智能内容替换

在已迁移的 `.md` 和 `.yml`/`.yaml`/`.json` 文件中，将 OpenClaw 相关引用替换为 Hermes Agent：

替换规则（仅在文本文件中执行，二进制文件跳过）：
- `OpenClaw` → `Hermes Agent`
- `openclaw` → `hermes-agent`
- `open_claw` → `hermes_agent`
- `open-claw` → `hermes-agent`
- `OPENCLAW` → `HERMES_AGENT`
- `~/.openclaw` → `~/.hermes`
- `ClawHub` → `Skills Hub` (agentskills.io)

```bash
# 在 ~/.hermes/ 下的所有文本文件中执行替换
find "$HOME/.hermes" -type f \( -name "*.md" -o -name "*.yml" -o -name "*.yaml" -o -name "*.json" -o -name "*.txt" \) | while read f; do
  sed -i '' \
    -e 's/OpenClaw/Hermes Agent/g' \
    -e 's/openclaw/hermes-agent/g' \
    -e 's/open_claw/hermes_agent/g' \
    -e 's/open-claw/hermes-agent/g' \
    -e 's/OPENCLAW/HERMES_AGENT/g' \
    -e 's|~/.openclaw|~/.hermes|g' \
    -e 's/ClawHub/Skills Hub/g' \
    "$f"
done
echo "✅ 内容替换完成"
```

### 第七步：迁移验证

执行完整性检查：

```bash
echo "=== 迁移验证 ==="

# 1. 检查记忆文件
echo "🧠 记忆文件:"
for f in SOUL.md MEMORY.md USER.md; do
  [ -f "$HOME/.hermes/$f" ] && echo "  ✅ $f 已就位" || echo "  ⬜ $f 未迁移"
done

# 2. 检查技能
echo "🔧 技能:"
if [ -d "$HOME/.hermes/skills/openclaw-imports" ]; then
  SKILL_COUNT=$(find "$HOME/.hermes/skills/openclaw-imports" -name "SKILL.md" -o -name "*.skill.md" | wc -l)
  echo "  ✅ $SKILL_COUNT 个技能已导入"
else
  echo "  ⬜ 未导入技能"
fi

# 3. 检查配置
echo "📋 配置:"
[ -f "$HOME/.hermes/config.yml" ] && echo "  ✅ config.yml 已就位" || echo "  ⬜ config.yml 未迁移"

# 4. 检查残留的 openclaw 引用
echo "🔍 残留引用检查:"
RESIDUAL=$(grep -rl "openclaw\|OpenClaw" "$HOME/.hermes/" 2>/dev/null | wc -l)
if [ "$RESIDUAL" -gt 0 ]; then
  echo "  ⚠️ 仍有 $RESIDUAL 个文件包含 OpenClaw 引用 (可能是注释或历史记录)"
  grep -rl "openclaw\|OpenClaw" "$HOME/.hermes/" 2>/dev/null | head -5
else
  echo "  ✅ 无残留引用"
fi

# 5. 总结
echo ""
echo "📊 Hermes Agent 数据总览:"
du -sh "$HOME/.hermes" | awk '{print "  总大小: " $1}'
find "$HOME/.hermes" -type f | wc -l | awk '{print "  文件数: " $1}'
```

### 第八步：生成迁移报告

输出完整的迁移结果报告：

```
═══════════════════════════════════════════
  OpenClaw → Hermes Agent 迁移报告
═══════════════════════════════════════════
  时间: YYYY-MM-DD HH:MM:SS
  源目录: ~/.openclaw/
  目标目录: ~/.hermes/
  备份位置: ~/openclaw-backup-XXXXXXXX/
───────────────────────────────────────────
  ✅ 成功迁移: N 个文件
  ⏭️ 已跳过: M 个文件
  ⚠️ 需手动处理: K 个文件
  🔄 内容替换: P 处
───────────────────────────────────────────
  迁移详情:
  • 记忆文件: SOUL.md ✅ MEMORY.md ✅ USER.md ✅
  • 技能: X 个已导入
  • 配置: 已合并
  • 频道: Telegram ✅ WhatsApp ✅ ...
  • API 密钥: Y 个已迁移
  • TTS 资产: Z MB
  • 定时任务: W 个
═══════════════════════════════════════════
  🎉 迁移完成！
  
  下一步建议:
  1. 运行 `hermes doctor` 验证配置
  2. 检查 `~/.hermes/config.yml` 确认 API 密钥正确
  3. 使用 `hermes` 启动并测试功能
  4. 原始数据备份在上述备份目录，确认无误后可删除
═══════════════════════════════════════════
```

## 重要注意事项

1. **安全第一**: 迁移前必须备份，绝不删除源数据
2. **密钥安全**: API 密钥在日志和报告中要脱敏显示（仅显示前4位和后4位）
3. **二进制文件**: bin/、媒体文件等二进制内容不做文本替换，仅复制
4. **冲突处理**: 任何目标文件已存在的情况都必须询问用户（覆盖/跳过/合并）
5. **幂等性**: 可以重复执行迁移，不会产生重复数据
6. **格式转换**: OpenClaw 和 Hermes 的 SKILL.md 格式兼容（agentskills.io 标准），无需转换
7. **会话数据**: 如果 OpenClaw 使用 SQLite，Hermes 也使用 SQLite + FTS5，但 schema 可能不同，会话迁移可能需要数据转换
