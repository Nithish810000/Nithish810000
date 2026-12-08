# Project-based learning plan

Start: 8 December 2026. Suggested pace: 6–8 hours per week; adjust around college and hackathon commitments. No paid enrolment or API spend is required to begin. This tracker does not claim course completion or certification.

## 1. GitHub Actions — first sessions

[Official Hello GitHub Actions exercise](https://github.com/skills/hello-github-actions) · [My practice repository](https://github.com/Nithish810000/github-actions-lab)

- [ ] Read the generated exercise instructions and explain each workflow trigger.
- [ ] Write a small failing test on a branch and inspect the CI failure.
- [ ] Fix the test, open a PR, and explain permissions, dependency installation, and artifacts.
- [ ] Review the CI workflows added to my portfolio and reproduce the commands locally.

Evidence: a PR demonstrating failure → fix → passing check, plus a short explanation in my own words. Assisted workflow creation alone is not course completion.

## 2. LLM Zoomcamp — main track, roughly weeks 1–4

[Free official materials](https://github.com/DataTalksClub/llm-zoomcamp). Follow the current syllabus at your own pace; the full course is longer than this introductory block.

- [ ] Agentic RAG: trace ingestion → retrieval → answer and identify which steps require an LLM.
- [ ] Vector search: compare sparse, dense, and hybrid search on the same queries.
- [ ] Evaluation: review TEIR's provisional judgments, correct at least 20 by reading the source, and have another person independently review a subset.
- [ ] Monitoring: record query failures, latency scope, and user feedback without logging private source text.
- [ ] Build a new held-out evaluation set before changing retrieval parameters.
- [ ] Explain a failed retrieval and propose a fix without tuning against the published test set.

Evidence: a benchmark note with reviewed labels, measured results, failure cases, and a PR. Paid model exercises are optional and need my own budget decision.

## 3. Machine Learning Zoomcamp — roughly weeks 5–8

[Free official materials](https://github.com/DataTalksClub/machine-learning-zoomcamp). Use the full self-paced sequence for foundations as needed.

- [ ] Train logistic regression and explain TF-IDF features and class imbalance.
- [ ] Explain train/validation/test separation and why translations must share a group.
- [ ] Reproduce the Civic Router comparison and interpret the per-language confusion matrices.
- [ ] Collect a properly licensed dataset and get native Tamil review before claiming real-world performance.
- [ ] Evaluate genuine out-of-domain examples and calibrate a review threshold on validation data.
- [ ] Deploy a test service behind appropriate access controls and check its health and error responses.

Evidence: a reproducible model report and an independently reviewed holdout. Existing synthetic results are practice evidence only.

## 4. Hugging Face LLM Course — after the foundations

[Official free course](https://huggingface.co/learn/llm-course/chapter1/1)

- [ ] Work through Transformer models, tokenizers, datasets, and fine-tuning.
- [ ] Explain the difference between a frozen encoder + classifier and full fine-tuning.
- [ ] Train a small model on licensed data using a fixed split.
- [ ] Publish a model card covering provenance, limits, language performance, and reproducibility.
- [ ] Reproduce results in a clean environment.

Evidence: my own notebook, training configuration, model card, and evaluation. A repository or model upload is not a certificate.

## Weekly reflection template

Date:

- What I studied and can explain:
- What I changed myself:
- Test/result evidence:
- What failed and why:
- AI assistance used:
- Next question:

## Assisted engineering starting point

The December 2026 portfolio work adds CI, repository documentation, a public-document retrieval comparison, a restored ClearDay runtime, and a fictional multilingual classification experiment. These are starting materials to understand and improve, not automatically completed lessons.
