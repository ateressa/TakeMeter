# TakeMeter
### A Discourse Quality Classifier for r/TrueFilm

TakeMeter is a fine-tuned text classifier that categorizes r/TrueFilm posts by their discourse mode: whether a post is making an argument, sharing a reaction, or asking a question. The project compares a fine-tuned DistilBERT model against a zero-shot Groq baseline on the same test set.

---

## Community

**r/TrueFilm** — "An in-depth discussion of film"

r/TrueFilm is a moderated Reddit community dedicated to serious film discussion. It enforces minimum post length and discourages low-effort content, producing discourse that is unusually varied in *kind*: the same front page contains sustained interpretive essays, personal viewing reactions, and open community questions. Members actively distinguish between posts that argue something and posts that merely share a feeling, making discourse quality a meaningful and measurable property of this community.

---

## Labels

Three mutually exclusive labels capture the dominant discourse modes on r/TrueFilm. The primary labeling rule is: **label by function, not by content** — ask what the post is trying to do (persuade, share, or invite) before applying any definition.

**`argument`** — A post that advances a specific interpretive or critical claim about a film or about film in general, supported by evidence from the film, film history, or comparative examples, written in a way that invites rebuttal. The rebuttal test: if you can write "That's wrong because..." in response, it's likely `argument`.

**`reaction`** — A post that shares a personal emotional or aesthetic response to a film without constructing a rebuttal-inviting claim. Strong opinions and analytical vocabulary do not automatically make a post `argument`; the question is whether the support is impressionistic ("it felt like") or textual ("in scene X, the editing does Y therefore Z").

**`question`** — A post whose primary purpose is to solicit information, recommendations, interpretations, or community opinions. Includes posts with seed arguments in the body, provided the overall structure invites community response rather than defends a position.

### Example Posts

| Label | Example |
|---|---|
| `argument` | "That dog line in Backrooms is the entire film" — explicitly counter-reads prevailing discourse, uses a specific moment as evidence that the film is about human memory rather than liminal horror. |
| `argument` | "The Center-framing Trend Needs to STOP" — traces a cinematographic pattern to its origin in *Fury Road* and argues subsequent films have misapplied it. |
| `reaction` | "Finally got around to watching The Thin Red Line... one of the most captivating war films... I wish it was even longer." — appreciative but no falsifiable claim. |
| `reaction` | "Seeing Jaws in a theatre for the first time" — entirely about the personal experience of watching in a nearly empty cinema. |
| `question` | "Good film recommendations set in the Middle East" — states a personal touchstone but the function is to receive titles from the community. |
| `question` | "What is Robert Altman's most underrated film?" — community poll with framing context, no claim being defended. |

---

## Data Collection

**Source:** r/TrueFilm post titles and body text, collected manually by scrolling the front page sorted by Hot, New, and Top/Month across multiple sessions in June 2026.

**Unit:** Post title + full body text, concatenated with a newline separator. Comments excluded. Posts with fewer than 3 sentences of body text excluded. Non-English posts excluded.

**Label distribution:**

| Label | Count | Percentage |
|---|---|---|
| `argument` | 61 | 30.0% |
| `reaction` | 74 | 36.5% |
| `question` | 68 | 33.5% |
| **Total** | **203** | |

**Train / Val / Test split:** 70% / 15% / 15% stratified by label, handled automatically by the notebook.

| Split | Size |
|---|---|
| Train | 142 |
| Validation | 30 |
| Test | 31 |

### Labeling Process

All 203 examples were pre-labeled by Claude (claude-sonnet-4-6) using the label definitions from `planning.md`. Claude provided a one-sentence justification for each label. The justifications were reviewed but not all individual posts were re-read before accepting labels due to time limitation. 

### Difficult Cases

Three posts that required careful application of decision rules:

**1. "How much does not speaking the language affect how we judge acting?"** — Contains a fully developed thesis in the body (acting seems better in languages you don't speak, supported by personal evidence from Norwegian films). Could be `argument` or `question`. Decision: labeled `argument` because the body anticipates counterarguments and defends a position rather than soliciting diverse community responses. Decision rule applied: if the poster is defending a position and anticipates disagreement, label `argument` even when the title is phrased as a question.

**2. "I'm not sure I've seen a more perfectly constructed film than Rosemary's Baby"** — Opens with a thesis-like claim but the body is entirely impressionistic. Could be `argument` or `reaction`. Decision: labeled `reaction` because the support consists of feelings and atmosphere rather than specific textual observations tied to a conclusion. Decision rule applied: a strong opinion is not an argument — read the evidence, not the claim.

**3. "Why Samantha actually left Theodore in Her [2013]"** — Title sounds like an argument, body presents a specific counter-reading with dialogue cited. Could be `argument` or `question`. Decision: labeled `question` because the framing ("most people never considered this") positions the post as offering an interpretation for community consideration rather than defending it against objection. Decision rule applied: label by social function — is the poster expecting pushback or consensus?

---

## Model and Training

**Base model:** `distilbert-base-uncased` — a 66M parameter distilled version of BERT, pre-trained on English text via masked language modeling. Chosen for its speed and suitability for fine-tuning on small datasets.

**Training approach:** Added a 3-class classification head on top of DistilBERT's `[CLS]` token representation. Fine-tuned all parameters end-to-end for 3 epochs using the HuggingFace `Trainer` API.

**Hyperparameters:**

| Parameter | Value | Rationale |
|---|---|---|
| Learning rate | 3e-5 | Tested 2e-5 and 3e-5; 3e-5 produced marginally better validation accuracy |
| Batch size | 16 | Standard for T4 GPU with this model size |
| Epochs | 8 | Default 3; increasing risked overfitting on 142 training examples |
| Weight decay | 0.05 | Tested 0.01 and 0.05; 0.05 provided slightly more regularization |
| Warmup steps | 50 | Gradual learning rate ramp-up to stabilize early training |
| Max sequence length | 512 | Increased from default 256 to capture more of each post body |

**Key hyperparameter decision:** Max sequence length was increased from 256 to 512 tokens after observing that many posts exceeded 256 tokens and were being truncated. The mean body length in the dataset is approximately 2,239 characters, and the title carries substantial classification signal that needed to be preserved alongside the body.

**Pipeline note:** A significant debugging challenge arose during training. The HuggingFace `Dataset.from_pandas` call retained the raw `text` column after tokenization, causing `DataCollatorWithPadding` to fail when attempting to tensorize string values. The fix was to call `remove_columns(["text"])` after tokenization. This bug caused multiple failed training runs that appeared to complete successfully but produced models with random-chance performance.

---

## Baseline Comparison

The zero-shot baseline used Groq's `llama-3.3-70b-versatile` with a structured prompt containing all three label definitions and one example post per label. The model was instructed to output only the label name.

**Baseline prompt structure:**
- Named the community and task
- Defined each label in plain language matching `planning.md`
- Provided one real r/TrueFilm example per label
- Instructed the model to output only the label name with no punctuation or explanation

0 of 31 test responses were unparseable — the prompt format produced clean, consistent output.

---

## Evaluation Report

### Overall Results

| Model | Accuracy | Macro F1 |
|---|---|---|
| Zero-shot Groq baseline | **0.742** | **0.74** |
| Fine-tuned DistilBERT | 0.290 | 0.22 |

The fine-tuned model performs significantly worse than the zero-shot baseline on every metric. This is a genuine failure of fine-tuning, not a close result.

### Per-Class Metrics (Baseline)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| argument | 0.75 | 0.67 | 0.71 | 9 |
| reaction | 0.88 | 0.64 | 0.74 | 11 |
| question | 0.67 | 0.91 | 0.77 | 11 |
| **macro avg** | **0.76** | **0.74** | **0.74** | 31 |

### Per-Class Metrics (Fine-Tuned)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| argument | 0.00 | 0.00 | 0.00 | 9 |
| reaction | 0.27 | 0.55 | 0.36 | 11 |
| question | 0.33 | 0.27 | 0.30 | 11 |
| **macro avg** | **0.20** | **0.27** | **0.22** | 31 |

### Confusion Matrix

See `confusion_matrix.png`. Key observations: the fine-tuned model predicted `argument` for 12 of 31 examples (6 true `reaction`, 4 true `question`, 2 true `argument`), and never successfully identified a true `argument` post while achieving argument precision of 0.00. The model has not learned to distinguish `argument` from the other two categories at all.

### Error Analysis

**Error 1 — "Goodbye to Language in 3D on a projector"** (True: `question`, Predicted: `argument`, confidence: 0.35)
The post asks whether it's possible to watch a specific film in 3D without specialized equipment. This is unambiguously a factual resource question. The model predicted `argument` with low confidence, suggesting it latched onto the film title and topic rather than the post's function. This error is consistent with a model that hasn't learned functional distinctions — it may be associating art-house film discussion with `argument` regardless of what the post is actually doing.

**Error 2 — "Nymphomaniac: Organizing a Life Around Lack"** (True: `argument`, Predicted: `reaction`, confidence: 0.36)
This is one of the strongest `argument` posts in the dataset — a sustained interpretive essay arguing Nymphomaniac is structured around Lacanian lack. The model predicted `reaction`. This is the most consequential type of error for the intended use case: the model is burying exactly the kind of analytical content TakeMeter is supposed to surface. The low confidence (0.36) suggests the model was uncertain, but its uncertainty resolved toward the wrong class.

**Error 3 — "Appreciation post for Lopushansky"** (True: `reaction`, Predicted: `argument`, confidence: 0.36)
The post shares enthusiasm for an underappreciated director — no analytical argument, purely appreciative. The model predicted `argument`. This reverses the error in Example 2: here the model labels a clear `reaction` as `argument`. Both errors at low confidence and in opposite directions suggest the model learned no meaningful distinction between `argument` and `reaction` — it is essentially guessing.

### Reflection: What the Model Learned vs. What Was Intended

The fine-tuned model did not learn the intended distinction between discourse modes. Based on the confusion matrix and error analysis, it learned weak surface associations — possibly between certain film titles or vocabulary and labels — rather than the functional distinctions that define the taxonomy.

The most likely cause is annotation quality. All 203 labels were assigned by an AI system (Claude) without genuine human review of individual posts. While the label definitions were precise and the justifications were reasonable, the annotation process lacked the human judgment that catches subtle boundary cases. With only 142 training examples and noisy labels, DistilBERT had insufficient signal to learn from.

A secondary cause is dataset size. 142 training examples is at the lower bound of what transformer fine-tuning can work with. The `argument`/`question` boundary — identified before annotation as the hardest case — requires the model to infer the poster's social intent from text, which is a subtle signal that may require more examples to learn reliably.

The zero-shot Groq baseline outperformed the fine-tuned model substantially (macro F1 0.74 vs. 0.22). This is not surprising in retrospect: a large language model with explicit label definitions in its context window has more information to work with than a small fine-tuned model trained on noisy annotations. The baseline result suggests the taxonomy itself is learnable — the failure is in the training data and process, not the task design.

**What would need to change for a working classifier:**
- Human annotation of all examples, with at least two annotators and inter-annotator agreement computed
- Minimum 400-500 examples per label (1,200-1,500 total)
- Annotation audit after every 50 examples to catch label drift
- Potentially a larger base model (BERT-base rather than DistilBERT) or few-shot prompting approach

---

## AI Tool Usage

**Label taxonomy design:** Developed iteratively with Claude across multiple sessions. Real r/TrueFilm posts were used as test cases to sharpen label definitions and identify boundary cases before annotation.

**Data annotation:** All 203 examples were pre-labeled by Claude (claude-sonnet-4-6) using the label definitions from `planning.md`. Claude provided a one-sentence justification per label. The student reviewed the justifications but accepted all labels without re-reading individual posts. This is disclosed as a limitation that likely contributed to poor fine-tuned model performance.

**Baseline prompt:** Written with Claude's assistance based on the label definitions in `planning.md`.

**Debugging:** The `text` column pipeline bug (causing training failure across multiple runs) was diagnosed with Claude's assistance by systematically inspecting dataset objects at each stage of the pipeline.

**Failure analysis:** Wrong predictions were analyzed with Claude to identify error patterns. All patterns were verified by manually reading the misclassified examples.

**Code generation:** The notebook was provided as a starter; no additional code was generated by AI tools beyond the diagnostic cells used during debugging.

---

## Repository Structure

```
takemeter/
├── README.md
├── planning.md
├── takemeter_labeled.csv        # Full annotated dataset (203 examples)
├── confusion_matrix.png         # Fine-tuned model confusion matrix
├── evaluation_results.json      # Baseline and fine-tuned accuracy
└── ai201_project3_takemeter.ipynb
```

---

## How to Reproduce

1. Open the notebook in Google Colab with a T4 GPU runtime
2. Run Section 1 — define label map, upload `takemeter_labeled.csv`
3. Run Section 2 — tokenize (apply `remove_columns(["text"])` fix after `make_dataset` calls)
4. Run Section 5 — add Groq API key and run zero-shot baseline
5. Run Section 3 — initialize model
6. Run Section 4 — fine-tune and evaluate

**Important:** After the `make_dataset` calls in Section 2, add the following before proceeding:
```python
train_dataset = train_dataset.remove_columns(["text"])
val_dataset   = val_dataset.remove_columns(["text"])
test_dataset  = test_dataset.remove_columns(["text"])
```
Without this fix the Trainer will silently fail to learn.
