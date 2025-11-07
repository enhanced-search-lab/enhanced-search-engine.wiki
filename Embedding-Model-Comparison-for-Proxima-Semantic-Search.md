#  Embedding Models Comparison 

| Criterion | e5-large-v2 | bge-large-en-v1.5 | alibabanlp-gte-large-en-v1.5 | nomic-embed-text-v1.5 |
|:--|:--|:--|:--|:--|
| **Developer / Source** | Microsoft Research | BAAI (FlagEmbedding) | Alibaba NLP | Nomic AI |
| **Embedding Dimension** | 1024 | 1024 | 1024 | 64 – 768 (variable) |
| **Max Token Length** | 512 | 512 | **8192** | **8192** |
| **Average MTEB Score** | ≈ 62 | ≈ 64.2 | **≈ 65 (best)** | ≈ 62 @ 768D |
| **Language Coverage** | English | Multilingual (EN, ZH, FR, etc.) | English | English (Multilingual?)|
| **Architecture Type** | Sentence-Transformer (E5) | FlagEmbedding Encoder | General Text Embedding | Matryoshka (flexible layers) |
| **Prompt Format Needed** | Requires `query:` / `passage:` | Instruction prompt recommended | Direct input | No instruction needed |
| **Vector Normalization** | L2 recommended | L2 recommended | L2 recommended | L2 recommended |
| **Context Handling** | Medium (512 limit) | Medium (512 limit) | **Excellent – 8192** | **Excellent – 8192** |
| **Chunking Need** | **Yes** | **Yes** | **No** | **No** |
| **Storage Cost (1024D)** | 4 KB/vector | 4 KB/vector | 4 KB/vector | **1–4 KB (64–768D)** |


