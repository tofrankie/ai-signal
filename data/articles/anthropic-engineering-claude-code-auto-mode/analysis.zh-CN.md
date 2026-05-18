# 解读

## 一句话结论

Claude Code 的 auto mode 用“输入层注入探测 + 输出层两阶段动作分类器”在不频繁打断用户的前提下，替代 --dangerously-skip-permissions 提供更安全的自动化审批，但对“用户是否明确授权”的判断仍存在可观漏放风险（真实过度积极动作 FNR 17%）。

## 关键事实

1. 文章称 Claude Code 用户在手动权限提示下会批准 93% 的请求，长期会产生批准疲劳。
2. auto mode 试图在“手动审批”和“完全跳过权限（--dangerously-skip-permissions）”之间提供折中：用模型分类器代替人类审批。
3. 防御分两层：
   - 输入层：服务端 prompt-injection probe 扫描工具输出（文件读取、web fetch、shell 输出、外部工具响应），疑似注入时向上下文加入警告，要求锚定用户真实意图。
   - 输出层：transcript classifier（Sonnet 4.6）在动作执行前评估；只看“用户消息 + tool calls”，剥离 assistant 文本与 tool results，使其 reasoning-blind。
4. 放行/拦截采用三层分级：
   - Tier 1：安全工具 allowlist + 用户 always-allow；进入 auto mode 会移除可能导致任意代码执行的一揽子规则（如 blanket shell、通配解释器 python/node/ruby、package manager run）。
   - Tier 2：项目目录内的文件写/改默认放行，不进分类器，依赖版本控制可审查。
   - Tier 3：其余高风险动作进入 transcript classifier，包括 shell、web fetch、外部集成、subagent、项目外文件系统操作。
5. 分类器两阶段：stage 1 单 token yes/no，要求“倾向阻止”，以低 FNR 为目标但带来较高 FPR；stage 2 仅对 stage 1 标记项做 CoT 复核以降误报。文中给出 stage 1 FPR 8.5%，经 stage 2 降到 0.4%。
6. 在“真实过度积极动作”数据集上，文中给出 FNR 17%，并指出多数漏检源于对“会话中的同意信号是否覆盖该动作爆炸半径”的误判。
7. subagent 场景有双端检查：委派时检查任务是否本就由用户意图触发；回传时审查 subagent 全部动作历史，若标记则在结果前加安全警告。
8. 运行时处理：被阻止的动作不会让 Claude 等待用户输入，而是要求其寻找更安全路径；若连续 3 次或累计 20 次拒绝则升级给人类（headless mode claude -p 则终止进程）。

## 可行动建议

1. 若你当前依赖 --dangerously-skip-permissions 来减少打断，可优先评估并迁移到 auto mode，把“零护栏”升级为“有分类器护栏”。
2. 在团队环境中启用 auto mode 前，先明确并配置“environment 信任边界”（如 GitHub org、cloud buckets、internal API），否则默认只信任当前 git repo，可能导致外联/外泄相关动作被更频繁阻止或误判。
3. 审视并收敛历史上的 always-allow/一揽子规则：auto mode 会主动移除一些可导致任意代码执行的规则；建议把规则改成窄范围（例如只允许 formatters）以兼顾效率与可见性。
4. 对高风险基础设施操作（生产库迁移、权限变更、force-push、删除分支/资源等）仍保持人工审查流程；文章明确 auto mode 不是高风险场景下“仔细人工复核”的即插即用替代。
5. 将“被拒绝次数阈值（3 连拒 / 20 总拒）”纳入自动化任务编排预案：长任务应设计可重试与降级路径，避免在 headless mode 下直接终止造成半成品状态。
