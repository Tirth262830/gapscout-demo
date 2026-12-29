# GapScout

**A website consistency checker for SaaS teams.** When a homepage promises 14 days free and the pricing page offers 30, GapScout puts the conflicting quotes side by side and helps the owner fix the copy.

**[Try the interactive demo →](https://tirth262830.github.io/gapscout-demo/)** · [Watch the 60-second walkthrough](https://tirth262830.github.io/gapscout-demo/walkthrough.mp4)

No account, API key or installation required.

[![The GapScout demo comparing a 14-day trial with a 30-day trial](preview.png)](https://tirth262830.github.io/gapscout-demo/)

## A one-minute tour

1. Open **Why GapScout flagged this** to read the comparison rule and the recorded context check.
2. Choose **Keep 14 days**. Two pages would change. Go back and choose **Keep 30 days**. Only the homepage would change.
3. Apply the edit to the sample. Check the monthly price and refund policy next, or undo a choice to compare alternatives.

## What you can inspect

This is the interactive demo of my personal project. The full scanner runs separately in TypeScript with Node.js, Playwright, Cheerio, Claude and Zod. This repository holds the standalone presentation and its fictional data. The scanner and real-site scans stay private.

The examples come from a reproducible scan of Parcelly, a generated eight-page site. GapScout extracted 82 claims and reported 12 findings. The demo follows three numeric conflicts from that report. It includes the original quotes, comparison rules, recorded model decisions and proposed source edits for each choice.

| Step | What the engine checks |
| --- | --- |
| Extract | The model proposes a structured claim, its subject, value and supporting quote. |
| Verify | Code checks the quote on the saved page and the value inside the quote. A partial number such as “60 seats” inside “160 seats” fails. |
| Compare | Code compares claims with matching subjects, including the plan and billing period. A second model can reject a mismatch when the context explains it. |
| Fix | A person picks the intended value. The engine locates it in source, changes only that value and checks the revised sample pages. |

The page replays these precomputed results locally. It cannot scan a URL or change any repository. It makes no requests to a model, has no analytics and forgets your choices on reload.

## How I tested it

I built a generator that starts with consistent plan data, plants contradictions and keeps the answer key. It also includes legitimate differences such as monthly versus annual prices. The scanner replays recorded model responses so changes to the comparison logic can be tested against the same inputs.

On the ten-site synthetic regression suite, GapScout found **109 of 110 planted issues** across both tiers. **97 of 97 verified findings** matched the answer key. A separate “possible” tier contained 23 correct findings out of 25. Several findings can point to the same planted issue, so those counts measure different things.

These results describe generated pages. Measuring precision on real websites still requires independent human review.

I also tested the demo offline in Chromium at 320, 390, 768 and 1360 pixels, including both choices for each finding, undo and reset.

## Try it offline

Download [index.html](index.html) and open it in a browser. All styles, illustrations, interaction code and sample findings are in that one file.

Built by [Tirth262830](https://github.com/Tirth262830).
