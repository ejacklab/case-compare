Case Compare

Objective: Help an engineer turn two contrasting cases into a testable algorithm rule by making the relevant input difference and its effect on the decision visible before implementation.

Starting point: Let the engineer enter and edit one problem question before recording the first case. Keep the question visible while comparing cases and trying rules, and restore it when the browser draft is reopened. Do not use the question as an input to the rule.

Core requirements
1. Record a baseline case. Let the engineer enter named inputs, the expected outcome, and the reason for that outcome.
2. Create a contrasting case. Let the engineer duplicate the baseline, edit one input, and record a separate expected outcome and reason.
3. Highlight input differences. Show both cases side by side, align matching fields, and flag when more than one input differs.
4. Define a candidate rule without code. Let the engineer compare an input with a fixed value or another input, combine conditions, and name the outcomes.
5. Evaluate the same rule on both cases. Show each computed outcome and which conditions passed or failed. If a required input is missing, report it without guessing an outcome.
6. Highlight disagreements. Show expected and computed outcomes together. Reevaluate after edits without changing the outcomes the engineer entered.