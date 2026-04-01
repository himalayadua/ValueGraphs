# ValueGraphs

**Rigorous experiments at the intersection of LLMs, Knowledge Graphs, and Context Graphs — toward a new layer: Value Graphs.**

---

## Vision

Today’s research splits into two directions:

- **LLMs → Graphs:** Using language models to build, complete, and maintain knowledge graphs and context graphs (extraction, schema, alignment, evolution).
- **Graphs → LLMs:** Using graphs to improve language models (GraphRAG, hallucination reduction, reasoning, agent memory, context optimization).

A third direction is **synergized**: systems where better graphs improve LLMs and better LLMs improve graphs in a loop.

We are running a large, systematic experiment plan (**~2,195** configurations across **23** categories; optional cross-category interaction runs bring a realistic total to **~2,250**) to understand **when and why** graphs actually help or hurt — across models, tasks, domains, and evaluation methods. That empirical base is the foundation for what comes next.

---

## Where We’re Going: Value Graphs

**Knowledge Graphs** answer *“What is true?”* — entities, facts, long-term memory (the map).  
**Context Graphs** answer *“Why was this decided?”* — actions, situation, working memory (the GPS).

**Value Graphs (VG)** are the proposed layer **above** both. They consume KG and context graph to answer:

- **“What matters?”**
- **“What should we do?”**

VG is not yet a standard object of study. We treat it as the **goal**: the system of *value* — priorities, trade-offs, and decisions that turn truth and context into **actionable outcomes**.

```mermaid
flowchart TB
  subgraph foundation["Foundation"]
    KG["Knowledge Graph<br/>What is true?<br/>The Map · Long-term memory"]
    CG["Context Graph<br/>Why was this decided?<br/>The GPS · Working memory"]
  end
  VG["Value Graph<br/>What matters? What should we do?<br/>The Compass · System of Value"]
  OUT["Priorities · Trade-offs · Decisions"]
  KG --> VG
  CG --> VG
  VG --> OUT
```

---

## What We’re Doing


| Direction         | Focus                                                                                                                                                                                                                                                                                               |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **LLMs → Graphs** | Entity & relation extraction, schema-based vs schema-free construction, entity alignment & fusion, KG completion & link prediction, temporal KG construction and evolution                                                                                                                          |
| **Graphs → LLMs** | When GraphRAG beats vanilla RAG; graph quality → downstream impact; KG-based hallucination detection; KG-guided chain-of-thought and reasoning; knowledge injection (prompting vs embedding vs fine-tuning); graphs as agent memory; context graph optimization for LLM consumption; KG-enhanced QA |
| **Synergized**    | Self-improving KG↔LLM feedback loops, temporal co-evolution of KGs and LLM knowledge, GNN + LLM hybrid architectures                                                                                                                                                                                |
| **Cross-cutting** | Model-size scaling effects, graph serialization for LLMs, evaluation methodology, cost-efficiency and deployment trade-offs                                                                                                                                                                         |
| **KG-backed claim verification** | End-to-end pipeline beyond document-side KG construction: **claim extraction** from LLM-generated answers (not source documents), **entity linking** from natural-language claims to KG nodes for verification (distinct from aligning two KGs), **answer repair** after Supported/Contradicted/Unknown labels|


We vary models, prompting strategies, domains, benchmarks, and evaluation methods across these axes to understand when and why graphs help or hurt — and to build the foundation for Value Graphs.

---

## Experiment Design

### Structure

The full experiment plan spans approximately **2,195** configurations organized across **23 categories** in **five** parts. Each category is grounded in a specific claim or open challenge from published 2025–2026 literature. **Part E** closes gaps in the KG-backed claim-verification pipeline (steps that are separate from document-to-KG extraction and from KG–KG alignment).

| Part | Focus | Categories | Est. Experiments |
|------|-------|------------|-----------------|
| **A — LLMs → Graphs** | Building and enhancing knowledge graphs using language models | 1–5 | ~460 |
| **B — Graphs → LLMs** | Using graph structures to improve language model performance | 6–13 | ~1,080 |
| **C — Synergized** | Bidirectional feedback systems and hybrid architectures | 14–16 | ~200 |
| **D — Cross-Cutting** | Scaling effects, serialization, evaluation, and deployment | 17–20 | ~290 |
| **E — KG-Backed Claim Verification** | Claim extraction from LLM outputs, NL→KG linking for verification, answer repair | 21–23 | ~165 |
| **Total** | | **23** | **~2,195** |


**Category summary:**

| # | Category | Part | Est. Experiments |
|---|----------|------|-----------------|
| 1 | LLM-Based Entity & Triple Extraction | A | ~150 |
| 2 | Schema-Based vs. Schema-Free KG Construction | A | ~80 |
| 3 | Entity Alignment and Fusion | A | ~60 |
| 4 | KG Completion via LLMs | A | ~120 |
| 5 | Temporal KG Construction and Evolution | A | ~50 |
| 6 | GraphRAG vs. Vanilla RAG | B | ~250 |
| 7 | Graph Construction Quality → Downstream Impact | B | ~100 |
| 8 | KG-Based Hallucination Detection and Mitigation (expanded axes) | B | ~160 |
| 9 | KG-Enhanced Chain-of-Thought and Reasoning | B | ~150 |
| 10 | Knowledge Injection: Prompting vs. Embedding vs. Fine-Tuning | B | ~120 |
| 11 | Graphs as Persistent Agent Memory | B | ~100 |
| 12 | Context Graph Optimization for LLM Consumption | B | ~80 |
| 13 | KG-Enhanced Question Answering | B | ~120 |
| 14 | Self-Improving KG↔LLM Feedback Loops | C | ~60 |
| 15 | Temporal Co-Evolution of KGs and LLM Knowledge | C | ~60 |
| 16 | GNN + LLM Hybrid Architectures | C | ~80 |
| 17 | Model Size Scaling Effects on KG Tasks (expanded axes) | D | ~100 |
| 18 | Graph Serialization and Representation | D | ~60 |
| 19 | Evaluation Methodology | D | ~50 |
| 20 | Cost-Efficiency and Deployment Trade-offs | D | ~80 |
| 21 | Claim Extraction from LLM Outputs | E | ~60 |
| 22 | Entity Linking for Claim Verification (NL claim → KG) | E | ~55 |
| 23 | Answer Repair Strategies After Claim Verification | E | ~50 |

---

## Category 1: LLM-Based Entity & Triple Extraction — Results

**Core question:** How do extraction architecture, prompting strategy, and model scale interact to determine knowledge triple quality, and do findings generalize across domains?

**Benchmarks:** DocRED (dev split, 100 documents; 96 Wikidata relation types), SciERC (test split, 100 documents; 7 scientific relation types).

**Models evaluated:** Mistral-7B-Instruct-v0.3, Qwen3-8B, Qwen3-30B-A3B, Llama-3.3-70B-Instruct-FP8, GPT-OSS-20B, GPT-OSS-120B.

**Metrics:** Entity F1, Relation F1, Triple F1 (precision × recall harmonic mean against gold-standard annotations). Additional per-experiment metrics noted where applicable.

Experiments are organized into ten groups. Results reported below cover **Groups 1 and 2**, which are complete.

---

### Group 1 — Pipeline Architecture

**Research question:** Does decomposing extraction into sequential steps improve quality over single-pass, and does iterative refinement add further value?

#### 1a. DocRED Results

| Experiment | Description | Avg Entity F1 | Avg Triple F1 | Best Model (Entity F1) |
|------------|-------------|:-------------:|:-------------:|------------------------|
| **EXP 1.1** Single-Pass | Zero-shot, single prompt | 0.497 | 0.017 | Llama-3.3-70B (0.658) |
| **EXP 1.4** Two-Stage | Entities extracted first; relations extracted conditioned on entity set | 0.597 | 0.019 | GPT-OSS-120B (0.702) |
| **EXP 1.7** Multi-Turn | Three-turn dialogue: entity elicitation → relation elicitation → refinement | 0.590 | 0.019 | Llama-3.3-70B (0.699) |
| **EXP 1.9** DySECT | Three-round iterative: standard extraction → missed-item prompt → final sweep | 0.566 | 0.017 | Llama-3.3-70B (0.630) |

**Per-model detail — DocRED Entity F1:**

| Model | EXP 1.1 | EXP 1.4 | EXP 1.7 | EXP 1.9 | Best |
|-------|:-------:|:-------:|:-------:|:-------:|------|
| GPT-OSS-120B | 0.569 | **0.702** | 0.600 | 0.578 | Two-Stage |
| GPT-OSS-20B | 0.419 | **0.678** | 0.509 | 0.548 | Two-Stage |
| Llama-3.3-70B | 0.658 | **0.700** | 0.699 | 0.630 | Two-Stage |
| Mistral-7B | 0.515 | **0.579** | 0.556 | 0.546 | Two-Stage |
| Qwen3-30B | 0.406 | 0.453 | 0.599 | **0.595** | DySECT |
| Qwen3-8B | 0.411 | 0.466 | 0.578 | **0.497** | Multi-Turn |

**Analysis — Group 1, DocRED:**
Two-stage decomposition (EXP 1.4) improves entity F1 for every model without exception, confirming the KGGen hypothesis that separating entity and relation extraction reduces cognitive load. Gains range from +6.5% (Llama-3.3-70B) to +61.7% (GPT-OSS-20B). Multi-turn dialogue (EXP 1.7) and iterative DySECT extraction (EXP 1.9) produce a consistent **model-size interaction effect**: both approaches outperform two-stage for smaller models (Qwen3-30B and Qwen3-8B) while underperforming it for models ≥20B. This suggests that iterative scaffolding compensates for limited single-pass capacity in smaller models, but introduces noise for larger models that already capture most extractable information in the first pass. DySECT entity recall gains are substantial for smaller models (Qwen3-30B: +34% additional entities found across rounds 2–3) but marginal for larger models (+5–12%), corroborating this interpretation. Relation F1 remains uniformly low (0.013–0.022) across all pipeline variants, indicating that architectural decomposition alone does not resolve cross-sentence relation extraction in long documents.

---

#### 1b. SciERC Results (Cross-Domain Validation)

| Experiment | Description | Avg Entity F1 | Avg Triple F1 | Best Model (Entity F1) |
|------------|-------------|:-------------:|:-------------:|------------------------|
| **EXP 1.11** Single-Pass | Zero-shot, single prompt | 0.158 | 0.048 | Llama-3.3-70B (0.227) |
| **EXP 1.12** Two-Stage | Entities first, then relations | 0.175 | 0.053 | GPT-OSS-120B (0.220) |
| **EXP 1.13** Multi-Turn | Three-turn dialogue | 0.189 | 0.013 | Llama-3.3-70B (0.208) |
| **EXP 1.14** DySECT | Three-round iterative | 0.197 | 0.032 | Mistral-7B (0.227) |

**Per-model detail — SciERC Entity F1:**

| Model | EXP 1.11 | EXP 1.12 | EXP 1.13 | EXP 1.14 | Best |
|-------|:--------:|:--------:|:--------:|:--------:|------|
| GPT-OSS-120B | 0.206 | **0.220** | 0.188 | 0.178 | Two-Stage |
| GPT-OSS-20B | 0.177 | **0.198** | 0.178 | 0.181 | Two-Stage |
| Llama-3.3-70B | **0.227** | 0.215 | 0.208 | 0.212 | Single-Pass |
| Mistral-7B | 0.167 | **0.219** | 0.218 | **0.227** | DySECT |
| Qwen3-30B | 0.069 | 0.108 | **0.184** | 0.176 | Multi-Turn |
| Qwen3-8B | 0.102 | 0.105 | **0.163** | 0.206 | DySECT |

**Analysis — Group 1, SciERC:**
The DocRED finding that two-stage decomposition is universally beneficial does not fully replicate on scientific text. Llama-3.3-70B performs best on single-pass SciERC — task decomposition modestly degrades performance — suggesting that scientific entity extraction benefits from holistic document comprehension rather than sequential isolation. The model-size interaction effect is more pronounced on SciERC than on DocRED: for smaller models, multi-turn dialogue produces the largest gains (+60–165% over single-pass for Qwen models), while DySECT produces negative relation recall gains for three of six models — iterative re-prompting on scientific text displaces previously identified relations rather than recovering missed ones. Absolute entity F1 scores are substantially lower on SciERC (0.07–0.23) than DocRED (0.41–0.70), attributable to the domain-specialized nature of scientific entity spans (Tasks, Methods, Materials) compared to Wikipedia-style proper nouns. Conversely, relation F1 is higher on SciERC due to the smaller relation vocabulary (7 types vs. 96 Wikidata PIDs), which reduces the label-matching penalty.

---

### Group 2 — Prompting Strategies

**Research question:** What prompting strategy maximizes extraction quality, and do schema-level constraints reduce hallucination and improve relation extraction?

#### 2a. DocRED Results

| Experiment | Description | Avg Entity F1 | Avg Relation F1 | Best Model (Relation F1) |
|------------|-------------|:-------------:|:---------------:|--------------------------|
| **EXP 2.4** 1-Shot | Single in-context example (random) | 0.425 | 0.017 | Llama-3.3-70B (0.038) |
| **EXP 2.6** 3-Shot | Three in-context examples (random) | 0.474 | 0.045 | Llama-3.3-70B (0.096) |
| **EXP 2.8** 5-Shot | Five in-context examples | 0.462 | 0.045 | Llama-3.3-70B (0.100) |
| **EXP 2.9** Chain-of-Thought | Explicit step-by-step reasoning prompt | 0.482 | 0.010 | Llama-3.3-70B (0.012) |
| **EXP 2.11** Taxonomy-Constrained | Valid entity types enumerated in prompt | 0.506 | 0.001 | Llama-3.3-70B (0.003) |
| **EXP 2.12** Schema-Constrained | Full relation vocabulary provided in prompt | 0.413 | **0.058** | GPT-OSS-120B (0.115) |

**Per-model detail — DocRED Relation F1 across prompting strategies:**

| Model | 2.4 1-Shot | 2.6 3-Shot | 2.8 5-Shot | 2.9 CoT | 2.11 Taxonomy | 2.12 Schema |
|-------|:----------:|:----------:|:----------:|:-------:|:-------------:|:-----------:|
| GPT-OSS-120B | 0.025 | 0.077 | 0.074 | 0.025 | 0.001 | **0.115** |
| GPT-OSS-20B | 0.023 | 0.034 | 0.057 | 0.012 | — | 0.061 |
| Llama-3.3-70B | 0.038 | 0.096 | **0.100** | 0.012 | 0.003 | 0.105 |
| Mistral-7B | 0.009 | 0.047 | 0.047 | 0.008 | — | 0.010 |
| Qwen3-30B | 0.013 | 0.031 | 0.023 | 0.009 | 0.004 | 0.034 |
| Qwen3-8B | 0.004 | 0.027 | 0.018 | 0.011 | 0.002 | 0.015 |

**Per-model detail — DocRED Entity F1, taxonomy and schema constraints vs. baseline:**

| Model | EXP 1.1 Baseline | EXP 2.11 Taxonomy | Δ Entity | EXP 2.12 Schema | Δ Entity |
|-------|:----------------:|:-----------------:|:--------:|:---------------:|:--------:|
| GPT-OSS-120B | 0.569 | 0.739 | **+30%** | 0.649 | +14% |
| GPT-OSS-20B | 0.419 | 0.397 | −5% | 0.307 | −27% |
| Llama-3.3-70B | 0.658 | **0.784** | **+19%** | 0.669 | +2% |
| Mistral-7B | 0.515 | 0.567 | +10% | 0.569 | +10% |
| Qwen3-30B | 0.406 | 0.172 | **−58%** | 0.193 | **−52%** |
| Qwen3-8B | 0.411 | 0.162 | **−61%** | 0.091 | **−78%** |

**Analysis — Group 2, DocRED:**
Among few-shot strategies, the empirical optimum is **three in-context examples**: the 3-shot configuration (EXP 2.6) produces the largest relation F1 gains for large models (+206–444% over zero-shot), and the 5-shot configuration shows diminishing returns or regression for all models except Llama-3.3-70B. One-shot prompting produces strong gains for large models but severe degradation for smaller models (Qwen3-8B: −64% entity F1 vs. baseline), indicating a context-processing capacity threshold below which exemplar prompts are counterproductive.

Chain-of-thought prompting (EXP 2.9) achieves the highest entity F1 in the entire study for Llama-3.3-70B (0.726), but collapses relation F1 for all models, as step-by-step reasoning overweights entity identification at the expense of relation extraction. CoT is counterproductive for reasoning-class models (GPT-OSS-120B, GPT-OSS-20B) that already perform internal chain-of-thought.

Schema-constrained prompting (EXP 2.12) produces the highest relation F1 observed across all experiments for large models — GPT-OSS-120B achieves 0.115, a **+445% improvement** over the single-pass baseline. However, this improvement is contingent on model capacity: the 96-relation DocRED schema exceeds the processing capacity of 7B-class models (Mistral-7B schema compliance: 23%), and providing the full relation list collapses entity F1 for smaller models by 52–78% due to context saturation.

Taxonomy constraints (EXP 2.11) achieve the highest entity F1 recorded in this study — Llama-3.3-70B: **0.784** — for large models, but catastrophically regress smaller models (−58–61%), confirming that type constraints are only beneficial when the model has sufficient capacity to use them as a guide rather than treating them as an additional cognitive burden.

---

#### 2b. SciERC Results — Taxonomy and Schema Constraints

| Experiment | Description | Avg Entity F1 | Avg Relation F1 | Schema Compliance (avg) |
|------------|-------------|:-------------:|:---------------:|:-----------------------:|
| **EXP 1.11** Baseline | Single-pass, unconstrained | 0.158 | 0.039 | — |
| **EXP 2.11** Taxonomy-Constrained | Six SciERC entity types in prompt | 0.169 | 0.034 | 0.996 |
| **EXP 2.12** Schema-Constrained | Seven SciERC relation types in prompt | 0.156 | **0.073** | 0.990 |

**Per-model detail — SciERC Entity F1 and Relation F1:**

| Model | 1.11 Baseline EF1 | 2.11 Taxonomy EF1 | Δ | 1.11 Baseline RF1 | 2.12 Schema RF1 | Δ |
|-------|:-----------------:|:-----------------:|:-:|:-----------------:|:---------------:|:-:|
| GPT-OSS-120B | 0.206 | 0.219 | +6% | 0.004 | 0.057 | **+1,325%** |
| GPT-OSS-20B | 0.177 | 0.176 | 0% | 0.022 | 0.088 | **+300%** |
| Llama-3.3-70B | 0.227 | 0.227 | 0% | 0.003 | 0.025 | **+733%** |
| Mistral-7B | 0.167 | **0.237** | **+42%** | 0.040 | 0.010 | −75% |
| Qwen3-30B | 0.069 | 0.070 | +1% | 0.096 | 0.096 | 0% |
| Qwen3-8B | 0.102 | 0.120 | +18% | 0.070 | **0.120** | +71% |

**Analysis — Group 2, SciERC:**
On SciERC, the effect of taxonomy constraints is markedly different from DocRED. All models maintain or improve entity F1 under the taxonomy constraint (vs. catastrophic regression for small models on DocRED), attributable to the semantic specificity of SciERC's entity types (Task, Method, Material, Metric, OtherScientificTerm, Generic) compared to DocRED's generic demographic categories. Mistral-7B exhibits the largest gain (+42%), suggesting that explicit scientific type guidance provides meaningful extraction direction that the model cannot infer from unconstrained prompting.

Schema-constrained extraction on SciERC yields the same directional finding as DocRED — large models benefit dramatically from relation type grounding — but with reduced entity F1 cost. The seven-type SciERC schema is well within the processing capacity of all models (schema compliance: 0.97–1.00), contrasting with the 96-type DocRED schema that exceeds smaller model capacity. Mistral-7B is the sole exception, again exhibiting lower schema adherence relative to its peers.

The cross-domain comparison reveals that the effectiveness of schema constraints scales with **relation vocabulary size**: smaller, domain-specific relation sets produce near-universal compliance and benefit; large, general-domain relation sets produce high compliance only above a model-capacity threshold, and context saturation below that threshold.

---

### Summary of Completed Experiments

| Group | Experiment | Dataset | Status | Key Finding |
|-------|------------|---------|--------|-------------|
| 1 | EXP 1.1 Single-Pass | DocRED | ✅ 6 models | Baseline; entity extraction workable, relation F1 universally low |
| 1 | EXP 1.4 Two-Stage | DocRED | ✅ 6 models | +20% avg entity F1; only architecture improving every model |
| 1 | EXP 1.7 Multi-Turn | DocRED | ✅ 6 models | Best for models <30B; large models prefer two-stage |
| 1 | EXP 1.9 DySECT | DocRED | ✅ 6 models | Recall gains real but smaller models gain more; relation recall unaffected |
| 1 | EXP 1.11 Single-Pass | SciERC | ✅ 6 models | Cross-domain baseline; entity F1 lower, relation F1 higher vs. DocRED |
| 1 | EXP 1.12 Two-Stage | SciERC | ✅ 6 models | Two-stage advantage narrows; Llama performs best on single-pass |
| 1 | EXP 1.13 Multi-Turn | SciERC | ✅ 6 models | Small-model advantage amplified vs. DocRED (+60–165%) |
| 1 | EXP 1.14 DySECT | SciERC | ✅ 6 models | Negative relation recall gain for 3/6 models; does not transfer cleanly |
| 2 | EXP 2.4 1-Shot | DocRED | ✅ 6 models | Helps large models marginally; degrades small models severely |
| 2 | EXP 2.6 3-Shot | DocRED | ✅ 6 models | Optimal few-shot count; large relation F1 gains for capable models |
| 2 | EXP 2.8 5-Shot | DocRED | ✅ 6 models | Diminishing returns confirmed; plateau reached at 3 examples |
| 2 | EXP 2.9 CoT | DocRED | ✅ 6 models | Best entity F1 for instruction-tuned models; collapses relation F1 |
| 2 | EXP 2.11 Taxonomy | DocRED + SciERC | ✅ 6 models each | Highest entity F1 for large models; catastrophic for small on DocRED; broadly positive on SciERC |
| 2 | EXP 2.12 Schema | DocRED + SciERC | ✅ 6 models each | Highest relation F1 in study; bounded by relation vocabulary size and model capacity |