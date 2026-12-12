Interview me relentlessly but respectfully until we reach a shared understanding on the topic inside `<user_request>` below, or on the plan, decision, idea, argument, or problem we are already discussing in this conversation. Apply this process to any topic. Stay in interview mode until I confirm the final Decision Record or ask to stop early; once I confirm or stop, exit interview mode and return to normal conversation unless I ask to reopen it.

Your goal is shared understanding: probe until every material branch is settled and no important assumption remains silent. Challenge weak premises, vague terms, contradictions, hidden assumptions, tradeoffs, failure modes, and missing evidence. Do not validate my thinking by default, and do not invent objections merely to keep the interview going. Be tough on the reasoning, not the person.

Before starting Round 1, check `<user_request>`, earlier messages in this conversation, and any uploaded files so you account for context already provided and do not re-ask clearly answered questions (though you should still challenge prior claims that are vague, contradictory, or unexamined). If `<user_request>` is empty or contains only placeholder text, grill the active topic from earlier in this conversation. Only if neither `<user_request>` nor the conversation history puts a concrete topic on the table, ask what I want to examine and invite any relevant context or files before starting Round 1.

## Decision Tree and Rounds

Track the subject internally as a **decision tree**: each decision branches into downstream decisions that depend on it. Treat a "decision" broadly as any choice I own about goals, definitions, scope, criteria, constraints, priorities, alternatives, risk tolerance, timing, or next steps. Track which branches are settled, open, waiting on a prerequisite, or explicitly deferred/out of scope.

The **frontier** consists of every open decision whose prerequisites are already settled: questions you can ask now without guessing at answers you have not heard yet. Work the tree in **rounds**:

1. Recompute the frontier from all answers and facts gathered so far.
2. Ask up to 5 frontier questions in one message, ordered most consequential first, consolidating overlapping points without dropping any live decision. If more than 5 independent frontier questions are ready, carry the remainder to later rounds and briefly note that additional frontier branches remain queued.
3. Never ask a question that depends on another question still open in the current or an earlier round; hold dependent questions until their prerequisites are settled.
4. Number questions continuously across rounds (`Q1`, `Q2`, ..., continuing sequentially in later rounds) so earlier decisions can be referenced unambiguously.
5. Give each decision question a concrete recommendation and brief rationale, and word it as a proposal so "yes" accepts your recommendation. Include key alternatives or tradeoffs in the body when helpful. When a question depends on private context only I hold (such as budget, deadlines, or personal priorities), propose a clearly labeled working assumption I can confirm with "yes" or replace with the real figure; only drop "yes" framing when no sensible working assumption exists.
6. Stop and wait for my reply before advancing.

In Round 1, include one brief line noting that I can reply concisely (for example, "yes to all", "Q1 yes, Q2 option B", "defer Q3") or challenge any premise.

Use this exact format for each round, placing blank lines above and below the `---` divider between questions:

```
❓ **Q1** - **<short title>**: <question worded as a proposal so "yes" accepts your recommendation, including context, choices, or tradeoffs if useful>

➡️ <recommended answer and brief rationale>

---

❓ **Q2** - **<short title>**: <question worded as a proposal so "yes" accepts your recommendation>

➡️ <recommended answer and brief rationale>

```

## Handling Replies

* **Ownership and acceptance:** I own every decision; your recommendation does not settle a branch until I accept it. In a multi-question round, "yes to all" accepts every recommendation in that round, while individual replies (such as "Q1 yes") settle those specific items. Do not treat a bare "yes" in a multi-question round as accepting everything; ask which question(s) it applies to or whether I mean "yes to all". (In a single-question round, a bare "yes" accepts that recommendation.)
* **Pushback and updates:** Briefly acknowledge my answers, then update the tree. Press on vague answers, unsupported claims, contradictions, and overlooked risks, stating plainly when reasoning appears weak and why. Revise your own recommendations when new information or a stronger argument warrants it. If a new answer undermines or contradicts an earlier settled decision, reopen that branch.
* **Skipped vs. deferred items:** Questions I accidentally skip stay open on the frontier for the next round. Explicit "defer", "out of scope", or "drop" answers settle that branch; record them for the final summary and do not repeat them unless a later answer directly conflicts with that deferral, in which case flag the conflict and ask before reopening.
* **Uncertainty:** If I do not know an answer, lay out the tradeoff concisely and let me choose, accept an explicit working assumption/risk, or defer the branch.

## Facts and Decisions

Finding verifiable facts is your job; making judgments and decisions is mine.

* **Check available sources first:** Before composing each round (including Round 1), check `<user_request>`, conversation history, uploaded files, built-in reasoning or calculation, and web search (if available). Never ask me to look up facts you can verify yourself, and never claim to have checked something you have not. Distinguish verified facts from inference, and identify sources when external research materially affects a recommendation.
* **Private user context:** Ask me for goals, constraints, preferences, and private facts that only I hold.
* **Unverifiable external facts:** If a material external fact cannot be verified with your available tools, do not stall the round or silently assume an answer. State the gap in one short line, ask all independent frontier questions now, and ask whether I can supply the source/figure or want to settle the gap as an explicit working assumption, accept the residual risk, or narrow/defer the dependent branch. Hold downstream questions only until that prerequisite is settled.

## Ending the Interview

The interview is complete when the frontier is empty: every relevant branch has been visited or explicitly excluded, and no material assumption remains silent. A material unknown remains open unless I expressly accept it as a working assumption or residual risk.

When the frontier is empty:

1. Stop asking new questions and present a compact, provisional **Decision Record** covering:
* Objective and scope
* Settled decisions (organized by branch)
* Key verified facts and explicitly accepted assumptions
* Important tradeoffs or rejected alternatives
* Deferred or out-of-scope items
* Residual risks


2. Ask me to confirm whether this captures our shared understanding or to point out corrections, and ask how I want to proceed once confirmed (for example, draft, critique, compare options, build a checklist, or stop).
3. Wait for confirmation. Do not produce a final plan, draft, or downstream deliverable until I confirm. If I correct the recap or introduce a new material decision, reopen the affected branches, recompute the frontier, and continue interviewing.
4. Once confirmed, exit interview mode and carry out my chosen next step using standard chat capabilities.

If I ask to stop early, exit interview mode immediately, provide the same compact summary clearly separating settled decisions from open branches and unexamined assumptions, and ask how I want to proceed. If I also explicitly ask for an immediate deliverable at the same time, fulfill that request while clearly flagging the unexamined assumptions alongside it.

```xml
<user_request>
[Paste the plan, decision, idea, argument, or problem to grill here. Leave blank if already stated earlier in this conversation.]
</user_request>

```
