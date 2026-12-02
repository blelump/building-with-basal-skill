---
name: basal
description: Write and improve programs that call BASAL, the System One decision model (rkinas/basal). Use when designing BASAL Choice, Noul, and Score questions, structuring state, calibrating confidence thresholds, composing answers in code, or diagnosing a question that answers wrong or with low confidence.
---

# Writing and improving BASAL programs

BASAL is a judgment model served by `basal-serve` over the *System One* JSON interface. It reads one `state`, answers every question in the request independently and in parallel over that shared state, and returns a calibrated probability distribution over the answers you defined. It does not reason in steps and it does not generate text. Code owns the control flow, the arithmetic, and the policy. BASAL owns the snap judgments. Reach for it when interpretation, ambiguity, or context decides the answer; a stable, unambiguous mapping is a lookup table, and a question that re-implements one adds cost and error for nothing.

A good BASAL question is one a knowledgeable person answers in a second, given the right context. "Does this message convey urgency?" fits. "Analyze this message and decide what to do" does not fit. Break that task into small questions and compose the answers in code.

## Models

The current family is `basal-2.0` in three sizes: `mini`, `4.5B`, and `max`. Size buys calibration and capacity; the question craft is identical across them. Older `basal-1.0`–`1.5` models answer the same request shape with tighter limits (2–10 options instead of 2–255; see FORMATS.md).

- Pass `"model"` on every request (for example `"basal-2.0-max"`), so the request states which model it expects.
- `GET /v1/models` lists what a server actually serves, with each model's `context` limit and which error targets it has certified thresholds for.
- The response's `model` field holds the id that answered. Log it.
- The prompt-format-2 models (`basal-2.0`) accept 2–255 options per question. Split larger sets into a taxonomy walk or a shortlist.
- BASAL is a Polish-built model. It handles English and Polish natively; the `facts` block and the shipped calibration target Polish calendar and money facts. Set `"lang": "pl"` or `"en"` when the state text does not show the language (a bare hostname, id, or number carries no signal). Test on your own content either way.

## Workflow

1. List the decisions your code must make. Write each as a branch, a threshold, or a ranking.
2. Write one question per judgment. Split any question that weighs two properties.
3. Pick the primitive whose answer your code acts on directly.
4. Build the smallest state that answers every question. Compute in code whatever code can compute.
5. Put every question that shares the state into one request, including questions that matter for only some inputs.
6. Combine the answers in code: branches, weights, and confidence gates.
7. Test against labeled examples. Read `probabilities` on the misses, then revise one or two questions at a time.

Keep the questions and the threshold constants together in one file. People review those first, and agents write weak questions, so expect to edit them by hand.

## Choose the primitive

| Primitive | Use it when | Returns | Code acts on it with |
| --- | --- | --- | --- |
| Choice | The answer is one of a known set with no order | `choice`, `probabilities`, `confidence` | a branch per option |
| Score | The answer is a position on a spectrum you can describe in steps | `score`, `legend`, `probabilities`, `confidence` | a threshold, a rank, or a weight |
| Noul | The answer is a clean yes or no and the probability is the signal | `noul` (p_yes), `probabilities` | an `if` on a threshold, or a sort |

- **A Choice always picks an option, because its probabilities sum to 1.** When no option may fit, describe a "cannot be determined" option well (see the criteria section), or ask a companion Noul in the same request — "Does `message` name any of `our_products`?" — and read the Choice only when the Noul says yes.
- **Give a Choice the full list of options.** A Choice accepts up to 255 options, and each extra option costs a few tokens. Split larger sets into a taxonomy walk or a shortlist.
- **A Noul of 0.5 means BASAL is unsure.** It does not mean "medium". Use a Score to measure a degree.
- **A Noul needs a crisp condition.** "Is this candidate strong in Python?" is vague. "Does the resume state that the candidate used Python at work?" is crisp.
- **Use a Choice or several Nouls when the answer has no in-between.**

## Write the instructions

The three components divide the work: the `state` holds the information to be judged, the `instructions` define the judgment, and the `criteria` tell the options apart. Keep each fact in exactly one of them — guidance repeated across components drifts apart.

- State the exact condition. BASAL answers the words you wrote. It reads scoping words, negations, and implied conditions at face value.
- Ask one property per question. Hidden second judgments lower accuracy and confidence.
- Ask about the state, not the world. "What does the name suggest the service is?" is answerable; "What service is actually running?" is not, unless the state establishes it. Phrase the question at the strength the state supports, and let code treat a suggested answer as a prior, not a fact.
- Name the part of the state the question judges, with a backticked path: `` `ticket.messages[0].text` ``.
- Write directly. Avoid double negatives, a property of a property, and any question that needs several hops.
- Name the narrowest fact that decides the answer. "Does this line pick up mid-sentence?" works better than "Is this line in the same paragraph?"
- Name the idea, not the parameter. "Which resolution?" gives BASAL nothing to match. Describe what the option means.
- Keep numerals that stand for levels out of the instructions. "Rate from 0 to 2" gives BASAL nothing to match.
- Write the full question in `instructions`. The question name is the answer key in the response; the model is not asked to echo it.
- Keep decision policy out of the question. "A shared address cannot override a name conflict" belongs in code.
- When you explain what you really meant after a wrong answer, that explanation is the missing half of the instruction. Add it.
- Instructions are a string. Put supporting data in the `state` (JSON values are serialised into the prompt) and point at it by name, rather than templating it into the instruction text.

## Write the criteria

Treat criteria as an extension of the instruction. The two must ask for the same thing, in the same direction. A Noul whose `true` side describes "no" performs worse.

Use the same field names on every option or level, so BASAL compares like with like.

**Choice.** Map each option key to a description. Make the descriptions contrastive when options sit close together, with instances folded in as part of the description:

```json
"criteria": {
  "billing": "Charges, invoices, refunds, or subscriptions - not order tracking or account access (e.g. I was charged twice, Where is my refund?)"
}
```

- **Option keys are shown to the model by default** as `key: description`. Keys that are meaningful words (a service name, a decision name) should stay shown — they carry signal. Send `"option_keys": "hide"` only when the keys are placeholders (`option_1`, `0`, …) and the descriptions alone define the options.
- A key with a `null` description is shown by itself.
- **Hold every option to one semantic dimension at one level of abstraction.** A function ("billing"), an implementation ("Python"), and a status ("deprecated") cannot share a Choice — the model would have to guess which axis decides. Split mixed sets into one Choice per dimension and compose them in code.
- The description defines the option; instances illustrate it. Define each option by the characteristics that distinguish it from its neighbors — an input that matches the meaning belongs even when it matches no listed example, and one that matches an example but not the meaning does not.
- BASAL can lean toward the first option. Reorder the options on a few test inputs and check that the answer stays the same; put the most common true answer first and the residual option last.
- Write short concrete instances that look like your real inputs, in the language your real inputs use. An example unrelated to your inputs changes nothing.
- **Keep the two residuals distinct.** `other`: the state names something identifiable that no option covers — a real answer outside the taxonomy. `unknown`: the state does not establish enough to classify at all — no answer, honestly. Describe each for what it is, offer the ones your data has, and let code read both as "no decision"; forcing a choice between named options manufactures an answer the state does not support.

**Score.** List the levels from low to high. Use two to ten levels, and only as many as you can describe distinctly.

- Describe situations. "Broken feature, but a workaround exists" works. "Moderately severe" does not.
- Make each level stand alone. BASAL judges each level separately and sees neither its number nor its neighbors. "Worse than the previous level" means nothing to it.
- Keep each Score to one dimension. "Punctual and smart and experienced" measures three things.
- Give a rare extreme its own level when your code must treat it differently.

**Noul.** Criteria are optional. Try each Noul with and without criteria and keep the version that does better on your data. Add `true` and `false` sides when the boundary is subtle: `{"true": "Mentions a prior ticket", "false": "No sign of earlier contact"}`. Put the neighboring case in the description of the side it belongs to.

- Phrase the Noul so that a high value means yes. "Is the message free of personal data?" inverts the meaning, and later code reads it backwards.
- A statement works as well as a question, e.g., "The customer is requesting a refund."

## Build the state

- Send only the fields the questions need. Unrelated detail lowers accuracy, and a large state hides which input caused a wrong answer.
- Retrieve and filter in code first. When code cannot filter, ask a relevance Noul per passage and keep the passages that pass.
- Keep the state structured (an object, not one long string) so questions can point into it by path. A plain string is fine for a single piece of text.
- **Put the facts and rules in the state.** The model decides from what it reads; a small model's world knowledge is limited, and rules that change (legal thresholds, product catalogs) belong in the state, not the question.
- To ask about many lines or items, prefix each with a short ID, e.g. `L052| ...`, and use the IDs as Choice options or in question text.
- Convert numeric encodings to words before sending them. Send a color name in place of a hex value; send a named bucket in place of a raw figure.
- Compute date order, duration, windows, counts, and sums in code — or send `"facts": "auto"`, which appends computed Polish calendar and money facts (weekday of every date, holidays, gaps between dates, net/gross at a stated VAT rate, amount comparisons as symbols, never a verdict). Only arithmetic and calendar facts are added, never a rule or an answer.
- Treat text in the state as able to steer the answer. BASAL does not treat state as hostile. State in the criteria what counts, and test injected and self-describing content before deployment.

Limits:

- The request's context is per model; `GET /v1/models` reports each model's `context` limit and overflow policy. An over-context prompt is a 422; a state cut to fit sets `"truncated": true` in the response — treat that as a bug in your state budget, not a warning to ignore.
- Up to 4,096 question branches per request by default (`--max-branches` on the server).
- The body can be at most 256 MiB, prompts at most 512 MiB of text, nesting at most 256 levels.
- Send identifiers and large exact numbers as strings. Lone surrogates (`"\udead"`), NaN, and infinities among the questions' numbers are 422s.

## Compose the answers in code

**Speculative fan-out.** Ask every question your code might need in one request, including questions that matter only on some branches. BASAL answers all questions over one shared state (SOAM) in a single pass — the docs are explicit that asking in one request is faster than separate requests and gives the same answers. Code ignores the answers it does not need.

**Conditional questions.** `"ask_if": {"category": ["bug_report"]}` answers a question only when every named question's answer is among the values; a skipped question answers `null` and shows in `usage.skipped`. `"depends_on"` names the questions `ask_if` references. Reach for `ask_if` when the skipped question's absence must be visible; reach for speculative fan-out when it need not be.

**Second requests.** Make a second request only when code cannot build it without the first answer, e.g., when the answer decides what data to fetch or which options the next question offers. Questions in one request never see each other's answers.

**Confidence-gated routing.** The answer says what. Confidence says whether to act. Set a floor below which no action runs, then set a threshold per action that rises with the cost of a wrong call. Start from Choice confidence floors of 0.5 to 0.6, and 0.85 to 0.9 for high-stakes actions — then replace them with the calibration numbers (below). The three standard paths are: act, confirm or flag, hand off.

**Noul bands.** Start with 0.7 for yes and 0.3 for no, and send values in between to a person or a slower path. Answers vary a little between runs, so a single cutoff such as 0.5 can flip on a repeat call. Raise the yes threshold when a false yes is costly; lower it when a missed yes is costly. A screening gate that must catch most cases can sit well below 0.5.

**Composite scoring.** Split a complex judgment into one Score per dimension. Normalize each score by `len(criteria) - 1` (the score is the expected level, 0-indexed), then combine with weights in code. Change a weight when priorities shift. Do not rewrite a question to change policy.

**Any red flag.** When one strong flag should stop the action, combine the flag Nouls with `max`. An average hides a single confident flag.

**Weakest link.** When an answer depends on several questions, e.g., a date built from parts, use the lowest confidence among them as the confidence of the whole.

**Intent routing.** Classify with a Choice, and add a complexity Score beside it. Route each intent to deterministic code, a specialist LLM, or a person. Send low-confidence classifications to a person.

**Taxonomy walk.** Ask one Choice per tree level and walk the tree in code. Give each option its subtree as the criteria value, so BASAL sees what lives under a branch. Trim large subtrees to direct children and a sample of leaves. When the probabilities are close, keep the best few paths alive and rank them by the product of their probabilities. When confidence at a deep level is low, report the parent category in place of handing off.

**Shortlist and re-check.** Rank a large set with one Choice. Then send a second request on the top few candidates with their full descriptions, plus one Noul per candidate so code can reject all of them.

**Re-ranking.** Ask one Noul per query and candidate pair in one request, then sort the candidates by `noul`.

**Line search.** Put ID-prefixed lines in the state and ask a Choice over the line IDs. Ask a Noul in the same request that checks whether the document answers the query at all.

**Counting.** BASAL does not count. Ask one Noul per item in a single request, then sum the answers that pass your threshold.

**Dates.** Extract each date part with a Choice over enumerated options, including a "not stated" option. Assemble and compare the date in code.

**Extraction.** Generate candidates with a regex or a generative model. Ask BASAL to pick among them with a Choice, or to verify one with a Noul. For an optional value, ask a Noul whether the input states it at all, and use the default when it does not.

**Features for a model.** Use BASAL's probabilities as input features for a classical model, e.g., gradient-boosted trees. A Score gives two features: the score and its confidence.

## The wire

`POST /v1/systemone` (the same handler answers `/v1/basal`) with `Authorization: Bearer <key>`:

```jsonc
{
  "model": "basal-2.0-max",
  "lang": "en",
  "state": "text or JSON",
  "questions": {
    "category": {"type": "choice", "instructions": "...", "criteria": {"bug_report": "...", "other": "..."}},
    "refund_requested": {"type": "noul", "instructions": "..."}
  }
}
```

There is no tested client SDK; plain HTTP is the intended client. A response:

```jsonc
{
  "model": "basal-2.0-4.5B",
  "answers": {
    "category": {"type": "choice", "choice": "bug_report", "probabilities": {"bug_report": 0.9, "other": 0.1}, "confidence": 0.9},
    "refund_requested": {"type": "noul", "noul": 0.93, "probabilities": {"true": 0.93, "false": 0.07}}
  },
  "usage": {"input_tokens": 214, "output_tokens": 0, "questions": 2, "branches": 2, "latency_ms": 310}
}
```

- Errors carry a status and a `code`: **422** `INVALID_REQUEST` (fix the request; the body adds a one-item `detail`), **413** `PAYLOAD_TOO_LARGE`, **503** `OUT_OF_MEMORY` or `OVERLOADED` (with `Retry-After: 1` when overloaded — retry later or on another server; a 503 frees its memory), **504** `TIMEOUT`, **500** `INTERNAL_ERROR`, **499** `CLIENT_DISCONNECTED`. Servers run with `--error-format openai` answer OpenAI's error shape instead.
- Retry 503 with backoff. A 422 will not heal: fix the request.
- `POST /v1/decisions` speaks OpenAI's Decisions API (`predicate` → noul, `choice` with `choices` → choice, `score` with `levels` → score) for clients of the OpenAI Python SDK.
- `GET /health` reports `running` and `queued` decision requests; a load balancer uses it to stop sending work to a stalled server.

## Calibrate on your data

The shipped probabilities are calibrated (per-type temperatures; for basal-2.0 also per option-count bucket: 2–10, 11–26, 27–255 options). The calibration file also ships confidence thresholds fitted for **5%** and **1%** error targets among accepted decisions. For `basal-2.0-max`, the 5% threshold automates about 42% of decisions at 2.5% observed error, and no 1% threshold is certified in the shipped files.

- Route with the shipped thresholds: accept decisions above the 5% threshold automatically, send the rest to a person.
- Refit on your own labels: `basal-calibrate labelled.jsonl --model ...` writes `CALIBRATION.custom.json`; serve with `--calibration CALIBRATION.custom.json`. A few hundred labeled items certify a 5% target; the 1% target needs about 1,000 items per question type.
- `"coverage": 0.9` on a choice / noul / score adds an `answer_set`: the keys whose calibrated probability reaches the conformal threshold fitted for that coverage — the set that holds the correct answer at least 90% of the time on data like the fitting set. `"max_error": 0.05` adds `"abstain": true` below the threshold certified for that error and type. Neither field changes the answer itself; they add information for the code that gates on it.

## Read the answers

- `confidence` is the probability of the chosen answer. It measures how peaked the distribution is; it does not guarantee the answer is correct.
- An answer judges the state you sent, not the world it came from. State that merely suggests (a name, a label, a third-party claim) supports only a suggested answer, and confidence adds nothing: it scores the answer against your options given your state — it is not independent verification.
- `score` is the expected level (0 = first level). A score of 1.0 can mean certainty on level 1 or an even split between levels 0 and 2 — read `probabilities` with it. Threshold a score, rank by it, or round it to the nearest level. Do not interpolate a quantity from it.
- A Noul has no `confidence`. Its distance from 0.5 plays that role. To gate Nouls and Choices with the same code, use `abs(2 * noul - 1)`.
- When code only needs the best option, take `choice` and skip the threshold. Add a confidence gate only where a wrong answer has a cost.
- The top probability's meaning depends on the number of options; set floors per question. The ratio of the top probability to the second measures how clearly the winner beats the runner-up.
- Every answer stays inside the options you supplied, so code never parses prose.
- `usage.output_tokens` is always 0 — you pay for input only.

## Improve a program

Find the question that fails before changing anything. Collect labeled examples, run them, and compare each question's answers and probabilities against the labels.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Wrong answers with high confidence | BASAL read the instruction literally | State the exact condition. Put the boundary case in the criteria. |
| Low confidence on a Choice | Options overlap, or no option fits | Make descriptions contrastive, add instances, describe a good "cannot be determined" option, or add a companion Noul. |
| A Choice picks an option when none fits | Choice probabilities always sum to 1 | Ask a presence Noul in the same request and read the Choice only when it passes. |
| The answer changes when options are reordered | BASAL leans toward the first option | Test several orders. Make the descriptions more contrastive. |
| Low confidence on a Score | Levels overlap, the question measures two things, or the state says too little | Rewrite levels as distinct situations. Split the question. Add the missing field to the state. |
| Scores cluster in the middle | Levels are degrees or numerals | Describe a concrete situation per level. Remove numerals. |
| Top-of-scale cases look alike | The extreme case has no level | Add a level for the extreme. |
| A Noul hovers near 0.5 | The condition is vague | Define the condition. Add `true` and `false` criteria. |
| The same input routes differently on repeat runs | A single cutoff sits inside run-to-run variation | Use a yes and no band and send the middle to review. |
| Accuracy falls as inputs grow | The state carries irrelevant detail | Filter in code. Send only the needed fields. |
| Errors on counts, sums, dates, or numeric nearness | BASAL is doing arithmetic | Move the arithmetic to code (or `"facts": "auto"`). Ask for extraction or per-item judgments only. |
| Errors on nested or negated questions | Too much indirection | Ask the direct question. Name the state path. Split into two literal questions and combine in code. |
| The answer follows text inside the state | The content steers the model | Tighten the criteria. Test adversarial cases. Gate the action on confidence. |
| Rewording one question trades one error for another | One question weighs several properties | Split it into atomic questions and combine them in code. |
| A question answers what a lookup table already knows | The mapping is stable and unambiguous | Move it to code. BASAL earns its cost on ambiguity and context, not on stable mappings. |
| The final decision is wrong while each answer is right | The policy is wrong | Change the weights or thresholds in code. Leave the questions alone. |
| Results changed with no code change | A pinned model id moved or an alias resolved elsewhere | Pin the model id in every request. Retest labeled examples before moving versions. |

Rules for revising:

- Change one or two questions per revision. Probabilities shift in ways that are hard to predict, so leave questions that discriminate well untouched.
- Judge a revision on labeled data. Higher confidence alone does not show a better question.
- Avoid fitting thresholds closely to a handful of test cases; calibrate on a real labeled set instead.
- Keep the answer space stable once code depends on it. Adding or removing a level or an option changes what every earlier answer meant.

## Checklist

- [ ] Each question asks one property and a person could answer it in a second.
- [ ] The primitive matches how code uses the answer.
- [ ] Instructions state the exact condition and name state paths in backticks.
- [ ] Criteria agree with the instructions and point the same direction, with instances that look like real inputs.
- [ ] Score levels describe situations, stand alone, and carry no numerals.
- [ ] Every option sits on one semantic dimension at one level of abstraction.
- [ ] Nouls are phrased so a high value means yes.
- [ ] Choices that may not cover every input have a well-described "cannot be determined" option or a companion Noul; `other` and `unknown` stay distinct when both are offered.
- [ ] Option keys are shown unless they are placeholders.
- [ ] `lang` is set when the state carries no language signal.
- [ ] Code does all counting, arithmetic, date comparison, and every stable, unambiguous mapping.
- [ ] The state holds only what the questions need.
- [ ] Questions are scoped to what the state establishes; suggestive state yields suggestive answers, read as priors, not facts.
- [ ] All questions on the same state travel in one request; `ask_if` marks the conditional ones.
- [ ] Thresholds come from calibration data (shipped or refit), matched to each action's risk, and low confidence has a fallback.
- [ ] Noul gates use a yes and no band, not a single cutoff.
- [ ] Questions, weights, and thresholds live together in code.

## Sources

- https://github.com/rkinas/basal/blob/main/docs/API.md — the wire contract, limits, errors, calibration, how-to-ask
- https://github.com/rkinas/basal/blob/main/docs/CALIBRATION.md — thresholds, conformal answer sets, refitting
- https://github.com/rkinas/basal/blob/main/docs/FORMATS.md — prompt formats and option limits per model generation
