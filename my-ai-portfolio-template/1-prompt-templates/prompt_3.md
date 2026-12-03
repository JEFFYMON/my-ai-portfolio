# Prompt 03: <Zero shot vs Few Short>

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
* Unformatted Baseline Output:** With the weak prompt (*"Summarize the given text about transformers"*), all four tools defaulted to a single prose paragraph instead of structured bullet points.
* Inconsistent Tone & Technical Depth:** Without explicit tone or vocabulary rules, responses varied in formality—some simplified technical terms while others leaned too conversational.
* Word-Count & Filler Drift:** Even after adding constraints, models occasionally risked exceeding the strict 60-word cap or adding unnecessary introductory filler (e.g., *"Here is the summary:"*) unless explicitly restricted.
```
## Change made
```

* Added Structural & Length Constraints:** Specified **exactly 3 bullet points** and a **maximum of 60 words** to eliminate unstructured paragraph outputs.
* Enforced Technical Vocabulary:** Added the instruction *"Include technical jargons"* to retain key terms (*multi-head attention*, *tokens*, *word embedding table*, *parallelized computations*).
* Added Negative Grounding:** Included *"Do not add facts or citations that are not in the text"* to prevent outside extrapolation or hallucinations.
* Defined Formal Tone & Structure:** Added `TONE : EXPLAIN IN A FORMAL MANNER` and separated the prompt into clear labeled sections (`CONSTRAINTS`, `TONE`, `TEXT`).
```
## Result after change
Improved / No change / Worse
```
* Improved** — Adding explicit constraints (exactly 3 bullet points, maximum 60 words), formal tone instructions, technical jargon requirements, and negative grounding resolved the unstructured paragraph outputs and brought all four models into consistent, accurate alignment with the rubric.
```
## Honest conclusion
```
Explicit, structured prompting mattered far more than which LLM was used. Across ChatGPT, Gemini, Claude, and Copilot, shifting from a vague instruction to clear constraints (3 bullet points, 60-word cap, formal tone, and negative grounding) immediately fixed unstructured outputs and kept summaries faithful to the source text.

Even with strong prompts, however, models can still slip on strict word counts or add unnecessary conversational filler unless explicitly told not to—meaning structured prompts get you most of the way there, while a quick human check remains essential for tight formatting limits.
```
