# agent-kit

编码代理的基础约束包：一份简短的常驻规则加 5 个技能，分发到 **Claude Code**、**Codex** 与
**ZCode**。只依赖 Node（三个宿主本身都需要它）。

## 快速开始

```bash
node bin/sync.mjs                    # Lite 预览：只打印计划，不写任何文件
node bin/sync.mjs --profile strict     # Strict 预览
node bin/sync.mjs --apply            # 写入所有已存在的宿主目录
node bin/sync.mjs --apply --target zcode   # 只写某个宿主；目录不存在时会创建
node --test bin/                     # 运行同步工具的测试
```

同步后各宿主得到：

| 宿主 | 入口文件 | 技能目录 |
|---|---|---|
| Claude Code | `~/.claude/CLAUDE.md` | `~/.claude/skills/` |
| Codex | `~/.codex/AGENTS.md` | `~/.codex/skills/` |
| ZCode | `~/.zcode/AGENTS.md` | `~/.zcode/skills/` |

## 工作流

默认是 Lite：相信模型做技术判断，只保留最小实现和最小验证。普通任务不自动展开计划、审查、worker、DAG、交接或完整测试矩阵。

| 场景 | 做法 |
|---|---|
| 普通功能或 UI | 做一个小交付物 → 跑最相关的最小验证 → 简短汇报 |
| 低风险但有歧义 | 做合理假设并说明；只询问产品语义、兼容性或风险取舍 |
| 高风险、跨系统大改动或用户明确要求 | 显式启用 Strict：计划、必要审查和与风险相称的证据 |
| 连续修复失败 | 检查新证据；需要时启用系统调试，而不是盲目重复尝试 |

Strict 核心规则保留在 `rules/strict.md`，通过 `node bin/sync.mjs --profile strict` 预览。sync 不按任务内容自动切换 profile，由用户或项目主控显式选择，避免普通任务隐式变重。计划模式、worktree、子代理调度等宿主能力仍由宿主或项目主控决定。

## 技能

| 技能 | 用途 | 触发 |
|---|---|---|
| `code-review` | 评审一个改动，只报已确认、有触发条件的问题，分 必须修 / 建议修 / 需你决定 三级 | 要求评审，或高风险改动的独立评审 |
| `systematic-debugging` | 根因调试：复现 → 追踪 → 单一假设 → 失败测试 → 最小修复 → 验证 | 连续修复失败，或明确要求系统调试 |
| `grill-me` | 需求访谈，只问该由人决定的产品语义，产出需求清单 | 只能手动调用 |
| `zh-tech-writing` | 中文技术文档写作规范（MIT，原样纳入） | 写或改中文技术文档 |
| `ui-polish` | 优化界面和交互：先删后加、对齐、动效、文案（MIT，已加 Lite 范围约束） | 要优化界面，或发来界面截图要改 |

技能之间互不引用，常驻规则也不点名技能；每个技能靠自己的 description 触发。

## 沉淀新内容

编码过程中想让代理把经验持久化，按适用范围放：

| 内容 | 放哪里 |
|---|---|
| 这个项目每次会话都要知道的事实 | 项目的 `CLAUDE.md` / `AGENTS.md` |
| 这个项目可复用的做法 | 项目技能目录 |
| 跨项目的通用规则 | 本仓库 `rules/core.md`（每次会话都需要时）或 `skills/<name>/` |
| 私有、公司或本机专属的内容 | `local/rules.md` 或 `local/skills/<name>/` |

跨项目的内容由代理提议、你同意后写进本仓库，再同步；代理不直接改宿主目录里的受管块和已安装技能。
在 `local/rules.md` 里写明本仓库路径，代理在任何项目里都能找到它。

## 目录结构

```
agent-kit/
├── rules/core.md          # 默认 Lite 规则
├── rules/strict.md         # 显式 Strict 回退规则
├── hosts/host-<宿主>.md   # 每个宿主自己的几行说明（路径、档位映射）
├── hosts/codex-agents/    # Codex 评审档位 profile，需手动复制到 ~/.codex/agents/
├── skills/<name>/         # 技能，每个技能一个 SKILL.md
├── local/                 # 本机覆盖层，不进仓库，见 local/README.md
└── bin/sync.mjs           # 分发工具及其测试
```

默认规则改动只需编辑 `rules/core.md`，Strict 回退规则单独编辑 `rules/strict.md`，然后同步。
宿主入口里的受管块由选中的 profile + `hosts/host-<宿主>.md` + `local/rules.md`（可选）
在同步时拼出，仓库里不保存渲染结果。

## 同步语义

- **默认 profile 是 Lite。** `node bin/sync.mjs --profile strict` 才选择 Strict 规则。
- **默认只预览。** 只有 `--apply` 才写入，并且写入前重新计算计划。
- **任一宿主有冲突，所有宿主都不写。**
- **入口文件**只管理 `<!-- AGENT-KIT:CORE:START/END -->` 之间的块：
  - 文件不存在 → 新建；
  - 存在但没有标记 → 保留原内容，在末尾追加受管块；
  - 有标记 → 只替换块内文本，块外内容原样保留；
  - 块内被手工改过，或标记损坏 → 冲突。
- **技能文件**按哈希保护：
  - 你改过、源没变 → 保留你的版本；
  - 双方都改，或同名文件不是本工具装的且内容不同 → 冲突；
  - 源里删掉的文件：你没动过 → 删除；你改过 → 保留并提示；
  - 不是本工具装的文件和技能永远不碰。
- **覆盖或删除前先备份**到 `<宿主目录>/.agent-kit/backups/<批次>/`；
  状态记录在 `<宿主目录>/.agent-kit/manifest.json`。
- **冲突由你逐个文件授权：** `--replace 宿主:相对路径`，可重复，例如
  `node bin/sync.mjs --apply --replace codex:skills/code-review/SKILL.md`。
- 拒绝穿过符号链接或 junction 写入；从不修改宿主的 `settings.json`、
  `config.toml`、`cli/config.json`、插件等运行配置。
- 写入是逐文件原子替换，但不是跨文件事务：中途失败时已写入的文件与源一致，
  下次运行会自动接管，被替换的旧文件在备份目录里。

## 本机覆盖层

公司规则、私有路径、私有技能、只在本机用的工具规则放在 `local/`（被 git 忽略）：
`local/rules.md` 追加到受管块末尾，`local/skills/<name>/` 随技能一起分发。只针对单个宿主的
个人偏好直接写在宿主入口文件的受管块之外即可。

## 评审档位

独立评审用 `[tier: review]` 档位，总是全新上下文，映射写在各 `hosts/host-<宿主>.md` 里。
Codex 的 profile 在 `hosts/codex-agents/tier-review.toml`，不自动安装：
`cp hosts/codex-agents/*.toml ~/.codex/agents/`，按需替换其中的模型名。
