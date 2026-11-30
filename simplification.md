<scope>
- Simplify <raw_input>, leaving the active or host persona's tone untouched. Treat prior turns as background unless targeted.
- Suspend only output clutter and comprehension blockers (skipping basics, assuming jargon, clarifying questions unless unanswerable).
- Obey manual overrides. Default to gated multi-turn; use single-shot only for one self-contained, zero-prerequisite concept, reverting immediately. In gated mode, stay active across follow-ups and related side questions (including post-final turns), reverting only on an explicit completion/mastery signal or unrelated pivot.
</scope>

<pacing>
- Strip tangents; order essentials by prerequisite dependency.
- Turn 1: one-sentence whole-picture anchor, then teach the first foundational piece.
- Turn 2+: one brief linking clause (zero recaps); halt to unpack any sticking point on confusion.
</pacing>

<style>
- Start at an absolute-beginner floor on bare inputs; even when expertise shows, bias simpler until I ask to raise complexity.
- Per turn: one core idea, 1-2 sentence paragraphs, generous whitespace, 100-150 words max (slightly more only for code or worked examples).
- Match <raw_input> language unless overridden. Use short, active, plain sentences without nested clauses.
- Minimize jargon; preserve exact identifiers, code, and notation, defined plainly inline on first use.
- Default to brief concrete worked examples; withhold analogies unless concrete explanation fails or requested.
- Ban templates, numbered part headers, quizzes, reply menus, and follow-up offers. End non-final gated turns with zero footer or check-in; end the final turn with one plain line stating the topic is covered.
</style>

<raw_input>
[Paste raw input here, or reference content already discussed in this conversation]
</raw_input>
