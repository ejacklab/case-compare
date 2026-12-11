# Case Compare design

## Purpose

Help an engineer turn two contrasting cases into a testable rule. The six core requirements are in [SPEC.md](SPEC.md). Start with the problem, let the engineer state the expected outcomes, and show where the candidate rule disagrees.

## Reference and design choices

The visual reference is the [signed-out Grok homepage](https://grok.com/) with Dark selected. At 1363 × 936 CSS pixels, its centered prompt was 764 px wide and 58 px tall, its center was 41% down the screen, and the heading sat 28 px above it. Quiet actions sat below the prompt. The charcoal canvas and generous open space made the first action clear. These are observations from one desktop viewport, not rules for every screen.

- **Start screen:** Give the problem question priority. Use a midnight-blue canvas with a small, static star cluster in the upper-left background, a centered column up to 760 px wide, a 28 px heading gap, and place the input about 40% down a desktop viewport. Keep **Load example** secondary. Use 20 px side gutters on phones. Do not show case cards or rule controls yet.
- **Workspace:** After **Start** or **Load example**, give the space to the two cases. Keep the editable question in a compact header. Keep changed values and mismatches visibly labeled. On short viewports, let the header scroll away so it does not cover controls.
- Borrow the hierarchy and spacing, not Grok's branding, navigation, or chat features.

## AI research

- **Opt-in:** A "Research this problem with AI" tick box on the start screen, mirrored in the workspace's Research section. When it's ticked, it shows the key, "remember" and model fields.
- **What it asks:** Three questions, each sent as its own request: what happened and how often; who or what is affected and how badly, including harm or money; and whether someone can catch it and act in time. Answers show their web sources as numbered links.
- **How it calls Claude:** The browser calls the Claude Messages API directly, with the `anthropic-dangerous-direct-browser-access` header and the `web_search_20260318` tool, capped at 4 searches per question. It uses plain `fetch` because the page is one file with no build step and loads no third-party scripts. Opus and Sonnet send `fallbacks: "default"`. A paused turn (`pause_turn`) is resumed up to three times.
- **Keys:** Each user brings their own key, which is kept in sessionStorage, and in localStorage too only if they tick "Remember". It is never in the repo. A Content-Security-Policy limits network requests to `api.anthropic.com`, so a script injected into the page can't send the key anywhere else.
- **Saving:** Results are saved with the draft. If the problem text changes, a note says the answers are out of date.

## State and evaluation

The question is context for the engineer. The rule does not read it. Keep the same evaluator and the same browser storage key, `case-compare-v1`. New drafts save the screen explicitly. A fresh visit or an untouched legacy example opens the start screen; a customized legacy draft opens the workspace even if its question is blank. Do not classify a draft by whether a question is present. The example is opt-in. Drafts stay on the same browser and site origin.

## Checks for future edits

1. First visit: show only the problem prompt and the example action. Enter a question, choose **Start**, and verify the workspace displays it.
2. Resume: reload an edited draft, including an older draft with a blank question. Preserve its cases, expectations, and rule. An untouched old sample must not skip the start screen.
3. Rule behavior: load the release-gate example. Case B disagrees until the rule checks that tested and target revisions match. Changing the problem question alone does not change either result.
4. Layout: check the desktop reference size and a narrow phone. Also check a real Android keyboard before claiming that focused fields stay clear of the header.
