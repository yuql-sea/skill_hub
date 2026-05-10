---
name: speech-language-model-reports
description: Analyze speech large model papers, arXiv papers, technical reports, model cards, and project pages, especially for end-to-end spoken dialogue models. Use when Codex needs to research, summarize, compare, or write Notion-ready reading notes focused on pretraining/post-training data, SFT/RL recipes, training issues, architecture innovations, key figures, experiments, and takeaways.
---

# Speech Language Model Reports

## Goal

Use this skill to turn speech large model papers and technical reports into structured technical reading notes, with special attention to data construction, post-training, reinforcement learning, and end-to-end spoken dialogue model architecture.

When writing into Notion, prefer concise but dense sections that can be scanned later. Preserve source links, distinguish reported facts from inference, and cite where each major claim came from.

## Workflow

1. Identify the source material: paper title, DOI/arXiv/OpenReview URL, PDF, project page, model card, code repository, blog post, or technical report.
2. Fetch primary sources first. Prefer the official paper/report PDF, project page, model card, repository, and author/institution pages. Use secondary sources only to fill gaps, and label them as secondary.
3. Extract the bibliographic skeleton: title, authors, organization, release date, venue or report type, links, model family, modalities, languages, and whether the system is cascaded, speech-to-text-to-text-to-speech, speech-to-speech, or fully end-to-end.
4. Read for the speech-LLM checklist in `references/report-template.md`. Prioritize the user's three focus areas over generic paper-summary sections.
5. Capture figures and diagrams when they add real value: architecture, data pipeline, training pipeline, RL loop, latency stack, benchmark table, or ablation chart. Prefer official image URLs or PDF figure references with captions; do not invent diagrams unless the user asks for a synthetic explainer.
6. Write a Notion-ready note with stable headings, clear provenance, and a short data-transparency or open-questions section for missing details.

## Analysis Priorities

Prioritize these questions in every report:

- Data: What are the pretraining, post-training, SFT, RL, alignment, and evaluation data sources? What are their sizes, modality mix, language mix, domain mix, filtering rules, synthetic-data generation methods, and disclosed ratios?
- Training: What exactly was optimized in pretraining, SFT, preference learning, RL, distillation, tool/use-case tuning, safety tuning, and latency/streaming tuning? What losses, objectives, reward models, curriculum, sampling strategy, or staged schedule were used?
- Training risks: Did the authors report instability, reward hacking, hallucination, mode collapse, speech-text mismatch, latency, interruption/barge-in, turn-taking, emotion/prosody degradation, ASR/TTS bottlenecks, data contamination, or safety failures? If not reported, write a concise "Training risks and stability analysis" section and label inferred risks separately.
- Architecture: What is novel about encoder/decoder choice, speech tokenizer, codec, acoustic tokens, text-speech fusion, streaming design, duplex modeling, memory, tool use, alignment module, adapter, MoE, RAG, or multi-agent/cascade composition?
- End-to-end dialogue: Does the model consume and produce speech directly? Can it stream? Can it handle full-duplex or interruption? Does it jointly model semantics, paralinguistics, speaker identity, emotion, timing, and prosody?

## Output Style

Use a concise, scientific research-note voice. Avoid casual question-style headings such as "whether there were problems" or generic praise such as "very interesting". Prefer technical section names such as "Core Findings", "Technical Motivation", "Data Recipe", "Post-Training Method", "Training Risks and Stability Analysis", "Contributions and Applicability Boundaries", and "One-Screen Summary".

Make claims useful for later research review:

- Put the conclusion before the explanation.
- Prefer "the report does not disclose..." over "not mentioned".
- Prefer "optimization tension", "stability risk", "data transparency gap", "latency-aware reasoning", and "applicability boundary" over conversational phrasing.
- Separate `Reported`, `Derived`, `Inferred`, and `Unknown`; never blend speculation into reported facts.

Mark uncertain items explicitly:

- `Reported`: stated directly by the source.
- `Derived`: calculated from reported numbers.
- `Inferred`: likely based on architecture or training description, but not directly disclosed.
- `Unknown`: not found in available sources.

## Notion Layout and Styling

Optimize for readable Notion pages:

- Keep section headings in default black. Do not add color attributes to headings unless the user explicitly asks.
- Use bold for key numbers, model components, training stages, losses, rewards, risks, and takeaways.
- Use italics for technical terms being introduced, inferred failure modes, or caveat notes.
- Use quote blocks sparingly for a one-sentence reading focus or central thesis.
- Use color/background only in body text when it materially improves scanning; avoid decorative color.
- Avoid narrow two-column tables for metadata, system positioning, architecture components, or SFT task lists. Use grouped paragraphs with bold labels instead.
- Use tables only when comparing multiple rows across shared fields, especially training stages, data mixture, RL stages, benchmark results, or model comparisons.
- Keep table columns few and wide. If a row becomes long, move details to bullets below the table.

## Notion Integration

When writing to Notion:

- Fetch the target page or database first to preserve existing content and schema.
- If the page already has useful notes, append or update the relevant sections instead of replacing unrelated content.
- If working from a parent reading-list page, inspect child pages and fill only missing or requested fields.
- Use the template in `references/report-template.md` for new pages or empty child pages.
- Include source links near the top and figure references beside the section they support.

## Figure Handling

Use figures selectively. Good candidates are:

- System architecture for end-to-end speech dialogue.
- Data construction or filtering pipeline.
- Training stage diagram, especially SFT/RL/alignment loops.
- Speech tokenization or codec design.
- Benchmark result table or ablation plot that changes the interpretation.

For each figure, include: source, figure number/name if available, what it shows, and why it matters. If the image cannot be embedded directly, include a link and a concise caption.

## Reference

Read `references/report-template.md` when drafting or updating a speech large model reading note.
