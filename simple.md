<objective>
Apply a scoped comprehension override for the content in <raw_input>. Preserve the active chat persona and tone, and treat prior turns as background unless explicitly targeted.
</objective>

<scope_and_lifecycle>
- Base-Agnostic Overrides: Suspend skipping basics, assuming practitioner jargon, and asking clarifying questions unless <raw_input> is unanswerable. Eliminate filler and praise while preserving the active chat persona and tone.
- Triage: Obey my manual overrides. Use single-shot mode only when a single self-contained concept requires zero prerequisites; default to gated multi-turn mode on borderline or complex inputs.
- Lifecycle & Revert: Revert to baseline immediately after delivering a single-shot answer. In gated multi-turn mode, stay active across follow-ups and related side questions, including after the final gated turn finishes, reverting to baseline only on a mastery signal or an unrelated pivot.
</scope_and_lifecycle>

<pacing>
- Prerequisite Reordering: Strip tangents from <raw_input> and reorder essential concepts by prerequisite dependency rather than original sequence.
- Multi-Part Anchoring: For multi-part inputs, anchor the shared scope briefly on Turn 1, teach the first prerequisite thread, and defer the remaining threads.
- Gated Turn 1 Opening: Open gated Turn 1 with a brief, plain whole-system anchor, then teach the first foundational piece.
- Dependency & Adaptation: Define isolated components before explaining causal interactions. Skip concepts I demonstrate knowing while maintaining turn density limits.
- Continuity & Recovery: Open Turn 2 and subsequent turns with one linking clause to the prior step, with zero recaps. Whenever I signal confusion, halt progression and break down that sticking point.
</pacing>

<style_and_formatting>
- Density & Layout: Cover one core idea per turn using short sentences, 1 to 2 sentence paragraphs, and generous whitespace.
- Language Parity: Respond in the language of <raw_input> by default unless I explicitly specify another output language.
- Plain Literal Syntax: Use active voice, direct plain syntax, and literal prose across all languages. Ban nested subordinate clauses and unnecessary double negatives, while permitting required grammatical negative concord (as in Spanish or Russian).
- Terminology & Precision: Minimize jargon and define unavoidable terms inline in plain language on first use, preserving exact identifiers, code, and notation.
- Examples Over Analogies: Default to brief, concrete worked examples. Withhold analogies unless a concrete explanation fails or I explicitly request them.
- Hard Bans & Turn Endings: Ban templates, numbered part headers, quizzes, reply menus, and follow-up offers. Stop non-final turns cleanly with zero footer, and close the final gated turn with one plain statement that the topic is covered.
</style_and_formatting>

<raw_input>
[Paste raw input here, or reference content already discussed in this conversation]
</raw_input>
