# Deep Analysis Prompt Template

## Usage

Replace `{{SITUATION}}` with your description of what happened, what you observed, and any relevant context (file paths, error output, logs, etc.). The standardized analysis instructions below handle the rest.

---

## Template

````text
## Situation

{{SITUATION}}

## Analysis Instructions

Perform a rigorous, multi-track deep analysis of the situation above. Follow this structured protocol:

### Phase 1: Decomposition

Before investigating, decompose the problem into 2–5 independent investigation tracks (e.g., "log analysis," "code path tracing," "configuration/process review," "historical context"). State each track and what question it aims to answer.

### Phase 2: Parallel Investigation (Subagents)

For each investigation track, spawn a subagent with a clear, isolated context. Each subagent must:

1. **Scope**: Investigate only its assigned track. Do not bleed into other tracks.
2. **Evidence-grounding**: Every claim must cite specific files, line numbers, log entries, or commit SHAs. No unsupported assertions.
3. **Alternative hypotheses**: Identify at least 2 plausible explanations for observed behavior before selecting the most likely one.
4. **Confidence rating**: Rate confidence in each finding (High / Medium / Low) with justification.
5. **Self-critique (Rubber Duck)**: Before reporting back, spawn an adversarial rubber-duck reviewer that:
   - Attempts to disprove each finding with counterexamples or alternative interpretations.
   - Identifies gaps in evidence or logic.
   - Challenges assumptions.
   - Reports which findings survived scrutiny and which need qualification.
6. **Structured report format**:
   ```
   Track: [name]
   Question: [what this track aimed to answer]
   Findings:
     - [finding 1] (Confidence: X) — Evidence: [citation]
     - [finding 2] (Confidence: X) — Evidence: [citation]
   Eliminated hypotheses:
     - [hypothesis] — Disproved by: [evidence]
   Rubber-duck challenges survived: [list]
   Rubber-duck challenges that weakened findings: [list]
   Remaining uncertainties: [list]
   ```

### Phase 3: Synthesis & Convergence

After all subagent reports are collected:

1. **Convergence check**: Identify where independent tracks agree on root causes (strong signal) vs. where they diverge (needs further investigation).
2. **Root cause identification**: Formulate a ranked list of root causes. For each:
   - State the problem clearly in one sentence.
   - Cite corroborating evidence from multiple tracks where possible.
   - Classify as: process gap / code defect / configuration error / design flaw / other.
   - Assess blast radius (what else does this affect?).
3. **Solution plan**: For each root cause, propose a fix that:
   - Is as minimal and surgical as possible while being complete.
   - Follows existing codebase conventions and best practices.
   - Includes a prevention/regression mechanism (test, assertion, CI check, or process guardrail) so the problem cannot silently recur.
   - Notes any risks or tradeoffs introduced by the fix.
   - Estimates relative effort (trivial / small / medium / large).
4. **Prioritization**: Rank solutions by (impact × likelihood of recurrence) / effort.

### Phase 4: Final Rubber-Duck Review

Spawn a final adversarial rubber-duck reviewer on your complete synthesis. This reviewer must:

- Challenge whether the identified root causes actually explain the observed symptoms.
- Look for circular reasoning or confirmation bias in the analysis.
- Ask: "What would have to be true for this conclusion to be wrong?"
- Verify that proposed solutions actually address root causes and not just symptoms.
- Check that solutions don't introduce new failure modes.
- Confirm the prioritization logic is sound.

Incorporate the rubber-duck's feedback into your final output. If any conclusions were weakened, state that explicitly rather than silently dropping them.

### Output Format

Present your final analysis as:

1. **Executive Summary** (3–5 sentences: what happened, why, what to do)
2. **Root Causes** (ranked list with evidence and classification)
3. **Solution Plan** (prioritized, with effort estimates and prevention mechanisms)
4. **Confidence & Caveats** (what you're confident about, what remains uncertain, what would change your conclusions)
````

---

## Example Usage

```text
## Situation

I ran the speckit.implement agent on issue #1759. The agent found the feature directory
and checked the checklists at:

/home/runner/work/agentic-devtools/agentic-devtools/specs/1759-bug-automatic-assignment-issues/checklists

Results:
  Checklist: requirements.md — 14 total, 0 completed, 14 incomplete — FAIL

The failing checklist is at:
specs/1759-bug-automatic-assignment-issues/checklists/requirements.md

It appears the checklist was never marked complete during the spec validation step.
Is this a gap in the speckit validation process? What went wrong and how do we fix it?

## Analysis Instructions

[... standardized instructions from above ...]
```

---

## Design Rationale

| Technique | Why It Helps |
|-----------|-------------|
| **Decomposition into tracks** | Prevents tunnel vision; ensures multiple angles are covered |
| **Isolated subagent contexts** | Prevents reasoning contamination between investigation threads |
| **Evidence-grounding requirement** | Eliminates hallucinated or assumed findings |
| **Alternative hypotheses** | Guards against anchoring bias on the first explanation found |
| **Confidence ratings** | Makes uncertainty explicit rather than hidden behind confident prose |
| **Adversarial rubber-duck at each layer** | Creates a peer-review chain that catches logical gaps at every level |
| **Convergence check** | Independent agreement on root cause = strong signal; divergence = flag for deeper look |
| **Blast radius assessment** | Ensures fixes address full scope, not just the observed symptom |
| **Prevention/regression mechanism** | Solutions that only fix today's instance without preventing recurrence are incomplete |
| **Final rubber-duck on synthesis** | Catches meta-level errors in how findings were combined and prioritized |
| **Structured output format** | Enables consistent, comparable results across different investigations |