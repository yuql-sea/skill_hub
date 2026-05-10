# Speech Large Model Technical Report Template

Use this template for Notion pages, Markdown notes, or structured summaries. Omit sections that are irrelevant, but keep the three focus areas: data, SFT/RL training, and architecture.

## Metadata

- Title:
- Authors / Organization:
- Date:
- Source links:
- Code / model / demo links:
- Model type:
- Modalities:
- Languages:
- Deployment mode:
- Evidence markers: Reported / Derived / Inferred / Unknown

Use grouped bullets instead of a two-column table for metadata in Notion unless the target database requires properties.

## Core Findings

Start with 4-6 bullets. Bold key model components, scale numbers, data recipes, and training methods.

Include a quote block only when a one-sentence reading focus helps:

> **Reading focus**: [central thesis of the report]

## Technical Motivation

Capture:

- Target use case: speech assistant, real-time dialogue, speech translation, voice agent, meeting agent, multimodal assistant, etc.
- Why prior systems are insufficient.
- Whether the report focuses on capability, latency, naturalness, robustness, safety, cost, or controllability.

## System Positioning

Prefer grouped text over a narrow two-column table:

**End-to-end path**

- Pipeline type:
- Intermediate representation:

**Input and output**

- Input:
- Output:

**Realtime interaction and tools**

- Streaming:
- Turn-taking:
- Tool/RAG:
- Voice control:

## Data Recipe

Prioritize concrete numbers and construction methods.

Use tables when comparing stages:

| Stage | Scale | Composition | Training objective |
|---|---|---|---|
| Pretraining |  |  |  |
| Continued pretraining |  |  |  |
| Cooldown |  |  |  |

Use bullets for construction mechanisms:

**Real/public speech data**

- ASR:
- Audio understanding:
- Speech translation:

**Synthetic/internal data**

- TTS:
- Speech conversation synthesis:
- Tool calling:
- Reasoning-centric data:

Look for:

- Public vs proprietary data.
- Human conversation data, synthetic dialogue, ASR transcripts, TTS-generated speech, podcast/audiobook/video data, phone calls, meetings, instruction-following data, safety red-team data.
- Multilingual and code-switching coverage.
- Speech-text pairing method: human labels, ASR pseudo-labels, forced alignment, caption mining, synthetic TTS, self-training, teacher model generation.
- Speech token data: codec tokens, semantic tokens, acoustic tokens, units, mel features, raw waveform.
- Data balancing: domain, language, speaker, accent, emotion, noise, duration, sample rate, turn length, dialogue structure.
- Deduplication, PII removal, toxicity filtering, music/noise filtering, speech quality filtering, copyright or license notes.

Use `Unknown` rather than guessing when ratios or sources are not disclosed. Put missing details under "Data Transparency Gaps".

## Post-Training Method

### Supervised Fine-Tuning

Use bullets when the table would only have two columns:

- **Task name**: optimized behavior.
- **Task name**: optimized behavior.

### Reinforcement Learning

Use a compact table for multi-stage RL:

| Stage | Method | Reward / objective | Training details |
|---|---|---|---|
|  |  |  |  |

Extract:

- SFT task format: speech instruction to text, speech instruction to speech, multi-turn dialogue, tool-use dialogue, role-play, scenario simulation, safety refusal, emotional response.
- Losses/objectives: next-token prediction, CTC, contrastive, codec-token prediction, speech reconstruction, instruction loss, preference loss, PPO/GRPO/DPO/KTO/ORPO, reward-weighted regression, distillation loss.
- RL setup: reward model, human preference data, automatic rewards, latency reward, naturalness reward, task-success reward, safety reward, ASR/TTS judge, LLM-as-judge, online vs offline RL.
- Training schedule: staged training, frozen modules, adapters, curriculum, sampling mix, warmup, supervised-to-RL transition.
- Reported failure modes: instability, reward hacking, degraded prosody, repeated responses, over-refusal, factual hallucination, speech-text mismatch, language mixing, unsafe audio, latency regressions.

## Training Risks and Stability Analysis

If the paper does not discuss failure cases, write:

**Reported**: The report does not systematically disclose training failures or negative results.

**Inferred**: The training design implies the following optimization tensions:

- **Risk / tension**: concise explanation.

## Architecture and Model Design

Use grouped blocks rather than a narrow component table:

**Speech encoder**

- **Design**:
- **Technical significance**:

**Fusion / adapter**

- **Design**:
- **Technical significance**:

**LLM decoder and text-audio interleaving**

- **Design**:
- **Technical significance**:

**Audio tokenizer / detokenizer**

- **Design**:
- **Technical significance**:

**Tool / RAG / deployment**

- **Design**:
- **Technical significance**:

Pay special attention to:

- Direct audio-in/audio-out vs audio-in/text-out vs text-in/audio-out.
- Whether text is an intermediate bottleneck.
- Semantic/acoustic token separation.
- Joint modeling of content, voice, prosody, timing, and emotion.
- Low-latency streaming architecture.
- Full-duplex dialogue, interruption, backchanneling, endpointing, and barge-in.
- How the model preserves speaker identity or controls voice style.
- Any use of MoE, adapters, cross-attention bridges, audio-text unified vocabulary, multimodal token interleaving, or codec language modeling.

## Key Figures

Use this format for each figure:

### Figure: [name or number]

- Source:
- Embed/link:
- What it shows:
- Why it matters:
- Related section:

Prefer official figures. If drawing an explanatory diagram, label it as "Derived schematic" and base it only on reported details.

## Evaluation Summary

Summarize:

- Benchmarks: ASR, speech understanding, spoken QA, speech translation, speech-to-speech dialogue, naturalness, latency, safety, robustness, emotion/prosody, speaker similarity.
- Metrics: WER, BLEU/COMET, MOS, CMOS, speaker similarity, latency, turn-taking accuracy, win rate, human preference, task success, safety violation rate.
- Baselines: cascaded systems, previous speech LLMs, text LLM plus ASR/TTS, proprietary systems.
- Ablations that reveal architecture, data, or training importance.

Use a table when comparing multiple models:

| Benchmark | Metric | Model result | Baseline | Interpretation |
|---|---|---|---|---|

## Contributions and Applicability Boundaries

### Main Contributions

- **Data**:
- **Architecture**:
- **Training**:
- **System**:

### Public-Material Limitations

- 

### Risks To Validate

- Data transparency:
- RL reproducibility:
- Latency and streaming:
- Robustness:
- Safety:
- Evaluation coverage:

## Implications for Our Speech LLM Work

Write practical implications:

- Data recipe ideas worth borrowing.
- SFT/RL formats worth testing.
- Architecture modules worth implementing or benchmarking.
- Evaluation gaps to cover in our own experiments.
- Risks to avoid.

## One-Screen Summary

End with a short block that can be pasted into a database property or rollup:

- Core idea:
- Data recipe:
- Training recipe:
- Architecture novelty:
- Best evidence:
- Main uncertainty:
- Relevance:

## Styling Rules

- Keep all headings default black; do not add heading color attributes.
- Bold important numbers, modules, training stages, objectives, benchmark scores, and actionable takeaways.
- Italicize caveats, introduced terminology, and inferred failure modes when useful.
- Use quote blocks for a single central thesis, not for long paragraphs.
- Avoid decorative color. If using colored text/background in Notion, reserve it for body-level status labels or risk markers, not headings.
- Avoid narrow two-column tables. Prefer grouped bullets for metadata, architecture, SFT tasks, and system positioning.
