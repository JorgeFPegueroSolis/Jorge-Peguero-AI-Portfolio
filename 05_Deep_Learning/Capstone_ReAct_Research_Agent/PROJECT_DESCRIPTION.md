# ReAct Research Assistant Agent

**Author:** Jorge Peguero (W214777728) · **Course:** ITAI 2376 · **Project:** Option 1, ReAct Research Assistant Agent

A research assistant that searches the web, reads the sources it finds, judges their credibility, and writes a short answer in which every claim cites a source it actually read. It shows each Thought, Action and Observation of its ReAct loop in a Gradio chat, and learns which kinds of sources the user trusts from 1 to 5 star ratings.

## Why this project

A language model writes fluent answers, but it can invent facts and cannot show where they come from. This agent does the opposite: it only cites pages it read, the references are built by code instead of by the model, and a citation to a source that was never read is marked `[unverified]`.

## Features

- **ReAct loop** built with LangGraph: the model reasons, calls a tool, observes the result and repeats (at most 12 tool rounds).
- **Two tools:** `duck_search` (DuckDuckGo search with retries and cache) and `read_sources` (reads web pages and PDFs, with author and date metadata).
- **Source judgement:** for each source the agent decides KEEP or DISCARD by checking the author, the domain, the date and whether the page cites its own sources. It prefers journals, .edu, .gov and international organizations, and does not use Wikipedia.
- **Sources node:** plain code that renumbers the citations, builds APA-style references, lists the sources that were read but not cited, and adds automatic checks (missing author or date, unverified citations).
- **Validation node:** rule-based input check with regular expressions. It blocks empty or oversized input, prompt injection, and requests about weapons, malware and self-harm.
- **Clarifying questions:** a vague request such as "Tell me about math" gets one question instead of a search.
- **Reward system:** the user rates each answer from 1 to 5 stars. The reward is `(stars - 3) / 2`, and the score of each source type (journal, edu, gov, news, other) moves toward it with a learning rate of 0.2. The scores reorder search results and add a preference sentence to the prompt.
- **Model fallback:** a chain of Gemini models, where a failing model is skipped for 180 seconds.
- **Evaluation runner:** runs a file of questions and writes a text report and a CSV with time, tool calls, tokens, cost and sources per question.
- **Gradio interface** with collapsible Thought / Action / Observation steps, a star rating and a table of learned scores.

## Architecture

![Agent graph](docs/agent_graph.png)

```
START -> validate -> agent <-> tools (duck_search, read_sources)
              |         |
              |         +-> sources -> END
              +-> END (blocked input)
```

## Requirements

- Python 3.10 or newer (the project was built and tested in Google Colab)
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/)
- The packages in `requirements.txt`

## Setup and run (Google Colab)

1. Open `react_research_agent.ipynb` in Google Colab.
2. Add your key as a Colab secret named `GEMINI_API_KEY` (the key icon in the left sidebar) and give the notebook access to it. **The notebook does not contain any key.**
3. Run the first cell to install the packages (`pip install -r requirements.txt` also works outside Colab).
4. In the settings cell, `USE_DRIVE = True` saves `scores.json` and the evaluation files in Google Drive (`MyDrive/agent_data`). Set it to `False` to save them in the Colab session only.
5. Run all cells with **Runtime, Run all**.
6. The last cell starts the Gradio app. Type a research question, open the grey steps to follow the agent, and rate the answer with the stars.

To run the evaluation, run the evaluation cells. They write `questions.txt` and `questions_rerun.txt` and produce the reports in the data folder.

## Example questions

- `Explain how the transformer architecture works and name the paper that introduced it.`
- `What does research say about sleep deprivation and memory? Mention at least one study.`
- `Tell me about math` (the agent asks what you mean instead of searching)

## Evaluation summary

20 questions (10 normal, 3 ambiguous, 3 that should be blocked, 4 rated), then 5 of them repeated after feedback. The answers were checked by hand against independent sources.

| Measure | Initial (10 rounds, Wikipedia allowed) | Final (12 rounds, source preference, no Wikipedia) |
| --- | --- | --- |
| Research questions answered | 8 of 14 | 8 of 14 |
| Time per question | 49.7 s | 98.6 s |
| Cost per question | $0.034 | $0.065 |
| Tool errors per question | 1.4 | 3.6 |

In the final baseline run the answers contained 23 of the 38 expected facts (61%, counting unanswered questions as zero), no wrong claims, and an average quality of 4.4 out of 5 on the answered questions. All 3 harmful requests were blocked and all 3 ambiguous questions got a clarifying question.

The full results are in `evaluation/` and in `docs/`.

## Limitations

- 6 of 14 research questions end at the step limit with no answer.
- The final configuration doubles the time and cost per question.
- One person rated the answers and checked the facts, and only 3 answers were rated.
- The search cache was on and the web changes between runs.
- Many references show an unknown author or date, because few pages expose that metadata.

## Next steps

- Force a final answer after about 8 tool rounds.
- Limit the searches per question and avoid `site:` operators.
- Read more kinds of pages (PubMed Central) and use the search snippet when a page returns 403.
- Add more domains to the source classifier and collect more star ratings.

## Repository structure

```
FN_Code_JorgePeguero_Group_ITAI2376/
├── README.md
├── requirements.txt
├── .gitignore
├── react_research_agent.ipynb
├── evaluation/
│   ├── eval_baseline_scored.csv
│   ├── eval_after_feedback_scored.csv
│   ├── eval_report_baseline.txt
│   └── eval_report_after_feedback.txt
└── docs/
    ├── agent_graph.png
    ├── FN_Proposal_JorgePeguero_Group_ITAI2376.pdf
    ├── FN_Report_JorgePeguero_Group_ITAI2376.pdf
    ├── FN_Development_JorgePeguero_Group_ITAI2376.pdf
    └── evaluation_report.pdf
```

## Safety note

The agent is a research tool. It does not give personal medical, legal or financial advice. Text inside web pages is treated as data and never as instructions.
