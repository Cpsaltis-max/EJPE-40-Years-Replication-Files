# EJPE 40 Years: Replication Materials

This repository contains computational replication materials for the paper:

**Forty Years of the European Journal of Psychology of Education: An Oral History and Computational Analysis Approach**

This cleaned version treats the **May 30 revised Gilly orientation coding** as the definitive coding used in the paper. Earlier Gilly coding scripts and pilot outputs are not part of the primary replication workflow.

## Source

The repository was assembled from the local EJPE analysis files in:

`C:\Users\cpsaltis\OneDrive - University of Cyprus\Documents\New project`

It has not been published or pushed to GitHub.

## Repository Structure

- `src/ejpe_corpus/`: corpus construction, metadata cleaning, translation, embeddings, BERTopic modelling, citation lineage, geography, methodology, and reporting scripts.
- `src/ejpe_corpus/may30_gilly_revision/`: definitive May 30 revised Gilly orientation-coding workflow used in the paper.
- `src/editorial_board/`: editorial-board plotting workflow.
- `website/`: static companion website files.
- `data/processed/`: selected processed tables used by the companion website.
- `outputs/`: selected compact output tables.
- `prompts/`: prompt templates and coding notes.
- `supplementary_materials/`: supplementary computational methods appendix.
- `docs/`: reproducibility, data availability, release, and license notes.

## Definitive Gilly Coding Workflow

Use this workflow for the paper's epistemological/orientation coding:

```powershell
python src/ejpe_corpus/may30_gilly_revision/scripts/run_revised_orientation_coding.py
python src/ejpe_corpus/may30_gilly_revision/scripts/update_webplatform_from_revised_orientation.py
```

The relevant documentation is:

- `src/ejpe_corpus/may30_gilly_revision/documentation/revised_orientation_coding_criteria.md`
- `src/ejpe_corpus/may30_gilly_revision/outputs/2026-05-30_ejpe_orientation_revised_method_note.md`

The final May 30 outputs are in:

- `src/ejpe_corpus/may30_gilly_revision/outputs/2026-05-30_ejpe_orientation_revised_article_coding.csv`
- `src/ejpe_corpus/may30_gilly_revision/outputs/2026-05-30_ejpe_orientation_revised_category_by_decade.csv`
- `src/ejpe_corpus/may30_gilly_revision/outputs/2026-05-30_ejpe_orientation_revised_category_by_decade_percent_table.csv`
- `src/ejpe_corpus/may30_gilly_revision/outputs/2026-05-30_ejpe_orientation_revised_topic_category.csv`

## Main Computational Workflow

1. Fetch and merge EJPE metadata from Crossref, OpenAlex, and Springer Meta where available.
2. Clean metadata and construct the abstract corpus.
3. Translate/normalise French abstracts where needed.
4. Generate OpenAI embeddings.
5. Fit BERTopic models and produce topic summaries.
6. Apply the May 30 revised Gilly orientation coding.
7. Extract and classify citation lineages.
8. Produce topic, geography, methodology, citation-lineage, editorial-board, and companion-site outputs.

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Set credentials in your local shell only:

```powershell
$env:OPENAI_API_KEY="your_openai_api_key_here"
$env:SPRINGER_META_API_KEY="your_springer_meta_api_key_here"
```

## Known Method Values From Local Scripts

- Main BERTopic script: `run_ejpe_alex_method_bertopic.py`
- Main topic-summary model default: `gpt-5-mini`
- May 30 revised Gilly coding model default: `gpt-5-mini`
- Citation-lineage coding model default: `gpt-5-mini`
- Topic model defaults in `run_ejpe_alex_method_bertopic.py`: `min_topic_size=10`, `n_neighbors=15`, `umap_components=5`, `nr_topics=15`, `random_state=42`
- Embedding model: local script default is `text-embedding-3-small`, while final bilingual output filenames use `text-embedding-3-large`.

## Not Included

- raw copyrighted article PDFs;
- full virtual environments;
- `.git` folders;
- Python cache folders;
- large embedding JSONL files and model-cache artifacts;
- private API keys or secrets;
- earlier non-revised Gilly coding script and pilot outputs.


