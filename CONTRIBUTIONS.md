# Open-source contribution log

A submitted pull request is not a merged contribution. Changes below were prepared with AI assistance and checked against the upstream files and data.

## December 2026

[DataTalksClub LLM Zoomcamp — PR #196](https://github.com/DataTalksClub/llm-zoomcamp/pull/196): document-grouped tuning/holdout split for retrieval parameter evaluation. It explains how to select boosts on tuning questions, freeze them, and report held-out results without removing FAQ documents from the search index.

Validation: executed the exact split example against the course's 395-question CSV. The result has 315 tuning and 80 held-out questions, no overlapping document IDs, a complete partition, and identical group assignments when input row order is reversed. Whitespace checks pass.

Status at submission: **open; awaiting upstream review**. No acceptance or course-completion claim is made.
