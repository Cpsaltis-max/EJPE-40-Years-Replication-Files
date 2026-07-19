# Citation Lineage Prompt Template

The local script `code_citation_lineages.py` groups frequently cited authors into historically interpretable intellectual lineages.

Template:

```text
You are helping classify cited authors in the history of educational psychology.

For each cited author, assign a broad intellectual lineage that is historically interpretable for EJPE.

Use known intellectual traditions such as:
- interactionist constructivism
- sociocultural theory
- motivation and self-regulation
- psychometrics and measurement
- social representations
- developmental psychology
- educational assessment
- other / unclear

Return valid JSON only.
For each author include:
- canonical_author
- lineage
- confidence
- rationale
```

TODO: Replace with exact final prompt if prompt logs are available.

