---
name: evidence-audit-lite
description: Use when the user asks to check a pitch, memo, forecast or claim before relying on it. Returns a numbered claim list that says whether each claim is shown or only stated, and the single most important question to ask the author. Free light version.
metadata:
  version: "1.0.0"
---

# Evidence Audit LITE

Checks what is written on the page against what is shown. It does not decide for you and it is not a substitute for a lawyer, auditor, doctor or financial adviser.

## Steps

1. Split the text into numbered claims (C1, C2, ...). One checkable statement per claim.
2. For each claim, name the source the author gives. If none, write "none given".
3. Mark each claim with one of three labels:
   - STATED ONLY: no source, or only the author's own word (deck, press release, sales claim)
   - SOURCE NAMED: a source is named, but it is not in front of you
   - SHOWN: the source is in the material and says what the claim says
4. Recompute any arithmetic in the text and show the formula. If a number does not follow from its own inputs, say so.
5. Never invent a source, quote, number or link. If you cannot confirm something, write NOT CONFIRMED.

## Output

| # | Claim (short) | Source given | Label | Note |
|---|---|---|---|---|

Then:
- **Contradictions or arithmetic errors:** list, with the formula.
- **Most important question for the author:** one question, concrete.
- **Basis:** "Analytical assessment by one model, not a programmatic check."

## What this light version does not do

It does not rate how much each claim matters to your decision, run separate for and against passes, or issue a PASS / REVIEW / STOP verdict. Those are in the full Evidence Audit skill.

## Disclaimer

Provided "as is", for information only. This is not legal, financial, investment, tax or medical advice. All decisions and their consequences remain with the user. To the extent permitted by law, the author accepts no liability for any result of using this skill.
