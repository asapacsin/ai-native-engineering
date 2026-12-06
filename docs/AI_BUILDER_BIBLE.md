# AI Builder Bible — shared reusable operating system

## Objective

Increase *validated useful outcomes per dollar and hour*, not tokens consumed or agents spawned. Human defines outcomes, architecture boundaries and risk appetite; software runs deterministic verification; independent AI reviewer is called only at the end-state and for substantive decisions.

## First principle: goal-driven execution and exploration

**Commit to the goal; treat the method as a hypothesis. Difficulty, unfamiliarity and uncertainty are reasons to explore, not reasons to abandon the objective.** Deliver the validated result, or demonstrate with evidence why the objective is infeasible under fundamental constraints.

- Define the actual outcome, measurable acceptance, authorized scope, resource envelope and non-negotiable constraints. Distinguish the objective from the suggested implementation, available tools and intermediate milestones.
- Start with the smallest credible action. When a route fails, identify the failed assumption, inspect authoritative documentation and prior work, compare alternatives, and run a discriminating experiment or minimal PoC. Change the method, tools or decomposition rather than repeatedly executing the same failed hypothesis.
- For material uncertainty, apply evidence-driven specification development (EDSD): explore → formulate a falsifiable hypothesis → test a representative case → record evidence → refine the specification → execute and verify. Routine understood tasks do not need a separate research phase. Validate the method against the goal, not merely its implementation against tests.
- Treat conventions, missing knowledge, unfamiliar APIs, failed builds, vendor limitations and one unavailable dependency as obstacles to investigate or route around, not proof of impossibility. Distinguish a current implementation limit from a fundamental limit.
- Continue every authorized independent task even if another is blocked. Never silently reduce acceptance, invent evidence, move the goalposts, or count a plan, checkpoint or partial implementation as delivery.

### Fundamental stop rule

Successful, independently verified acceptance is normal completion. The only reason to abandon an unmet objective as impossible is a demonstrated contradiction with a fundamental constraint: physical, mathematical or logical impossibility, or an irreconcilable non-negotiable requirement. Legal, safety, privacy, security, consent and explicit owner-imposed boundaries are binding constraints, not obstacles to bypass.

Missing permissions, unavailable dependencies, exhausted authorized budgets or unresolved high-risk decisions may require pausing an affected route or escalating to the owner; they are **not** evidence that the overall goal is impossible. Respect all existing retry, time and cost limits. Preserve state and evidence, identify viable alternatives or independent work, and request only the specific authorization or dependency needed to resume. Do not run infinite loops or claim progress after execution has stopped.

An infeasibility claim must record the exact requirement, governing constraint and supporting evidence, approaches considered and why they fail, remaining uncertainty, and any alternative outcome achievable if a constraint were legitimately changed. If evidence is insufficient, report BLOCKED or NOT_VERIFIED, not impossible. The independent Reviewer adjudicates acceptance; the deterministic control plane enforces gates and execution bounds.

## Skill evolution: compound capabilities, not prompt accumulation

A skill is a reusable, testable procedure that improves the probability, speed, cost or reliability of achieving a goal. It is not merely a longer prompt or a collection of facts. Humans and agents should evolve skills through actual execution and feedback.

1. **Discover:** identify a recurring bottleneck, failure, expensive manual step or missing capability while pursuing a real goal. Inspect existing skills, tools and authoritative sources first; reuse before inventing.
2. **Prototype:** execute the smallest useful procedure; define its inputs, outputs, prerequisites, permissions, failure handling and acceptance checks. Prefer deterministic automation when behavior can be specified and tested; use model reasoning where uncertainty requires it.
3. **Validate:** compare against the baseline on representative cases, including unfamiliar and failure cases. Check correctness, completion rate, time, cost and regressions as applicable. A single successful run does not establish general validity.
4. **Codify:** distill the verified method into the existing canonical skill or runbook, with triggers, exact steps, evidence requirements, scope limits and fallback/escalation. Update an existing skill before creating an overlapping one; keep client wrappers thin and shared procedural logic authoritative.
5. **Evolve:** when later evidence reveals a gap, revise the skill, rerun checks and retain provenance. Promote, replace or retire skills on evidence, not novelty; never let an unvalidated skill rewrite protected rules, acceptance criteria or reviewer authority.

Begin with goal + small task + verification. Introduce skills, architecture, model routing, hierarchical specs, harnesses and orchestration only when evidence shows they improve delivery. Separate reusable learning from project-specific facts; load only relevant context. A failed attempt should leave a corrected result, a stronger hypothesis, or a reusable verified capability. Proposed procedures are not implemented features until demonstrated.

The recurring loop is **goal → execution → evidence → correction → reusable skill → stronger execution**. The goal determines which skill to acquire next; the skill does not determine which goal to pursue.

## Default control loop

```text
Human-approved spec + cost/acceptance contract
                 |
                 v
       low-cost Executor (default)
                 |
                 v
     deterministic end-state trigger
          |             |
  unit/build/replay   fingerprint of HEAD + dirty/untracked state
          |             |
          +---- evidence packet ----+
                                    |
                        independent strong Reviewer
                                    |
                   +----------------+------------------+
                   |                |                  |
                PASS             REWORK        BLOCKED/NOT_VERIFIED
                   |                |                  |
              accept task    targeted task for   record precise
              + find next    Executor (bounded)   dependency/proof gap
```

The Reviewer MUST actually be invoked through an external client (for example a configured Codex CLI invocation) and given a read-only role/prompt. Merely setting `model_policy.independent_reviewer = Astra` does not call that model. See `docs/INTEGRATION.md`.

## Model policy

| Role | Default strategy | When invoked |
| --- | --- | --- |
| Executor | capable economical model such as GPT-6 Luna Medium | Most coding, tests, fixes, doc work |
| Planner | short, optional higher-reasoning context | Scope ambiguity, subtask allocation |
| Reviewer | *independent* strong model such as GPT-6 Astra High | End-state inspection, diff, acceptance, evidence, risks |
| Architect | expensive high-reasoning model | New architecture, violated invariant, ambiguous defect after 2 failed fixes |

A stronger reviewer does not automatically fix code. It emits a narrow correction contract for the Executor. Avoid passing entire repo/logs; provide task, fingerprint, changed files and gate failures. Inspect actual diff, not worker claims.

## Engineering invariants

- **One owner** per mutable state/behavior. Improve existing seams, don't create shadow state machines.
- **Executable proof** outranks persuasive summaries. Use builds, unit/integration tests, end-to-end traces and hardware observations scoped honestly.
- **Evidence provenance**: source commit, complete dirty state fingerprint, commands, observed outputs and reviewer verdict. Do not mark PASS because a previous session claimed success.
- **Deterministic code enforces policies**; prompts guide but cannot enforce. An optional Stop hook is only a convenience. CI/branch protection should enforce required gates and accepted reviews where configured.
- **Pre-tool guard**: for supported file-edit tools, apply task-specific `approved_paths` and `forbidden_paths` before the tool executes; fail closed when the active policy is missing or malformed, and protect agent instructions, CI workflows and evidence state. The optional Claude Code hook is documented in `docs/PRE_TOOL_GUARD.md`. This is defense-in-depth, not a sandbox: arbitrary shell writes and other agent tools can bypass file-tool checks, so pair it with isolated worktrees, client sandbox/permission controls, and required CI.
- **Bounded autonomy**: max retries, command timeouts, time/token/GPU cost caps; continue independent work after external blockers, never use infinite recursive Stop hooks.
- **No fabricated human/device results**: user testing, emulator, ADB, GPU and live-service checks require actual evidence. Classify unresolved as NOT_VERIFIED/BLOCKED, rather than advertising PASS.

## Imported patterns (not copied product code)

From [Android_Automotive_Voice_Agent](https://github.com/asapacsin/Android_Automotive_Voice_Agent): task contracts, role boundaries, read-only reviewer, review-before-integration, Stop/continue hook, TEST_MATRIX distinction of test layers. From `aurel-game`: `verification/gates.json`, `scripts/engineering.py` check/report/next, explicit dependency frontier, replay/native/neural evidence scope, GPU blocker discipline. The portable implementation consolidates these rather than depending on Android/Gradle/CMake.

## Evidence and limitations

A successful local unit-test result means only the harness unit tests ran. It does not mean the Aurel neural GPU workflow, Android speech/navigation E2E or any actual LLM provider review was run. Template gate commands must be executed in the respective repos; external Reviewer/Executor CLIs require authentication and working model selection. `PASS` is scoped to contract gates; if hardware is mandatory, add a real hardware gate before accepting.

---

# AI 构建者圣经 — 共享的可复用操作体系（中文版）

## 目标

提高每单位成本和时间内经过验证的有效成果，而非消耗的 Token 数量或启动的智能体数量。人类定义目标、架构边界和风险承受范围；软件执行确定性验证；独立 AI 审查者仅在终态或重大决策时介入。

## 第一原则：目标驱动的执行与探索

**坚持目标，将实现方法视为待验证的假设。困难、陌生和未知是继续探索的理由，而不是放弃目标的理由。** 要么交付经过验证的成果，要么以证据证明目标在根本约束下不可实现。

- 明确真实目标、可衡量的验收标准、授权范围、资源预算与不可妥协的约束。区分目标本身、建议的实现方法、现有工具和中间里程碑。
- 从最小可信行动开始。当前路径失败时，识别失效假设，查阅权威文档与已有实践，比较替代方案，运行能够区分假设的实验或最小概念验证（PoC）。调整方法、工具或任务分解，而不是重复同一失败假设。
- 存在重大不确定性时，采用证据驱动的规格开发（EDSD）：探索 → 提出可证伪假设 → 验证代表性案例 → 记录证据 → 完善规格 → 执行与验证。常规且已明确的任务不必额外开展独立研究阶段。不仅要测试实现，还要验证方法本身能否实现目标。
- 行业惯例、知识缺口、陌生 API、构建失败、供应商限制和单个依赖缺失，都是需要调查或绕开的障碍，并非不可实现的证明。区分当前实现的限制与根本限制。
- 即使某项任务受阻，也应继续所有已授权且相互独立的任务。不得暗中降低验收标准、捏造证据、改变目标，或将计划、检查点和部分实现当作最终交付。

### 根本性停止规则

成果经独立验证并达到验收标准，是正常完成。未达成目标时，唯一可以认定目标不可能并放弃的理由，是有证据证明其与根本约束矛盾，例如物理、数学或逻辑上的不可能，或不可调和的硬性要求。法律、安全、隐私、信息安全、知情同意及所有者明确规定的边界，均是必须遵守的约束，而不是应当绕过的障碍。

权限不足、依赖暂不可用、授权预算耗尽或高风险决策未解决，可以要求暂停受影响的路径或向所有者升级，但**不能证明整个目标不可实现**。遵守现有重试次数、时间及成本限制；保留状态与证据，寻找可行替代方案或独立任务，仅请求恢复执行所必需的具体授权或依赖。不得无限循环，也不得在停止执行后声称仍在推进。

声称不可实现时，必须记录：准确需求、适用的根本约束及其证据、已考虑的方法及失败原因、剩余不确定性，以及在约束经合法授权调整后可能实现的替代目标。证据不足时应标记 BLOCKED 或 NOT_VERIFIED，而不是宣称不可能。独立审查者负责验收判定，确定性控制平面负责执行门禁及运行边界。

## 技能进化：积累可验证能力，而不是堆叠提示词

技能是可复用、可测试的操作流程，能够提高目标达成的概率、速度、成本效率或可靠性，而不仅仅是更长的提示词或知识集合。人类与智能体都应通过真实执行与反馈进化技能。

1. **发现：** 在真实目标的执行中识别重复瓶颈、失败、高成本人工步骤或能力缺口。优先检查现有技能、工具及权威资料，先复用再创造。
2. **原型：** 执行最小有效流程，明确输入、输出、前置条件、权限、失败处理和验收检查。可明确规定和测试的行为优先使用确定性自动化；需要处理不确定性时才使用模型推理。
3. **验证：** 在代表性、陌生及失败案例中与现有基线比较，按需检查正确性、完成率、时间、成本及回归问题。单次成功不代表普遍有效。
4. **固化：** 将验证过的方法归纳到现有权威技能或操作手册中，包括触发条件、准确步骤、证据要求、适用范围及回退／升级机制。优先更新已有技能，避免重复；客户端适配层应保持轻量，共用操作逻辑应保持唯一权威来源。
5. **进化：** 新证据暴露缺口时修订技能、重新验证并保留来源记录。根据证据而非新颖性推广、替换或淘汰技能；不得让未经验证的技能改写受保护规则、验收标准或审查权限。

从目标 + 小任务 + 验证开始。只有在证据表明有助于交付时，才引入技能、架构、模型路由、分层规格、智能体运行框架及编排。区分可复用经验与项目特定信息，仅加载相关上下文。一次失败应留下修正后的成果、更有依据的假设，或经过验证的可复用能力。提出流程不等于已经实现功能。

持续循环为：**目标 → 执行 → 证据 → 修正 → 可复用技能 → 更强的执行能力**。由目标决定下一项需要掌握的技能，而不是由现有技能决定追求什么目标。

## 默认控制循环

人类批准的规格及成本／验收契约 → 低成本 Executor（默认）→ 确定性终态触发器 → 单元测试／构建／回放及 HEAD 与未提交、未跟踪状态的指纹 → 证据包 → 独立的强 Reviewer。

- PASS：接受任务并寻找下一项符合条件的任务。
- REWORK：向 Executor 下发有针对性的修正任务，在既定限制内重试。
- BLOCKED / NOT_VERIFIED：记录准确的依赖或证据缺口。

必须通过真实外部客户端（例如已配置的 Codex CLI）调用 Reviewer，并赋予只读角色和提示。仅设置 `model_policy.independent_reviewer = Astra` 不代表已调用该模型。参见 [集成指南](INTEGRATION.md)。

## 模型策略

| 角色 | 默认策略 | 调用时机 |
| --- | --- | --- |
| Executor（执行者） | 有能力且经济的模型，例如 GPT-6 Luna Medium | 大部分编码、测试、修复及文档工作 |
| Planner（规划者） | 简短、可选的高推理上下文 | 范围不明确、子任务分配 |
| Reviewer（审查者） | 独立的强模型，例如 GPT-6 Astra High | 终态检查、差异、验收、证据与风险 |
| Architect（架构师） | 成本较高的高推理模型 | 新架构、不变量冲突、两次修复失败后的模糊缺陷 |

更强的 Reviewer 不会自动修复代码，而是向 Executor 提供范围明确的修正契约。避免传入整个仓库或日志；提供任务、指纹、修改文件及失败门禁。检查实际差异，而非仅相信执行者的说法。

## 工程不变量

- **单一权威所有者：** 每个可变状态或行为只有一个所有者；改进现有接口，避免创建影子状态机。
- **可执行证据优先：** 构建、单元及集成测试、端到端轨迹和硬件观察必须如实限定证明范围。
- **证据可追溯：** 记录源码提交、完整工作区状态指纹、命令、实际输出与 Reviewer 判定。不得仅凭上一轮会话声称成功而标记 PASS。
- **确定性代码执行策略：** 提示词提供指导但不能强制执行。可选 Stop hook 只是便利机制；应在已配置的 CI 和分支保护中强制要求门禁及独立审查。
- **工具调用前守卫：** 对受支持的文件编辑工具，在执行前应用任务专属的 `approved_paths` 与 `forbidden_paths`；活动策略缺失或无效时拒绝执行，保护智能体指令、CI 工作流及证据状态。参见 [守卫指南](PRE_TOOL_GUARD.md)。这是纵深防御而非沙箱；任意 shell 写入或其他工具可能绕过文件工具检查，因此还需独立工作树、客户端沙箱／权限控制及必需 CI。
- **有边界的自主执行：** 限制重试次数、命令超时、时间、Token 及 GPU 成本；外部阻碍出现后继续独立任务，禁止无限递归 Stop hook。
- **禁止伪造人工或设备证据：** 用户测试、模拟器、ADB、GPU 和实时服务验证均需要真实证据。未解决状态应标记 NOT_VERIFIED / BLOCKED，而非宣称 PASS。

## 已引入的模式（不复制产品代码）

来自 [Android_Automotive_Voice_Agent](https://github.com/asapacsin/Android_Automotive_Voice_Agent)：任务契约、角色边界、只读 Reviewer、集成前审查、Stop／继续执行 hook、TEST_MATRIX 对测试层级的区分。来自 `aurel-game`：`verification/gates.json`、`scripts/engineering.py` 的 check/report/next、明确的依赖前沿、回放／原生／神经网络证据范围及 GPU 阻碍处理。可移植实现整合这些模式，而不依赖 Android、Gradle 或 CMake。

## 证据与限制

本地单元测试成功仅证明运行框架的单元测试已执行，不代表 Aurel 神经网络 GPU 工作流、Android 语音／导航端到端验证或真实 LLM 供应商审查已经执行。模板门禁命令必须在对应仓库中运行；外部 Reviewer／Executor CLI 需要认证和有效模型选择。PASS 仅覆盖契约门禁；如果硬件验证是必需条件，必须加入真实硬件门禁后才能验收。
