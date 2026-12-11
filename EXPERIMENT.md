# JevSlop — Frozen Experiment Protocol

This protocol freezes the evaluation rules prior to inspecting outcomes so the rubric and classification policy cannot be tuned post hoc.

## Research Question

Can TypeSafe Jev produce a useful whole-article writing-quality judgment alongside eight transparent detail signals using only `{ title, body }` and the frozen rubric in [SPEC.md](SPEC.md)?

This experiment evaluates writing quality, not AI authorship: human prose can score poorly, and well-edited AI-assisted prose can score well.

## Article Groups

Select and record candidate URLs before inspecting any Jev output:

- **Group A — Known AI-heavy**: Two existing `note.com` articles by the author known to be written predominantly with AI assistance (record provenance externally; never pass to Jev).
- **Group B — Human control**: 3–5 articles with strong independent evidence of human authorship, preferably published before late 2022 (fame alone is not sufficient provenance).
- **Group C — Current unknown (optional)**: 2–3 recent articles whose AI involvement is unknown; treat as unlabelled observations rather than human ground truth.
- **Group D — Self-test**: The finished article reporting this experiment, evaluated once without modifying the rubric afterward.

## Blinding and Frozen Analysis

- **Jev state**: Pass `{ title, body }` only (`stateMode: "title-and-body"`, rubric `overall-v1-title-body`, authorized 2026-09-18). Exclude URL, author, date, group, popularity, and expected labels from Jev state; attach metadata locally only after the response returns. The BYOK API key is transport authentication only.
- **Primary outcome**: Report Jev's direct whole-article `choice` (`AI Slop` / `Not AI Slop`, policy `jev-overall-choice-v1` with no post-hoc numeric threshold) together with the continuous overall `AI Slop Score`, all eight normalized detail scores, probability distributions, and uncertainty. Do not replace the primary result with a detail-axis average or weighted sum.
- **Amendment rule**: If a flaw is found after viewing results, preserve and report the original run intact; treat any modified rubric as a separate follow-up analysis.

## Recorded Fields and Reporting

For each evaluated article, record:

- Group/article identifier and publication date/era (when known)
- Character count, extraction mode (`full-body`), `stateMode` (`title-and-body`), rubric (`overall-v1-title-body`), and classification policy (`jev-overall-choice-v1`)
- Overall `AI Slop Score`, overall `choice`, all eight normalized detail scores, raw SDK probability distributions/uncertainty fields, model version (`jev-1.13.0`), and request latency

Export the comparison table as CSV/JSON and retain representative screenshots. Report counterexamples openly—including well-edited AI-heavy articles that score low, generic human articles that score high, divergence between individual axes and the whole-article `choice`, and high-uncertainty dimensions.
