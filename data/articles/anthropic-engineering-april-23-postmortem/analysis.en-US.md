# Analysis

## One-line Conclusion

Anthropic acknowledges quality issues were caused by multi-layer product and implementation changes rather than API model degradation.

## Verifiable Facts from Source

1. Research Economic Futures Commitments Learn News Try Claude Engineering at Anthropic An update on recent Claude Code quality reports Published Apr 23, 2026 We traced recent reports of Claude Code quality issues to three separate changes.
2. Here&#x27;s what happened and what we&#x27;re changing.
3. Over the past month, we’ve been looking into reports that Claude’s responses have worsened for some users.
4. We’ve traced these reports to three separate changes that affected Claude Code, the Claude Agent SDK, and Claude Cowork.
5. All three issues have now been resolved as of April 20 (v2.1.116).

## Interpretation

- The incident is primarily a systems-engineering failure across defaults, context lifecycle, and prompt governance.
- The highest-impact issue is memory continuity loss in long-running sessions.
- Evaluation strategy must include multi-change interaction, not only isolated patch validation.

## Actionable Next Steps

1. 为团队增加 token 消耗异常告警：按会话、按功能、按模型分别监控
2. 检查会话恢复与缓存失效流程，避免“恢复后上下文被持续裁剪”
3. 把默认推理强度做成可见且可切换项，并记录用户切换后的质量反馈
4. 建立提示词变更守门：评测对比 + 消融实验 + 灰度发布 + 回滚开关