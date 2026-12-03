# Prompt 01: <Explain photosynthesis>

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

```
## Result after change
Improved / No change / Worse
```

```
## Honest conclusion
```
Improving the prompt made the AI response clearer, shorter, and easier for students to understand. Adding a specific role, context, word limit, bullet points, and a real-life example helped produce a more useful answer.

Conclusion: A well-written prompt gives better results than a simple or unclear prompt. However, AI-generated answers should always be checked for accuracy before using them for learning.
```
