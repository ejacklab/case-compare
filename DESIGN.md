# Case Compare design

## Purpose

Help an engineer turn two contrasting cases into a testable rule. The six core requirements are in [SPEC.md](SPEC.md). Start with the problem, let the engineer state the expected outcomes, and show where the candidate rule disagrees.

## Reference and design choices

The visual reference is the [signed-out Grok homepage](https://grok.com/) with Dark selected. At 1363 × 936 CSS pixels, its centered prompt was 764 px wide and 58 px tall, its center was 41% down the screen, and the heading sat 28 px above it. Quiet actions sat below the prompt. The charcoal canvas and generous open space made the first action clear. These are observations from one desktop viewport, not rules for every screen.

- **Start screen:** Give the problem question priority. Use a midnight-blue canvas with a small, static star cluster in the upper-left background, a centered column up to 760 px wide, a 28 px heading gap, and place the input about 40% down a desktop viewport. Keep **Load example** secondary. Use 20 px side gutters on phones. Do not show case cards or rule controls yet.
- **Workspace:** After **Start** or **Load example**, give the space to the two cases. Keep the editable question in a compact header. Keep changed values and mismatches visibly labeled. On short viewports, let the header scroll away so it does not cover controls.
- Borrow the hierarchy and spacing, not Grok's branding, navigation, or chat features.

## AI research

Research is its own stage between the start screen and the workspace. It gets a screen because three cited answers need reading room and each question has its own progress; inside the dense workspace it read as a bolted-on form. The screen uses the start screen's sky: the same canvas, brand, star cluster, 760 px column, heading type and pill buttons. Its content starts near the top because the answers are long.

- **Opt-in:** A "Research this problem with AI" tick box under the prompt. Ticking it opens one panel: what Claude will do, the key field (with Show), the model, "Remember", and a plain note on where the key goes and what a run costs. With the box unticked, **Start** goes straight to the workspace.
- **Key states:** **Start** with the box ticked and no key stays on the start screen and says so at the field. A key that does not start with `sk-ant-` gets a warning that does not block. A key the API rejects (401) is marked at the field, and each failed card offers **Change key**.
- **Research screen:** The problem is the heading. One status line (`role="status"`) reports progress; the answers themselves are not a live region. Each question is a card that is not run, searching, answered, or failed on its own, and a failed or unfinished card has its own retry. Answers show numbered source links with the site name. A sticky bar holds **Continue to cases** and **Run again**; **Edit problem** and **Key and model** sit above it as quiet actions.
- **What it asks:** Three questions, each sent as its own request, all started together: what happened and how often; who or what is affected and how badly, including harm or money; and whether someone can catch it and act in time. The card heading for the second one drops the instruction to the model.
- **Workspace:** One compact Research row shows the tally and leads to the research screen (**View research**, or **Research with AI** when nothing has run). The key and model are not edited in the workspace.
- **Out of date:** If the problem text changes, the research screen and the workspace row say the answers are for an earlier version and quote it. Per-question retry is hidden until the whole set is run again, so answers for two problems never mix.
- **How it calls Claude:** The browser calls the Claude Messages API directly, with the `anthropic-dangerous-direct-browser-access` header and the `web_search_20260318` tool, capped at 5 searches per question. The tool sets `allowed_callers: ["direct"]`: by default this tool version runs searches from Claude's own code, where going past the cap ends the whole run and answers come back without citations. An answer with no sources says why (search failed, nothing cited, or no search) and offers **Try again**. It uses plain `fetch` because the page is one file with no build step and loads no third-party scripts. Opus and Sonnet send `fallbacks: "default"`. A paused turn (`pause_turn`) is resumed up to three times.
- **Keys:** Each user brings their own key, which is kept in sessionStorage, and in localStorage too only if they tick "Remember". It is never in the repo. A Content-Security-Policy limits network requests to `api.anthropic.com`, so a script injected into the page can't send the key anywhere else.
- **Saving:** Results are saved with the draft. A reload never starts a request: a question that was still searching comes back as "not finished" with its own run button.
- **Network text:** Answers and source titles are rendered as text nodes, and only `http(s)` links are kept.
- **Motion:** A small spinner, a slow pulse on the placeholder lines and a 0.2 s fade when an answer arrives. All of it is off under `prefers-reduced-motion`.

## Algorithms

- **Where:** A third stage after research, in the same sky and type, reached from **Compare two algorithms** on the research screen. It is offered only once at least one research answer exists. The column widens to 1040 px so two drafts sit left and right; under 760 px they stack.
- **What it asks:** One request with no web search. It sends the problem, the finished research answers and one source list numbered across all three, and asks for two algorithms that differ in approach or trade-off. Structured output (`output_config.format`) returns name, idea, steps, catches, misses, cost and the source numbers each leans on. Source numbers are mapped back to the research sources; unknown numbers are dropped.
- **This is the comparison:** The two drafts side by side are the compare page of the AI flow: Algorithm A on the left, Algorithm B on the right, with nothing to choose. Each draft spans the same eight grid rows (subgrid), so steps, catches, misses, cost and sources start on the same line in both. The older cases and rule workspace is no longer a step in this flow; it stays one quiet **Manual cases** link away and is still where the flow goes when research is not ticked.
- **Staleness:** The pair remembers which research it was written from. If the research is run again, a notice says the drafts are out of date.

## State and evaluation

The question is context for the engineer. The rule does not read it. Keep the same evaluator and the same browser storage key, `case-compare-v1`. New drafts save the screen explicitly: `start`, `research` or `workspace`. Any other value is classified like a legacy draft, which is also what an older release does with `research`. A saved research screen with no problem and no results opens the start screen. A fresh visit or an untouched legacy example opens the start screen; a customized legacy draft opens the workspace even if its question is blank. Do not classify a draft by whether a question is present. The example is opt-in. Drafts stay on the same browser and site origin.

## Checks for future edits

1. First visit: show only the problem prompt and the example action. Enter a question, choose **Start**, and verify the workspace displays it.
2. Resume: reload an edited draft, including an older draft with a blank question. Preserve its cases, expectations, and rule. An untouched old sample must not skip the start screen.
3. Rule behavior: load the release-gate example. Case B disagrees until the rule checks that tested and target revisions match. Changing the problem question alone does not change either result.
4. Layout: check the desktop reference size and a narrow phone. Also check a real Android keyboard before claiming that focused fields stay clear of the header.
5. Research: tick the box and choose **Start** with no key, then with a key. Check the research screen while questions are searching, when all are answered, and with one failed and retried. Change the problem and check the out-of-date notes. Go to the cases and back. Reload mid-run and afterwards; no request may start on load.
6. Research off: with the box unticked, **Start** and **Load example** open the workspace and send nothing. A draft saved before the research stage, or with a damaged `research` value, still opens.
