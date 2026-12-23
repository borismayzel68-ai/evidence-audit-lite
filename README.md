# Evidence Audit LITE

Use this skill when you are about to rely on a pitch, memo, forecast, vendor claim or AI answer and want to see what it actually shows and what it only states.

## Install

```
npx skills add borismayzel68-ai/evidence-audit-lite
```

Or copy `skills/evidence-audit-lite/SKILL.md` into your agent's skills folder. Works with Claude, Claude Code, Cursor and other agents that read SKILL.md.

## What you get

- a numbered list of the claims the document makes
- the source the author gives for each one, or "none given"
- one plain label per claim: stated only, source named, or shown
- arithmetic that does not follow from its own inputs, with the formula
- the single most important question to ask the author

Nothing is invented. What cannot be confirmed is marked NOT CONFIRMED.

## Example

Input: "Our pilot cut processing time by 40% and the market is worth 2 bn."

| # | Claim | Source given | Label |
|---|---|---|---|
| C1 | Pilot cut processing time by 40% | none given | STATED ONLY |
| C2 | Market is worth 2 bn | none given | STATED ONLY |

Most important question for the author: "Which pilot, how many cases, and what was measured before and after?"

## Full version

The light version does not weigh claims against your decision, argue for and against, or give a verdict. The full Evidence Audit skill does, and ends with PASS, REVIEW or STOP by fixed rules: https://www.agensi.io/skills/evidence-audit

## Disclaimer

Provided "as is", for information only. Not legal, financial, investment, tax or medical advice. All decisions and their consequences remain with the user. To the extent permitted by law, the author accepts no liability for any result of using this skill.
