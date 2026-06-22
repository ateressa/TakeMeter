# TakeMeter — Project Planning
## r/TrueFilm Discourse Quality Classifier

---

## Community

**Chosen community:** r/TrueFilm — "An in-depth discussion of film"

r/TrueFilm is a moderated Reddit community dedicated to serious film discussion. Unlike general film subreddits, it enforces a minimum post length and explicitly discourages low-effort content, which means the discourse is unusually varied in *kind* rather than just in *topic*. On any given day the front page includes sustained interpretive essays, personal viewing reactions, open community questions, and everything in between — all about film, but doing very different things with language and argument.

This makes it a strong fit for a classification task: the variation in discourse mode is real and meaningful, not artificially constructed. Members of the community actively distinguish between posts that argue something and posts that merely share a feeling — this shows up in voting patterns (the Mortal Kombat 2 review scored 0 upvotes; the *Backrooms* memory-reading essay scored 122) and in comment sections where users frequently push back with "but what's your actual argument?" The classification task maps onto something the community itself cares about.

**Why this community over alternatives:** Soccer subreddits (r/soccer) produce too many short reactions unsuitable for text classification. Music communities (r/LetsTalkMusic) have similarly meaningful discourse distinctions but the analytical vocabulary is less standardized, making annotation harder without domain expertise. r/TrueFilm posts are long enough to classify reliably and the discourse modes are distinct enough to annotate consistently.

---

## Label Taxonomy

### Primary Rule: Label by function, not by content.

Before applying any label, ask: *What is this post trying to do?* Is it trying to **persuade**, **share**, or **invite**? That question resolves most ambiguous cases before the definitions are even needed.

---

### `argument`
A post that advances a specific interpretive or critical claim about a film (or about film in general) and supports it with evidence drawn from the film itself, film history, or comparative examples — written in a way that invites rebuttal rather than agreement.

**The rebuttal test:** If you can write a one-sentence response that begins "That's wrong because..." the post is likely `argument`. If the most natural response is "I felt that too" or "have you seen X?", it's probably not.

**Example 1:** "That dog line in Backrooms is the entire film" — explicitly positions itself against prevailing readings, uses a specific moment from the film as evidence for the claim that the film is about human memory rather than liminal horror. The claim is falsifiable.

**Example 2:** "The Center-framing Trend Needs to STOP" — makes a specific claim about a cinematographic pattern, traces its origin to a concrete decision in *Mad Max: Fury Road*, and argues subsequent films have misapplied it. Someone could rebut this by disputing the origin claim or defending center-framing in the cited films.

---

### `reaction`
A post that shares a personal emotional or aesthetic response to a film — an impression, appreciation, or experiential account — without constructing a claim that could be rebutted. Strong opinions and analytical vocabulary do not automatically disqualify a post from this label; the question is whether the evidence offered is "how it made me feel" versus specific textual observations tied to a conclusion.

**The evidence test:** If the support for the post's central statement is primarily impressionistic ("it felt like," "I was moved," "the cinematography was stunning") rather than tied to specific scenes or structural observations that lead to a conclusion, label it `reaction`.

**Example 1:** "The Thin Red Line" — "Finally got around to watching it... one of the most captivating war films... I wish it was even longer." Uses analytical-sounding words like "philosophical lens" but makes no falsifiable claim. The most natural response is "I felt the same" not "here's why you're wrong."

**Example 2:** "Seeing Jaws in a theatre for the first time" — entirely about the personal experience of watching in a nearly empty cinema. No interpretive claim, no argument about what the film means or does. Pure experiential response.

---

### `question`
A post whose primary purpose is to solicit information, recommendations, interpretations, or community opinions. This includes posts with a seed opinion or seed argument in the body, provided the overall structure invites community response rather than defends a position. The label captures recommendation requests, factual clarifications, discussion prompts, and community polls.

**The invitation test:** If the post would be well-served by 20 different people giving 20 different answers, it's `question`. If the post is trying to convince you of one specific answer, it's `argument`.

**Example 1:** "Good film recommendations set in the Middle East" — states a personal touchstone (*Incendies*) to frame the request, but the entire function is to receive titles from the community. No claim is being made or defended.

**Example 2:** "What is Robert Altman's most underrated film?" — names the canonical tier to exclude in order to sharpen the question, but is fundamentally a community poll. The framing detail is context, not evidence for a thesis.

---

## Hard Edge Cases

### Edge Case 1: `argument` vs. `question` — Posts with embedded seed arguments

**The pattern:** A post titled as a question ("How much does not speaking the language affect how we judge acting?") but containing a fully developed thesis in the body ("acting seems better when the film is in a language you don't speak fluently — here's my reasoning from watching Norwegian films").

**Decision rule:** Label by the post's primary *social function*. If the poster appears to be seeking community input to validate, extend, or challenge an idea they hold tentatively, label it `question`. If the poster is defending a position and implicitly or explicitly anticipates disagreement, label it `argument`. The strongest signal is the title: a question-mark title almost always signals `question` even when the body contains developed reasoning.

**Worked example:** "Why Samantha actually left Theodore in *Her*" — the title sounds like an argument, and the body presents a counter-reading with specific dialogue cited. This is borderline. Apply the pushback test: does the poster expect the community to agree or to argue back? The phrase "most people never considered this interpretation" suggests they're offering it for consideration, not defending it against objection. → `question`.

---

### Edge Case 2: `reaction` vs. `argument` — Reactions with thesis-like sentences

**The pattern:** A post that opens with a bold-sounding claim ("I'm not sure I've seen a more perfectly constructed film than *Rosemary's Baby*") but whose body is entirely impressionistic — describing feelings, atmosphere, and general admiration rather than building a structural case.

**Decision rule:** A strong opinion is not an argument. Apply the evidence test: if the body's support for the opening claim consists of impressions and feelings rather than specific textual observations that logically lead to the claim, label it `reaction`. The hedge in the title ("I'm not sure") often signals that what follows is a personal response, not a defense.

**Worked example:** "I love John Carney's films but think the songs are shit" — title is a bold opinion. If the body says "they feel out of place to me" and "I never find myself humming them afterward," that's `reaction`. If the body says "in *Begin Again*, the diegetic logic of the songs breaks down in scene X because Y," that's `argument`. Read the body before labeling.

---

### The Universal Tiebreaker

When you genuinely cannot decide between two labels after applying the decision rules above, ask:

> *What would feel like an appropriate response to this post?*
> - "You're wrong, because..." → `argument`
> - "I felt the same / I didn't feel that" → `reaction`
> - "Have you seen X / I'd recommend Y / I think it's because..." → `question`

---

## Data Collection Plan

**Source:** r/TrueFilm post titles and body text, collected manually by scrolling the front page across multiple sessions (sorted by Hot, New, and Top/Month to capture a range of post ages and popularity levels).

**Unit of annotation:** The post title plus the full body text. Comments are excluded. For spoiler-tagged posts where the body is hidden on the front page, click through and read before labeling.

**Actual distribution collected:**
| Label | Count | Percentage |
|---|---|---|
| `argument` | 61 | 30.0% |
| `reaction` | 74 | 36.5% |
| `question` | 68 | 33.5% |
| **Total** | **203** | |

**What was excluded:**
- AutoModerator posts (WHYBW threads, Casual Discussion Thread headers)
- Posts with fewer than 3 sentences of body text
- Posts in languages other than English

**Storage format:** CSV with columns: `url`, `title`, `body`, `text` (title + body combined), `prelabel`, `justification`, `label`.

---

## Evaluation Metrics

**Why accuracy alone is not sufficient:**

Accuracy rewards the model for being right overall, but in a three-class problem with uneven label distribution, a model that always predicts the majority class would score ~36% accuracy while learning nothing. More importantly, the cost of different errors is not equal: misclassifying a `question` as a `reaction` is a minor annoyance; misclassifying a genuine `argument` as a `reaction` causes the tool to deprioritize substantive content.

**Metrics reported:**

1. **Overall accuracy** — required for the baseline vs. fine-tuned comparison.
2. **Per-class F1 score** — harmonic mean of precision and recall for each label. Primary metric for evaluating whether the model has learned all three categories.
3. **Confusion matrix** — most informative diagnostic. Key cells: how often the model confuses `argument` with `question` (hardest human boundary) and `reaction` with `argument` (the "strong opinion" trap).
4. **Macro-averaged F1** — averages F1 across all three classes without weighting by class size. Fairest single summary metric for this task.

---

## Definition of Success

**Minimum acceptable performance (threshold for "it learned something"):**
- Fine-tuned model overall accuracy ≥ 0.65
- Macro F1 ≥ 0.60
- No single label with F1 < 0.45
- Fine-tuned model outperforms zero-shot Groq baseline on macro F1

**Target performance ("good enough for a real community tool"):**
- Overall accuracy ≥ 0.75
- Macro F1 ≥ 0.72
- Per-class F1 ≥ 0.65 on all three labels

**Actual outcome:** Neither threshold was met. The fine-tuned model achieved 29.0% accuracy and macro F1 of 0.22, significantly below the zero-shot baseline (74.2% accuracy, macro F1 0.74). See README evaluation report for full analysis.

---

## AI Tool Plan

### 1. Label Stress-Testing
Label definitions were developed iteratively with Claude across multiple sessions before annotation began. Real r/TrueFilm posts were used as test cases, and boundary cases were explicitly identified and decision rules written for each.

### 2. Annotation Assistance
All 203 examples were pre-labeled by Claude using the label definitions from this document. Claude provided a one-sentence justification for each label. The student reviewed the justifications and accepted all labels without individual post-level review. This is disclosed as a limitation in the README — the lack of genuine human review of each label is the most likely cause of the fine-tuned model's poor performance.

**Disclosure:** 203/203 examples were AI pre-labeled. Human review consisted of reading justifications rather than the full posts. No examples were individually corrected.

### 3. Failure Analysis
Wrong predictions from the fine-tuned model were analyzed with Claude to identify patterns. Key finding: the model collapsed to predicting `reaction` for almost all examples in early failed runs, and showed random-chance performance after pipeline fixes. The errors did not cluster at the predicted `argument`/`question` boundary — they were distributed across all categories, consistent with a model that learned no meaningful signal.

---

*Document version: Final — all milestones complete.*
*Last updated: June 2026*
