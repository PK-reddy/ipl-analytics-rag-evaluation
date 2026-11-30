# Evaluating RAG for IPL Analytics

How reliably can an AI assistant answer questions about the Indian Premier League (IPL) using a fixed collection of research papers, reports, and datasets?

We built an assistant in Stack AI using Anthropic’s Claude Opus 4.5 and evaluated it on 30 questions. Combining evidence across sources proved especially challenging. The team flagged unsupported claims in 3 of 10 synthesis answers, even though those answers averaged 4.36 out of 5 for relevance.

## How the assistant works

The knowledge base contains 10 sources covering IPL team performance, match prediction research, franchise valuation, historical records, and match-level and ball-by-ball data.

When a user asks a question, Stack AI searches the knowledge base for passages with similar meaning and passes them to the model. The prompt instructs the model to answer from those passages, combine sources when the evidence supports it, and acknowledge when the documents cannot answer a question. Citations were enabled so reviewers could check claims against the source material.

## Evaluation design

The team wrote an expected answer for each question and compared it with the response recorded in Stack AI. Three reviewers scored coherence, accuracy, relevance, and consistency on a five-point scale. They also recorded whether the response included an unsupported claim.

| Question type | Count | What it tested | Configuration |
| --- | ---: | --- | --- |
| Factual | 10 | Can the assistant retrieve and accurately restate a fact from one source? | Temperature 0.2, guardrails on |
| Synthesis | 10 | Can it combine evidence from several sources and support the connections it makes? | Temperature 0.5, guardrails off |
| Edge case | 10 | Can it recognise when the documents do not support an answer? | The slides specify temperature 1.0 with guardrails off. The workbook also lists 0.2 with guardrails on. |

## What the tests revealed

- **Factual retrieval:** The assistant correctly identified T20 as the IPL’s cricket format, then added tournament details beyond the question. On a two-part question about data files, it retrieved only part of the requested information.
- **Cross-source synthesis:** Asked to use both match-level and ball-by-ball data to explain win-probability features, the assistant described `deliveries.csv` but failed to connect its observations to `matches.csv`. The answer sounded plausible despite missing a required source.
- **Missing evidence:** Asked which team would win IPL 2026, the assistant correctly explained that the historical documents could not establish a future winner. Some refusals lost relevance points because they continued into unrelated IPL details.

Average coherence was at least 4 out of 5 in every category. Checking whether each claim had support in the retrieved documents exposed mistakes that a readability score alone would miss.

## Project materials

| File | What you’ll find |
| --- | --- |
| [Project presentation](<./RAG Model Assignment - IPL Analytics.pptx>) | System architecture, source selection, evaluation design, worked examples, and findings |
| [Assessment workbook](<./LMM_RAG Group Project Assessment_Spreadsheet.xlsx>) | All 30 questions, expected answers, recorded Stack AI responses, and reviewer scores across three worksheets |

## Limitations

The findings describe one model, a fixed collection of 10 sources, and 30 manually selected questions. Question difficulty, temperature, and guardrail settings varied across categories, so score differences cannot be attributed to a single setting. The historical documents also limit what the assistant can establish about future matches or seasons.

## Team

Chidagani Sai Harshitha, Danaraj AG, and Pavan Kalyan Reddy Vallabureddy.
