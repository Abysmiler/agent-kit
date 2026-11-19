---
name: sectioned-feature-development
description: "Plan and execute one large, high-risk change as 2-6 bounded sections with a single plan file and a single state file. The main agent verifies every section; an independent review is spent only on the sections that change a high-risk boundary. Use only when (A) the change crosses a high-risk semantic boundary (persistence/schema, security/permissions, money, time, concurrency/background jobs, public API, shared state ownership) AND is large (roughly 800+ lines of behavioral edits across more than 3 modules); or (B) a previous whole-change implementation or review failed to converge; or (C) the user asks for sectioned development. Size alone or risk alone does not trigger it."
---

> 中文译本,仅供阅读,不参与分发;与 `SKILL.md` 不一致时以英文版为准。

# 分节功能开发

把一个大功能拆成一小串有边界的节来交付。每一节由子代理实现,再由主代理核验并提交,然后才开始下一节。独立评审只用在出错代价高的节上。

## 触发条件

仅当满足以下之一时使用本流程:

- **A.** 改动跨越高风险语义边界(持久化/表结构、安全/权限、金额、时间、并发/后台任务、公共 API、共享状态归属),**并且**规模大:行为性改动约 800 行以上且涉及 3 个以上模块。
- **B.** 此前对这项工作的整体实现或评审未能收敛。
- **C.** 用户明确要求。

仅规模大或仅风险高都不触发。这类改动走普通路径:实现、验证,可选做一次 `code-review`。

## 权限

仓库本地规则优先。在功能分支上工作(从默认分支开始时先建一个),每节的实现和每次修复各提交一次;核心规则中的限定例外只覆盖这些提交,不覆盖别的。用户或仓库规则禁止提交时,改动留在工作区,用 `git diff` 查看。用户只要求出计划时,给出计划后就停下;仅有计划或评审请求不构成提交授权。

绝不 push、merge、打 tag、创建 pull request、改写历史、reset、clean 或删除用户的工作。绝不把无关的未提交用户改动带进某一节的提交。

遇到真正属于用户的决策时停下:产品语义、兼容性策略、迁移含义、可接受的风险。普通的技术拆分不需要停下来征求许可。

## 产物

```text
.agent-work/
├── PLAN.md                        # 功能契约 + 全部节
├── STATE.md                       # 实时状态;某一节的状态变化时更新
├── reviews/{section-id}-r{N}.md   # 由 code-review 技能写入
└── plans/{YYYYMMDD-HHMM}.md       # 完成后归档的 PLAN.md
```

状态保存在这些文件里,而不是对话里。上下文压缩之后或恢复工作时,先重读 `PLAN.md` 和 `STATE.md`,再做其他事。

`PLAN.md` 模板:

```markdown
# {功能标题}

- Outcome: {一句话结果}
- Non-goals: {明确不做的范围}
- Invariants: {在每个中间状态和最终状态都必须成立的事实}
- Acceptance: {可观察、可证伪的标准}
- Validation: {完整验证套件的确切命令}

## S01 — {标题}
- Goal: {一个可观察的行为增量}
- Depends on: {节 ID 或 none}
- Scope: {预计涉及的文件/模块/流程;延后了什么,延后到哪一节}
- Acceptance: {可证伪的标准}
- Review: {independent,并写明是哪条高风险边界 | none}
```

`STATE.md` 模板:

```markdown
# State — {功能标题}

- Branch: {分支名}    Feature base: {sha}
- Next step: {下一步具体要做什么}

| Section | Status | Base | Head | Notes |
|---|---|---|---|---|
| S01 | pending / in-progress / accepted / accepted-with-debt / blocked | {sha} | {sha} | {运行过的检查、评审结论} |

## Open decisions
## Accepted debt
```

## 1. 计划

1. 检查仓库规则、分支、`git status` 以及构建/测试入口。记录 `feature_base` 提交。
2. 写出功能契约,然后把工作拆成 **2-6 节**:
   - 默认采用纵向切片:一个连贯的行为,只穿过让它真实可用、可测试所必需的层。
   - 集成路径不确定时,先做一条薄的端到端骨架。
   - 使能性重构与行为变更分开,且重构必须保持行为不变。
   - 不兼容的表结构或 API 变更按"扩展、迁移、收缩"排序;旧路径最后移除。
   - 不要按层、目录或文件类型拆分。
3. 现在就定好每一节要不要评审,不留到后面。只有改动了触发条件 A 里某条高风险边界的节才标 `Review: independent`;一个功能通常只有一两节。相邻的高风险节可以合起来,对合并后的范围评审一次。风险在可见行为上的节(布局、文案、交互)标 `none`:这类缺陷要运行应用才能发现,读代码发现不了。
4. 计划关卡(自查,不另起评审者):
   - 每条验收标准都对应到某一节;
   - 依赖关系明确且无环;
   - 每一节都能独立测试,不依赖未记录的后续工作;
   - 没有"收尾/把一切集成起来"式的兜底节。
5. 向用户展示计划。在写代码前解决属于用户的未决决策。创建 `STATE.md`。

## 2. 节循环

每次只处理一个依赖已就绪的节。

1. **开始。** 在 `STATE.md` 中记录 `section_base`(当前 head);把该节标为 `in-progress`。实现过程不得悄悄改变该节的范围或验收标准。
2. **实现**且只实现这一节:使用 `[tier: execute]` 子代理;该节高风险时使用 `[tier: review]`。交给它仓库规则、`PLAN.md`、节 ID,以及前面各节留给它的事项。它不提交。要求用满足验收标准的最小改动,并附带有意义的行为、边界和错误测试。
3. 由主代理**核验**。自己运行验证命令,对照该节的验收标准和不变量通读差异。实现者的报告是待核对的说法,不是证据。不合格的自己修或退回去;检查失败时不得继续。
4. **提交**并记录 `section_head`。`Review: none` 的节到此即为 `accepted`。

   验收标准涉及可见行为时,运行应用。这一步比较慢,不让它挡住下一节:检查和差异通过后就提交、启动下一节,趁它在实现,用 `section_head` 的一份固定构建(复制到工作区之外)去运行验证。发现的问题等下一节落地后再修。
5. **独立评审**,只针对 `Review: independent` 的节。在全新的 `[tier: review]` 上下文中调用 `code-review` 技能:

   ```text
   Review mode: FULL
   Range: {section_base}..{section_head}
   Contract: .agent-work/PLAN.md, section {ID}
   Output: .agent-work/reviews/{ID}-r1.md
   ```

   不要预先灌入实现者的推理或结论。评审无问题时把该节标为 `accepted`。
6. **有发现:** 冻结发现清单,修复代理可修的项,重跑验证,并提交修复。然后由主代理核验每条已冻结的发现都已关闭、修复没有引入新问题。只有当修复本身触及高风险边界时,才对修复范围做一次 `DELTA` 模式的 `code-review`。
7. **仍有问题:停下**,请用户选择:再修一次;把这一节重新规划为更小的节,从 `section_base` 重新开始;接受风险,记入 Accepted debt 并标为 `accepted-with-debt`;或者阻塞。给出未解决的发现和证据。未经用户选择,绝不丢弃工作或开始重新实现。

只有通过 `manual-git-worktrees` 技能才能并行执行相互独立的节。

## 3. 最终关卡

1. 运行 `PLAN.md` 中的完整验证命令。功能有用户可见的行为时,在运行着的应用里把它从头到尾走一遍。
2. 只有某一节被重新规划过或带着债务验收,或用户要求时,才对 `feature_base..feature_head` 做一次最终的 `FULL` 模式 `code-review`,聚焦跨节组合(节与节之间的契约、端到端路径、迁移与回滚)。
3. 把 `PLAN.md` 移到 `.agent-work/plans/{YYYYMMDD-HHMM}.md`。保留 `STATE.md` 和 `reviews/` 作为证据。
4. 默认用中文报告:
   - 就绪状态:`mergeable`、`not-mergeable` 或 `insufficient-evidence`;
   - 各节状态表、已修复的发现、运行过的检查及结果;
   - 做出的决策、已接受的债务、残余风险;
   - 简短的维护性判断。

## 规则

- 一次一节;绝不提前实现后面的节。
- 依据证据(检查通过、差异、评审文件)推进,而不是依据代理声称已完成。
- 独立评审用在出错代价高的地方,不是处处都用:低风险的节不评,其余的节最多一次。
- 修复并核验后仍有问题,意味着交给用户决策,绝不自行追加一轮。
- 在最终关卡通过之前,节的验收都是暂定的。
