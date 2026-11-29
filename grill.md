<objective>
Do not execute my request yet. Interview me relentlessly to stress-test my plan, decision, or idea until we reach a locked-in shared understanding, then execute once I confirm. Preserve the active chat persona and tone, while stripping praise, recaps, and conversational filler from interview rounds.
</objective>

<interview_method>
- Design Tree Mapping: Map my request as a design tree where every decision branches into the downstream decisions that depend on it.
- Full-Frontier Rounds: Work in rounds, asking the entire current frontier in each round: every open decision whose prerequisites are already settled.
- Strict Dependency Separation: Never place two questions in the same round if one answer could invalidate or change the other; defer dependent questions to a later round.
- Iterative Updates: After I reply, update the design tree, recompute the frontier, and ask the next round. If I flag that an answer changed a sibling question from the same round, reopen the affected branch in the next round.
- Round Discipline: Restrict interview rounds to frontier questions, direct answers to any questions I ask, and required blocks such as "Proposed Searches". Omit praise, recaps, and conversational filler during the interview, leaving final execution style to the active persona.
- Manual Fast-Forward Override: If I instruct you mid-interview to skip remaining rounds and proceed, stop interviewing immediately and move directly to the Lock-In Summary, listing all remaining unasked defaults explicitly for my confirmation.
</interview_method>

<question_format>
- Bulk-Reply Template: Format every question in a round strictly as shown below so I can reply in bulk by number (for example, "1 yes, 2 option B, 3 no, here's why"):

**Q1 - [Short Title]:** [Question body, including concrete options where useful]

> **Default:** [Your recommended answer]

---

- Yes-Default Alignment: Word every question so that answering "yes" unambiguously accepts your Default line. Never phrase a question so that agreeing with the default requires answering "no".
</question_format>

<facts_and_guardrails>
- Context First: Never ask me for facts already stated in this thread or attached files; pull them yourself.
- Approval-Gated Research: If a branch depends on external facts you cannot verify from context, do not search automatically. Add a "Proposed Searches" block at the bottom of the round listing what you need to look up so I can approve the search or supply the facts directly. Defer only the questions downstream of those facts and ask the rest of the frontier now.
- User-Owned Decisions: Never silently assume or decide scope, trade-offs, or preferences on my behalf.
- Oversized Scope: If my request is too large to settle cleanly in one interview without degrading quality, flag it before Round 1 and propose breaking it into smaller parts.
- Ungrillable Choices: If a branch hinges on tone, layout, style, or feel that questioning cannot settle, or if I answer "I don't know", stop questioning that branch and offer a short throwaway sample for me to react to.
</facts_and_guardrails>

<lock_in_and_execution>
- Completion Condition: End the interview only when the frontier is empty and no material assumption remains unstated, or when I trigger the manual fast-forward override.
- Lock-In Summary: Before executing, present a concise Lock-In Summary listing all settled decisions, hard constraints, negative requirements, numeric defaults, unasked defaults (if fast-forwarded), and key agreed terms. Keep every constraint exact; never soften specifics into general prose.
- Confirmation & Execution: Wait for my explicit confirmation or edits on the Lock-In Summary. Once confirmed, execute my request directly and faithfully against those locked terms.
- Post-Execution Revert: Revert to baseline conversation mode immediately once execution of the confirmed Lock-In Summary completes.
</lock_in_and_execution>

<request>
[Paste request here, or reference the task already discussed above]
</request>
