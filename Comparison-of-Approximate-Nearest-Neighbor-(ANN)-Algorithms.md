# 🔍 Comparative Overview of ANN and FAISS Index Types

| Method |Description | Advantages | Disadvantages | Recommended Use Case |
|:--|:--|:--|:--|:--|
| **FAISS – Flat (IP/L2)**  | Exact brute-force search (Inner Product or L2); no training required. | Maximum recall and accuracy. | High RAM usage and slower queries for large datasets. | Best for small to medium datasets where accuracy is critical. |
| **FAISS – IVF-Flat** | Partitions the vector space via *k-means* (nlist) and searches selected lists (nprobe). | High speed for large data; tunable precision-speed trade-off. | Requires training and parameter tuning (`nlist`, `nprobe`). | Ideal for 100k–5M vectors with moderate memory availability. |
| **FAISS – IVF-PQ (+OPQ)** |  Adds *Product Quantization* for compact encoding; OPQ improves precision. | **Excellent memory compression** with high throughput. | Slight recall loss (lossy quantization); requires tuning. |  **Best for million-scale datasets with limited memory.** |
| **HNSW (hnswlib)** | Hierarchical Navigable Small World graph; search controlled by *efSearch*. | Extremely fast with very high recall; supports dynamic insertions. | Large memory footprint (graph stored in RAM). | Great when RAM is abundant and you want fast, high-recall search. |
| **ScaNN** |  Combines tree partitioning, quantization, and re-ranking. | High speed and recall; optimized for Google’s CPU infrastructure. | Complex installation; mostly CPU-based. | CPU-based deployments; Google ecosystem users. |
| **DiskANN** |  SSD-resident graph index for billion-scale data. | Scales to 1B+ vectors; high recall with low RAM usage. | More complex setup; depends on SSD throughput. | Extremely large datasets stored on SSD; high recall needed. |

---



