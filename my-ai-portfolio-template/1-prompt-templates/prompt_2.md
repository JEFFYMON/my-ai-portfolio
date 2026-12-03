# Prompt 02: <Summarize the given text about transformers>

**Task:** what I wanted the AI to do

## Weak prompt (before)
```
Summarize the given text about transformers.
```

## Improved prompt (after)
```
Summarize the text below

CONSTRAINTS :
- Maximum of 60 words
- Exactly 3 bullet points
- Include technical jargons
- Do not add facts or citations that are not in the text

TONE : EXPLAIN IN A FORMAL MANNER

TEXT : In deep learning, the transformer is a family of artificial neural network
architectures based on the multi-head attention mechanism, in which text is converted
 to numerical representations called tokens, and each token is converted into a vector
via lookup from a word embedding table. Because transformers do not process tokens one at
a time, their computations can be parallelized across sequence positions, enabling efficient
training on large datasets. The original version of the transformer architecture was proposed
in the 2017 paper "Attention Is All You Need" by researchers at Google.
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | before | 4 | 3 | 3 | 4 |
| ChatGPT | after | 5 | 4 | 5 | 5 |
| Gemini | before | 5 | 2 | 4 | 5 |
| Gemini | after | 5 | 4 | 5 | 5 |
| Claude | before | 4 | 4 | 3 | 4 |
| Claude | after | 5 | 4 | 5 | 5 |
| Copilot | before | 5 | 2 | 3 | 5 |
| Copilot | after | 5 | 5 | 5 | 4 |

## Failure observed
```
* Unconstrained Baseline ("Before") Failures:** When given the generic prompt (*"Summarize the given text about transformers"*), all four models defaulted to continuous prose paragraphs instead of structured bullet points. Because no tone or technical-depth guardrails were specified, outputs varied in register—ranging from overly conversational overviews (Copilot) to dense, unformatted summaries without clear visual hierarchy.
* Strict Word-Limit & Formatting Drift ("After"):** Even with explicit constraints, models occasionally risked exceeding the 60-word ceiling or adding unnecessary conversational lead-in text (e.g., *"Here is a formal summary:"*) unless explicitly restricted from including introductory filler.
* Hallucination / Extrapolation Risk:** Without the negative constraint (*"Do not add facts or citations that are not in the text"*), models tend to pull external knowledge about transformers (such as naming Vaswani et al., BERT, or GPT) rather than staying strictly grounded in the provided passage.
```
## Change made
```
Change made

* Added Structural & Length Constraints:** Replaced the open-ended *"Summarize the given text"* instruction with explicit output boundaries—specifically requiring **exactly 3 bullet points** and a **maximum of 60 words** to enforce concise, scannable formatting.
* Enforced Technical Vocabulary Retention:** Added the directive *"Include technical jargons"* so models preserve domain-specific terminology (*multi-head attention*, *tokens*, *word embedding table*, *parallelized computations*) rather than oversimplifying the text.
* Added Negative Grounding Constraint:** Included *"Do not add facts or citations that are not in the text"* to prevent models from extrapolating outside knowledge (e.g., naming authors or downstream architectures) and keep outputs strictly faithful to the source passage.
* Specified Register / Tone:** Explicitly defined `TONE : EXPLAIN IN A FORMAL MANNER` and separated the prompt into clear labeled sections (`CONSTRAINTS`, `TONE`, `TEXT`) so all four LLMs followed uniform formatting and stylistic expectations.
```
## Result after change
Improved / No change / Worse
```
## Result after change
**Improved** — Adding explicit structural constraints (3 bullet points, $\le 60$ words),
formal tone instructions, technical vocabulary requirements, and negative grounding
rules resolved the unstructured paragraph
output from the baseline prompt, bringing all models into consistent, concise, and
factual alignment with the rubric.
```
## Honest conclusion
```
## Honest conclusion

Structured prompting made a far bigger difference than switching between models. Across ChatGPT, Gemini, Claude, and Copilot, moving from a vague instruction to explicit constraints (bullet count, word limit, formal tone, and negative grounding) immediately eliminated unstructured paragraphs and kept outputs focused on the source text.

That said, LLMs are still imperfect at strict quantitative limits—models can occasionally drift past exact word caps or sneak in brief conversational filler unless explicitly told not to. For real-world tasks, a well-structured prompt gets you 90% of the way to a reliable, consistent output, while a quick human check remains essential for enforcing tight word counts and verifying zero hallucination.
```
