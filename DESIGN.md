# Case Compare design

## Purpose

Help an engineer turn two contrasting cases into a testable rule. The six core requirements are in [SPEC.md](SPEC.md). Start with the problem, let the engineer state the expected outcomes, and show where the candidate rule disagrees.

## Reference and design choices

The visual reference is the [signed-out Grok homepage](https://grok.com/) with Dark selected. At 1363 × 936 CSS pixels, its centered prompt was 764 px wide and 58 px tall, its center was 41% down the screen, and the heading sat 28 px above it. Quiet actions sat below the prompt. The charcoal canvas and generous open space made the first action clear. These are observations from one desktop viewport, not rules for every screen.

- **Start screen:** Give the problem question priority. Use a midnight-blue canvas with a small, static star cluster in the upper-left background, a centered column up to 760 px wide, a 28 px heading gap, and place the input about 40% down a desktop viewport. Keep **Load example** secondary. Use 20 px side gutters on phones. Do not show case cards or rule controls yet.
- **Workspace:** After **Start** or **Load example**, give the space to the two cases. Keep the editable question in a compact header. Keep changed values and mismatches visibly labeled. On short viewports, let the header scroll away so it does not cover controls.
- Borrow the hierarchy and spacing, not Grok's branding, navigation, or chat features.

## State and evaluation

The question is context for the engineer. The rule does not read it. Keep the same evaluator and the same browser storage key, `case-compare-v1`. New drafts save the screen explicitly. A fresh visit or an untouched legacy example opens the start screen; a customized legacy draft opens the workspace even if its question is blank. Do not classify a draft by whether a question is present. The example is opt-in. Drafts stay on the same browser and site origin.

## Checks for future edits

1. First visit: show only the problem prompt and the example action. Enter a question, choose **Start**, and verify the workspace displays it.
2. Resume: reload an edited draft, including an older draft with a blank question. Preserve its cases, expectations, and rule. An untouched old sample must not skip the start screen.
3. Rule behavior: load the release-gate example. Case B disagrees until the rule checks that tested and target revisions match. Changing the problem question alone does not change either result.
4. Layout: check the desktop reference size and a narrow phone. Also check a real Android keyboard before claiming that focused fields stay clear of the header.
