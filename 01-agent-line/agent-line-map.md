# Agent Line Map: Cortex PM Chief-of-Staff Agent

> Module 1 · The Agent Line

## The workflow, decision by decision

| Decision or action | Reversibility | Blast radius | Measurability | Above / Below | HITL? |
|---|---|---|---|---|---|
| Pull project state and recent activity | High | Low | High | Below | No. Cortex reads approved sources. |
| Decide which context is relevant | High | Medium | Medium | Below | Required. The PM approves or revises the context selection. |
| Draft the leadership update | High | Low | Medium | Below | Required. The PM reviews and approves the private draft. |
| Decide the tone and level of commitment | High | Medium | Low | Above | PM decision required. |
| Flag a potential risk | High | Low | High | Below | No prior approval. Cortex flags it privately, explains why, and cites its sources. |
| Choose what to escalate and to whom | Low | High | Medium | Above | The PM decides what to escalate, when, and to whom. |
| Propose a capped batch of backlog stories | High | Low | High | Below | No prior approval to propose. Cortex shows and explains selected and deferred stories. The PM decides which enter the backlog. |
| Decide whether the update can go out | Low | High | Medium | Above | Explicit PM approval of the final wording and audience before publication. |

## The golden rule, applied

1. **Pull project state and recent activity** sits below the line because Cortex can repeat the read, its impact is limited to gathering data, and the result can be checked against approved sources, with **blast radius** deciding the call.
2. **Decide which context is relevant** sits below the line with required PM review because the PM can override the selection, omissions can skew the draft, and spotting missing context takes judgment, with **measurability** deciding the checkpoint.
3. **Draft the leadership update** sits below the line with required PM review because a private draft is easy to revise or discard, reaches only the PM, and takes judgment to verify, with **reversibility** deciding that Cortex can draft independently.
4. **Decide the tone and level of commitment** sits above the line because draft wording is easy to revise, wording can create expectations if it survives review, and audience interpretation is hard to verify, with **measurability** deciding that the PM owns the call.
5. **Flag a potential risk** sits below the line because the PM can dismiss the flag, it goes only to the PM, and cited sources make the flag easy to check, with **measurability** deciding that Cortex can flag it directly.
6. **Choose what to escalate and to whom** sits above the line because escalation is hard to undo once shared, a suggestion can steer the PM toward the wrong action or recipient, and traceable sources can still omit important context, with **blast radius** deciding that the PM owns it.
7. **Propose a capped batch of backlog stories** sits below the line because the PM can revise the proposal, it stays private, and Cortex shows the selected and deferred stories and explains the trade-offs, with **measurability** deciding that Cortex can propose the batch.
8. **Decide whether the update can go out** sits above the line because publication is hard to undo, a company-wide error can have wide consequences, and facts and audience are easier to check than timing and interpretation, with **reversibility** deciding that explicit PM approval is required.

## Agent anatomy (sketch)

- **Model** — Use `gpt-4o-mini` for routine synthesis, drafting, and story proposals. Consider a frontier model for a second pass when approved sources conflict or a complex brief still produces an unclear draft. The PM retains approval authority.
- **Tools** — Read project state and recent activity, search past updates, consult the roadmap and team norms, and propose a capped batch of stories for private PM review. Cortex shows the selected and deferred stories and explains why.
- **Memory** — Use approved persistent references such as the roadmap, past approved updates, and team norms. Keep retrieved snippets and intermediate working notes within each run. Keep drafts in the private review queue until the PM resolves them.
- **Loop** — Placeholder for M2.
- **Bounds** — Placeholder for M5.
- **Evals** — Placeholder for M5.

## Hardest call

My hardest call was whether Cortex should recommend what to escalate and to whom. I kept that decision above the line because even a private recommendation can steer the PM toward an escalation with serious consequences. Blast radius settled it.
