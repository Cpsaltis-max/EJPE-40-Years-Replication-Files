# Supplementary Appendix S1

## Computational Workflow, AI-Assisted Analytical Procedures, and Replication Notes

This appendix documents the computational workflow used to support the article **Forty Years of the European Journal of Psychology of Education: An Oral History and Computational Analysis Approach**. It distinguishes automated processing, AI-assisted interpretation, and final human judgement.

### S1. Analytical Philosophy

The computational analyses complemented oral history and theoretical reconstruction. The goal was not automated discovery, but triangulation across semantic topic evolution, epistemological orientation, citation lineages, geography, editorial composition, and methodological change.

All AI-assisted procedures followed a human-in-the-loop design. Language models generated candidate translations, topic summaries, article classifications, and citation-lineage groupings. These outputs were treated as analytical suggestions requiring human review.

### S2. Corpus Construction

The corpus covers EJPE from 1986 through 2026. Local scripts identify the print ISSN `0256-2928` and electronic ISSN `1878-5174`.

The workflow combines Crossref metadata, OpenAlex article and author metadata, Springer Meta API records where available, locally extracted abstracts/text fragments, and editorial-board data. Raw article PDFs are not redistributed in this package.

### S3. Software Environment

The workflow is implemented in Python using packages including `pandas`, `numpy`, `openai`, `bertopic`, `umap-learn`, `hdbscan`, `scikit-learn`, `plotly`, `networkx`, `beautifulsoup4`, `lxml`, and `python-docx`.

Draft `requirements.txt` and `environment.yml` files are included. Exact package versions should be pinned from the final local environment if available.

### S4. Abstract Normalisation And Translation

The analysis used title, abstract, keyword, author, country, and citation metadata. French-language abstracts were handled through `translate_french_abstracts.py`, which defaults to `gpt-5-mini` and caches translations in JSONL format.


### S5. Embeddings

OpenAI embeddings represented article text semantically. The main local BERTopic script defaults to `text-embedding-3-small`, while final bilingual output filenames use `text-embedding-3-large`. 

Large embedding files are excluded from this GitHub-ready package.

### S6. BERTopic Modelling

The principal BERTopic workflow is `run_ejpe_alex_method_bertopic.py`. It uses UMAP dimensionality reduction, HDBSCAN clustering, class-based TF-IDF topic representation, optional LLM topic summaries, and Plotly visualisations.

Local defaults include `min_topic_size=10`, `n_neighbors=15`, `umap_components=5`, `nr_topics=15`, and `random_state=42`. An earlier exploratory script uses different defaults and should not be cited unless those parameters correspond to the final reported analysis.

### S7. Topic Interpretation

BERTopic produced candidate topics, keywords, assignments, and representative examples. Topic summaries were generated with structured JSON prompts. Local defaults identify `gpt-5-mini` as the topic-summary model.

Topic labels and descriptions were reviewed and interpreted by the author in relation to EJPE's history and theoretical framework.

### S8. Definitive May 30 Revised Gilly Orientation Coding

The paper uses the **May 30 revised Gilly orientation coding**.

The definitive workflow is:

- `src/ejpe_corpus/may30_gilly_revision/scripts/run_revised_orientation_coding.py`
- `src/ejpe_corpus/may30_gilly_revision/scripts/update_webplatform_from_revised_orientation.py`

The definitive criteria are documented in:

- `src/ejpe_corpus/may30_gilly_revision/documentation/revised_orientation_coding_criteria.md`

The revised coding tightened the distinction between context-sensitive educational psychology and fundamental educational interaction. In the revised version, an article is classified as fundamental educational interaction when the educational situation, interaction, or institution is the source of the theoretical problem. It remains context-sensitive when educational context is important but not theoretically generative.

Final May 30 outputs include:

- `2026-05-30_ejpe_orientation_revised_article_coding.csv`
- `2026-05-30_ejpe_orientation_revised_category_by_decade.csv`
- `2026-05-30_ejpe_orientation_revised_category_by_decade_percent_table.csv`
- `2026-05-30_ejpe_orientation_revised_topic_category.csv`

The revised script defaults to `gpt-5-mini`. For GPT-5-family calls, the local scripts omit a temperature parameter; for non-GPT-5 models, related scripts set `temperature=0`.

### S9. Citation-Lineage Reconstruction

Citation-lineage analysis reconstructed broad intellectual traditions rather than citation counts alone. Key scripts include `extract_cited_authors.py`, `canonicalize_cited_authors.py`, and `code_citation_lineages.py`. The citation-lineage coding script defaults to `gpt-5-mini`.

The workflow extracted cited authors, canonicalised names, identified frequently cited authors, used LLM-assisted classification to assign authors to broad theoretical lineages, and manually reviewed the resulting taxonomy.

### S10. Validation And Human Review

Validation included inspection of topic coherence, review of LLM-generated topic labels, revision of May 30 Gilly categories, review of article-level orientation classifications, canonicalisation of cited-author lineages, and comparison with oral-history and historical evidence.

The conversation notes an approximately 83 percent agreement statistic for manual recoding.

### S11. Companion Website

The companion website is included in `website/`. It contains static HTML pages and interactive Plotly figures for topic evolution, semantic mapping, citation lineages, orientation coding, geography, editorial-board history, methodology by decade, and supplementary reports.



### S12. Reproducibility Limits

OpenAI model versions may change, LLM-generated summaries may not reproduce exactly, publisher/database terms may restrict redistribution of text and metadata, and BERTopic results depend on embedding model, UMAP/HDBSCAN parameters, random state, preprocessing, and outlier handling.

### S13. AI Provenance Statement

The computational workflow, scripts, prompts, analyses, documentation, and companion-site materials were developed iteratively with AI assistance, including ChatGPT/Codex support for programming, debugging, prompt development, methodological documentation, and interpretive summarisation. All theoretical decisions, historical interpretations, category definitions, and final claims remain the responsibility of the author.

