# May 30 Revised Gilly Orientation Coding Prompt

The paper uses the May 30 revised Gilly orientation coding.

Primary script:

`src/ejpe_corpus/may30_gilly_revision/scripts/run_revised_orientation_coding.py`

Primary criteria:

`src/ejpe_corpus/may30_gilly_revision/documentation/revised_orientation_coding_criteria.md`

The revised coding tightened the distinction between:

- `context_sensitive_educational_psychology`: educational context matters, but the context is not itself the source of the theoretical question;
- `fundamental_educational_interaction`: the educational interaction, institution, or situation generates the theoretical problem.

The script uses structured JSON output and defaults to `gpt-5-mini`.

Template summary:

```text
Classify EJPE articles according to the revised May 30 Gilly orientation criteria.

Assign exactly one category.
Use title, abstract, keywords, topic labels, citation context, and available metadata.

Return valid JSON with:
- article identifier
- category
- confidence
- rationale
- evidence
```

TODO: If a full prompt log is available, paste the exact final prompt text here from the May 30 run.

