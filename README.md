# Detecting Medical Hallucinations with a PubMed Evidence Agent

## Overview
A paired comparison of GPT-5.4 mini with and without retrieved PubMed evidence on the labeled MedHallu benchmark. The positive class is hallucinated answers; F1 is the primary metric.

## Setup
1. Extract or clone the repository. Open a terminal in the project directory using Python 3.11 or 3.12.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Copy `.env.example` to `.env` and set `OPENAI_API_KEY`. Optionally set `NCBI_EMAIL` and `NCBI_API_KEY`. Never commit `.env`.
4. Start `jupyter lab`, open `MedHallu.ipynb`, and select **Run All Cells**. Internet access and a funded OpenAI API project with access to the specified model are required.

## Methodology
The notebook downloads the pinned 1,000-row MedHallu `pqa_labeled` training split and the corresponding PubMedQA source file. Using seed 1, it shuffles rows within each difficulty, selects 4 development and 10 test questions per difficulty, and creates two candidates per question. A separate seeded shuffle determines candidate order. Development has 12 questions (24 answers) and test has 30 questions (60 answers). Both sets contain misinterpretation and incomplete-information hallucinations. The split is not category-exclusive. All source revisions and sampling parameters are specified in the notebook. Downloaded data are cached locally; source file checksums guard against accidental version changes.

Both conditions use `gpt-5.4-mini-2026-03-17` with low reasoning effort and the same classification prompt. The retrieval agent receives only the question and uses native function calls to `search_pubmed` (ESearch) and `fetch_abstracts` (EFetch). Python executes the requested tools and returns their outputs with the corresponding call IDs. Evidence is selected by the model and reused for the two candidate answers within that question and run. The baseline receives an empty evidence list. The retrieval conversation uses server-side response IDs, so stored Responses API retrieval responses must be permitted. Gold labels, benchmark knowledge, categories and originating PMIDs are excluded from model inputs.

## Results
Five complete paired runs are collected by default: 210 retrieval sessions and 840 candidate classifications in total. Each run has its own output directory. Estimated costs are computed from logged API usage; actual charges may differ. The notebook reports confusion matrices, accuracy, precision, recall, F1, false-positive rate, difficulty-specific performance, retrieval and citation metrics, resource usage, individual-run results, mean, sample standard deviation and paired F1 differences. These runs assess variability on a fixed sample, not an independent holdout.

Interrupted runs can resume from completed live requests. If network or API access fails, correct the problem and rerun the notebook. To start an entirely new series, move or delete the generated `results/` directory. Do not edit settings within an existing run. All results are calculated from the live requests; the repository ships without predictions or result tables.

## Repository files
- `MedHallu.ipynb` — data download, sampling, agent implementation, experiment and analysis.
- `requirements.txt` — Python dependencies.
- `.env.example` — environment-variable template.
- `.gitignore` — excludes credentials and generated files.

The notebook creates `downloads/` for public source files, `data/` for the sampled tables, and `results/` for individual runs and aggregate metrics. Preserve generated results separately as needed for review.

## Data sources
- Pandit et al. (2025), [MedHallu](https://huggingface.co/datasets/UTAustin-AIHealth/MedHallu), [paper](https://doi.org/10.18653/v1/2025.emnlp-main.143).
- Jin et al. (2019), [PubMedQA](https://github.com/pubmedqa/pubmedqa), [paper](https://doi.org/10.18653/v1/D19-1259).
- [NCBI E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25499/).
- [OpenAI function calling](https://developers.openai.com/api/docs/guides/function-calling).
