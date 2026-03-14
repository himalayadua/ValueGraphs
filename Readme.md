# ValueGraphs

**Rigorous experiments at the intersection of LLMs, Knowledge Graphs, and Context Graphs — toward a new layer: Value Graphs.**

---

## Vision

Today’s research splits into two directions:

- **LLMs → Graphs:** Using language models to build, complete, and maintain knowledge graphs and context graphs (extraction, schema, alignment, evolution).
- **Graphs → LLMs:** Using graphs to improve language models (GraphRAG, hallucination reduction, reasoning, agent memory, context optimization).

A third direction is **synergized**: systems where better graphs improve LLMs and better LLMs improve graphs in a loop.

We are running a large, systematic experiment plan (~2,000 configurations) to understand **when and why** graphs actually help or hurt — across models, tasks, domains, and evaluation methods. That empirical base is the foundation for what comes next.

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


We vary models, prompting strategies, domains, benchmarks, and evaluation methods across these axes to understand when and why graphs help or hurt — and to build the foundation for Value Graphs.