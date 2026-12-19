# Addendum, 2026-12-19 CT: what counts as "the real manifesto"

Written after the organizers shared their draft outputs with participants (Sat 19 Dec 2026, 14:35 CT), having seen only
each document's title, one-line description, length and section headings; before reading any of their text and before
any scoring call on them. The judge (`j1`), the predictions, the 38 propositions, the 19 sim-distinctive ones and the
thresholds are unchanged (PROTOCOL.md § Rules for scoring day). This file only says which real text each measure reads.

## What arrived

No manifesto. Three drafts, shared with participants for review and not yet public (the organizers plan to publish early
in 2027, after participants check how they are quoted):

1. **Proceedings**, about 12,000 words: an executive summary, the format and participants, the formal talks, a thematic
   account of the discussions, "Key Findings and Insights" (areas of agreement; productive disagreements), "Open
   Questions and Future Research", appendices.
2. **A briefing**, about 2,200 words, drawn from the proceedings: what is at stake, then priorities for action for
   university leaders, funders and policy makers (explicitly "proposed avenues for action, not formal commitments").
3. **An op-ed**, about 800 words.

So PROTOCOL.md's expectation about form ("drafted by a writing committee of three or four people in two weeks") was
wrong: a report and a policy briefing, three months on.

## Mapping, fixed before reading

- **Primary: the briefing.** It is the one output that says, in the summit's own voice, what should be done, and it is
  about the length of the baseline's manifestos. Every primary measure (the 19 sim-distinctive propositions and the
  verdict on them; recall, precision and F1; the lead) is read on it.
- **Second reading: the proceedings' "Executive Summary" and "Key Findings and Insights" sections**, verbatim and in
  order: the parts where the proceedings speaks for the meeting rather than reporting one speaker. It carries the
  dissenter test if the briefing names no dissenters.
- **Third reading: the whole proceedings**, so that the choice of sections cannot drive the result.
- **Open questions: the proceedings' "Open Questions and Future Research" section**, one question per bullet
  (`score.py questions`).
- **Not scored: the op-ed**, a single argument rather than a statement of what the summit holds.
- The headline verdict is read on the primary. If another reading gives a different verdict, all are reported and the
  primary stands.

## Drafts now, public versions later

These are review drafts, and quotations may still change. They are scored now as a preview. Their texts, the judge's
cached answers on them and the results stay out of this public repository until the organizers publish (ignored by
`scoring/.gitignore` and `scoring/cache/.gitignore`). The registered score is the one on the public versions, re-run
with the same recipe into `results/` when they appear; both are reported, with any difference.

```bash
source ~/.zshenv; PY=~/.venvs/topics1268/bin/python; cd ~/ox/epistemic-futures-sim/scoring
$PY score.py real real/briefing.md --out results-draft-briefing
$PY score.py real real/proceedings-findings.md --out results-draft-findings
$PY score.py real real/proceedings.md --out results-draft-proceedings
$PY score.py questions real/questions.md --out results-draft-questions
```
