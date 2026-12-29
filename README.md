# Hi, I'm Raj Kumar Biswokarma

**Machine Learning Engineer in Kathmandu, Nepal.** I build LLM systems, then measure whether they really work.

## About me

I'm an ML engineer with 3+ years of experience taking AI systems from first prototype to deployment. I started in computer vision, tracking players and recognising actions in sports video. I then moved into document AI, and now work mostly on LLM applications and real-time agents.

The part I care about most is evaluation. It's easy to make an LLM demo look good, and much harder to know when it's wrong. So I build test sets, add checks in plain code, and block a release when the numbers aren't good enough.

**What I do**

- **LLM applications:** structured extraction, agents, hybrid search and prompt design
- **Evaluation and guardrails:** test sets, LLM-as-judge, quote checking and hallucination testing
- **Real-time systems:** live transcripts, streaming, retries and fallbacks
- **Cost and speed:** finding what makes a pipeline slow or expensive, and fixing it
- **Computer vision:** action recognition, detection and tracking

**Background**

- AWS Certified Machine Learning – Specialty (2025)
- Micro Degree in Artificial Intelligence, Fusemachines (2024)
- BSc in Computer Science and Information Technology (2022)
- Languages: English and Nepali

**Learning next:** LLM fine-tuning (LoRA) and vector databases at scale

## Highlights

- Cut answers with made-up timestamps from 47 to 5 out of 127 in testing, using a new citation format and rules
- Cut a live-call assistant's processing time from about 10 minutes to 3
- Raised LLM extraction accuracy from 80% to 96% on real estate financial documents
- Cut resume-parsing cost by about 74% with no loss of quality in testing
- Raised action-recognition accuracy from 63% to 86% on sports video

## Personal GenAI projects

The code for these two is private for now.

- **PlayCorpus:** turns a book PDF into a script where every line of dialogue is matched to its speaker. It combines rules with a small language model running locally (Qwen3-8B), so there are no API costs. It matched 95% of 342 test lines, against 48.5% with rules alone. The test labels were drafted with AI and still need a full human check.
- **SEO article generator** (freelance project): a LangGraph agent plans, writes and checks articles. Code checks and an LLM judge then score each one on seven measures.

## Work projects

Built for enterprise products. The code and client names are confidential, so these are short summaries.

| Project | What I built | Main tools |
|---|---|---|
| **Interview Q&A guardrails and evaluation** (2026) | Checks that every quote really appears in the transcript, handling for protected topics and prompt injection, and 10 LLM-judge metrics that can block a release | Gemini, Google ADK, Python |
| **Live-call intake assistant** (2026) | Listens to hiring calls, extracts role requirements, spots gaps and conflicts, and suggests questions in real time | Gemini, FastAPI, Server-Sent Events, Docker |
| **Consent-withdrawal detection** (2026) | Detects when someone withdraws consent during a call, with retries, a fallback region and a regression test set | Gemini, Vertex AI, FastAPI |
| **Resume-parsing cost reduction** (2026) | Basic and advanced parsing modes, so the expensive parse runs only when needed | Gemini, Python, pytest |
| **Retail web-scraping agent** (2026) | Finds and collects product catalogues across retail sites, with human review | Gemini, browser automation |
| **Lending document platform** (2024–2026) | Classifies, extracts and cross-checks loan documents, generates schemas for new document types, and matches deals to lenders | Gemini, Vertex AI, Google ADK, FastAPI |
| **Deal email triage** (2025–2026) | Extracts deal details from emails, finds matching loan settings with hybrid search, and flags each deal for review | Gemini, Google ADK, BM25, embeddings |
| **Insurance spreadsheet extraction** (2024) | Maps messy column headers to standard fields using rules, a fine-tuned embedding model and an LLM fallback | Sentence Transformers, GPT-4o, Streamlit |
| **Sports video analytics** (2023–2024) | Team project: action recognition, ball and player tracking, and player re-identification | PaddlePaddle, PyTorch, OpenCV |

## Public projects

- **[Road Accident Severity](https://github.com/RajKumarBiswokarma/RoadAccidentSeverityPrediction):** I found data leakage in my own model. Its 92% accuracy was really 80%, so I rebuilt the evaluation and documented what went wrong.
- **[Data Science with Python](https://github.com/RajKumarBiswokarma/datascience-7_8):** course notebooks from Python basics to deep learning, plus an introduction to LLMs.

## Courses I teach

Solved class notebooks with theory, exercises and full solutions. I add each new day after teaching it.

- **[Data Science and Machine Learning](https://github.com/RajKumarBiswokarma/data-science-and-machine-learning):** NumPy, AI-assisted analytics, and loading, cleaning and filtering data with Pandas so far.
- **[Python and Data Structures](https://github.com/RajKumarBiswokarma/python-data-structures):** Python basics, functions, recursion, lists and tuples so far.

## Tools

**LLMs:** Gemini, Vertex AI, Google ADK, LangGraph, Ollama, structured output, hybrid search, LLM-as-judge  
**ML:** PyTorch, scikit-learn, Sentence Transformers, PaddlePaddle  
**Backend:** Python, FastAPI, Docker, PostgreSQL, pytest

## Contact

- **Email:** [biswokarma.raj.123@gmail.com](mailto:biswokarma.raj.123@gmail.com)
- **LinkedIn:** [raj-kumar-b-k](https://www.linkedin.com/in/raj-kumar-b-k-4594b2196/)
