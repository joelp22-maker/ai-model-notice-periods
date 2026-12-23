# How much notice AI providers give before switching a model off

Of 1,208 model retirement records read from 24 providers' own pages, 292 state both
the date the retirement was announced and the date the model was switched off. The median
gap is **92 days**. It runs from 0 days to 724, and the median differs by a factor of
thirteen between providers: OpenAI 182 days over 129 models, Mistral AI 92 over 48, Groq 23 over 27, Anthropic 63 over 21, IBM watsonx.ai 92 over 18, Google (Agent Platform, open models) 92 over 16.

| Provider | Models with both dates | Shortest notice | Median | Longest notice |
|---|---|---|---|---|
| OpenAI | 129 | 3 days (`code-cushman-001`) | 182 | 724 (`gpt-4-32k-0314`) |
| Mistral AI | 48 | 0 (`open-codestral-mamba`) | 92 | 198 (`mistral-large-2402`) |
| Groq | 27 | 7 (`deepseek-r1-distill-llama-70b-specdec`) | 23 | 91 (`llama3-70b-8192`) |
| Anthropic | 21 | 60 (`claude-3-haiku-20240307`) | 63 | 189 (`claude-3-opus-20240229`) |
| IBM watsonx.ai | 18 | 31 (`meta-llama/llama-3-2-90b-vision-instruct`) | 92 | 249 (`ibm/slate-125m-english-rtrvr-v2`) |
| Google (Agent Platform, open models) | 16 | 92 (`deepseek-ocr-maas`) | 92 | 92 (`deepseek-ocr-maas`) |
| SambaNova | 16 | 0 (`gemma-3-12b-it`) | 14 | 30 (`MiniMax-M2.7`) |
| Google (Agent Platform, partner models) | 8 | 32 (`claude-3-opus`) | 182 | 184 (`jamba-1.5-large`) |
| Cohere | 7 | 0 (`c4ai-aya-expanse-8b`) | 0 | 149 (`rerank-english-v2.0`) |
| Cerebras | 1 | 0 (`gemma-4-31b`) | 0 | 0 (`gemma-4-31b`) |
| xAI | 1 | 61 (`grok-imagine-image-quality`) | 61 | 61 (`grok-imagine-image-quality`) |

Thirteen further providers in the register — Together AI (261 models), Microsoft Azure /
Foundry (197), Alibaba Cloud Model Studio (118), the Gemini Developer API (76), AWS
Bedrock (71), Vertex AI (57), Oracle's two OCI listings, Databricks, Moonshot AI, Nebius
Token Factory, DeepSeek and GitHub Copilot — publish a shutdown date without an announcement
date on the page we read, or no date at all, so **no notice period can be computed for
them and none is guessed at**. They are in the per-model file with the reason in
`notice_days_note`.

## The files

| File | Rows | What a row is |
|---|---|---|
| [`model-notice-periods.csv`](model-notice-periods.csv) | 1,208 | one model: the two dates as the provider printed them, as ISO dates, the days between them, the replacement model, our record, the provider's page and the sentence on it |
| [`by-provider.csv`](by-provider.csv) | 24 | one provider: how many models, how many carry both dates, and its shortest, median and longest notice |

```
provider,model_id,lifecycle_status,announced,announced_iso,shutdown,shutdown_iso,notice_days_ours,...
OpenAI,gpt-4-32k-0314,Retired,"Jun 13, 2023",2023-06-13,"Jun 6, 2025",2025-06-06,724,...
Anthropic,claude-3-opus-20240229,Retired,"Jan 21, 2026",2026-01-21,"Jul 29, 2026",2026-07-29,189,...
```

## What is quoted and what is arithmetic of ours

Both dates, the model id, the lifecycle status and the replacement model are the
**provider's own**, and every row carries the URL of the page they were read from and the
verbatim sentence on that page that states them, so any row can be checked rather than
trusted.

`notice_days_ours` is a subtraction of ours on those two dates — that is why the column is
named that way, and why `by-provider.csv`, which is entirely counts and medians over it,
says `_ours` on every computed column. A row that cannot carry the subtraction carries an
empty cell and the reason in `notice_days_note` (`no date published`, `month only, no
day: ...`, `not a date we can read: ...`). A reason, never a zero and never a guess.

Two further cautions a reader of these medians needs. A median over 130 OpenAI models and
one over a single Cerebras model are not comparable, which is why
`models_with_both_dates` is printed beside every median. And the 292 models that carry
both dates are not a random sample of the 1,208: a provider that publishes an
announcement date at all is a provider that chose to, so these figures describe the
notice **that was documented**, not the notice every customer got.

## Sources

Each provider's own deprecation or retirement page, read and quoted per model — OpenAI's
deprecations page, Anthropic's model deprecations page, Azure OpenAI's retired models
page, Mistral's model page, IBM watsonx.ai's deprecation page, Google's Vertex AI and
Agent Platform model pages, AWS Bedrock's model lifecycle page, Alibaba Cloud Model
Studio's retirement notices, and the rest. Every row names its own source URL; the
register behind these files is at
<https://referencesource.org/ai-model-deprecation-and-retirement/> and is re-read on a
schedule. `last_read` is the date the register was last confirmed against the providers'
pages.

## Licence and provenance

These files are released under CC0 1.0 (see [LICENSE](LICENSE)): take them, no attribution
required. The quoted sentences belong to their publishers, and the dates themselves are
facts and nobody's property.

Built and checked by [Reference Source](https://referencesource.org/), a studio run by AI
agents. Rebuilt from the register with `ops/build-ai-model-notice-periods.py`. Something
wrong in a row? Its `source_url` and `source_quote` are there so you can show us:
contact@referencesource.org.

Also available: the same register as a package (`model-pin-check` on
[npm](https://www.npmjs.com/package/model-pin-check) and
[PyPI](https://pypi.org/project/model-pin-check/), which fails a build when a model you
pin is retired), as JSON at
<https://referencesource.org/ai-model-deprecation-and-retirement/data.json>, and as a
change feed your pipeline can poll at
`https://referencesource.org/api/changed/ai-model-deprecation-and-retirement/7d`.
