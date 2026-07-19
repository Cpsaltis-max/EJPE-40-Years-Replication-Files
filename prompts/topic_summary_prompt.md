# Topic Summary Prompt Template

The local scripts generate topic summaries from BERTopic keywords and representative article abstracts. The prompt structure in `run_ejpe_alex_method_bertopic.py` asks the model to summarise a cluster of EJPE articles and return valid JSON.

Template:

```text
You are an expert in educational psychology and the history of psychology.

Summarise this cluster of European Journal of Psychology of Education articles.
Use the keywords and representative abstracts below.

Topic id: {topic_id}
Top keywords: {keywords}

Representative abstracts:
{examples}

Return JSON with:
- title: concise topic label
- tldr: one-sentence description
- summary: interpretive paragraph
- key_themes: list of main themes
```

TODO: Replace this template with the exact final prompt if a prompt log is available.

