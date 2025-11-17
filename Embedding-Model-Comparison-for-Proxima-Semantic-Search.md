#  Embedding Models Comparison 

| **Criterion** | **e5-large-v2** | **bge-large-en-v1.5** | **alibabanlp-gte-large-en-v1.5** | **nomic-embed-text-v1.5** | **specter2-base** | **scibert-scivocab-uncased** |
|:--|:--|:--|:--|:--|:--|:--|
| **Developer / Source** | Microsoft Research | BAAI (FlagEmbedding) | Alibaba NLP | Nomic AI | Allen Institute for AI (AI2) | Allen Institute for AI (AI2) |
| **Embedding Dimension** | 1024 | 1024 | 1024 | 64–768 (variable) | 768 | 768 |
| **Max Token Length** | 512 | 512 | **8192** | **8192** | 512 | 512 |
| **Benchmark Basis** | **MTEB (general-purpose)** | **MTEB (general-purpose)** | **MTEB (general-purpose)** | **MTEB (general-purpose)** | **SciRepEval (academic)** | **Scientific NLP tasks** |
| **Average Score (basis)** | ≈ 62 | ≈ 64.2 | **≈ 65 (best in MTEB)** | ≈ 62 @ 768D | **≈ 69 (SciRepEval avg)** | *Varies; not reported as a single embedding score* |
| **Language Coverage** | English | Multilingual (EN, ZH, FR, etc.) | English | English (Multilingual?) | English (scientific papers) | English (scientific papers) |
| **Architecture Type** | Sentence-Transformer (E5) | FlagEmbedding Encoder | General Text Encoder | Matryoshka (flexible layers) | Transformer (BERT fine-tuned on papers) | BERT base (scientific corpus) |
| **Prompt Format Needed** | Requires `query:` / `passage:` | Instruction prompt recommended | Direct input | No instruction needed | Title + Abstract input | Plain text |
| **Vector Normalization** | L2 recommended | L2 recommended | L2 recommended | L2 recommended | L2 recommended | L2 recommended |
| **Context Handling** | Medium (512 limit) | Medium (512 limit) | **Excellent – 8192** | **Excellent – 8192** | Medium (512 limit) | Medium (512 limit) |
| **Chunking Need** | Yes | Yes | **No** | **No** | Yes | Yes |
| **Storage Cost (float32)** | 4 KB/vector | 4 KB/vector | 4 KB/vector | **1–4 KB (64–768D)** | 3 KB/vector | 3 KB/vector |



