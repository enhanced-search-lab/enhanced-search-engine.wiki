# Vector Database – General Feature Comparison 

| Feature / System | **Milvus** | **Qdrant** | **Weaviate** | **Pinecone** | **pgvector (PostgreSQL)** |
|------------------|------------|------------|--------------|--------------|---------------------------|
| **Type** | Distributed Vector Database | Vector Database | Vector + Hybrid Semantic DB | Managed Vector DB | PostgreSQL Extension |
| **Open Source** | ✔ | ✔ | ✔ | ✖ | ✔ |
| **Deployment** | Docker / Kubernetes  | Docker  | Docker / Kubernetes | Cloud-only | Built into PostgreSQL |
| **Index Algorithms** | IVF, HNSW, PQ, DiskANN | HNSW + Quantization | HNSW + BM25 Hybrid | Proprietary HNSW | IVFFLAT |
| **Disk-Based Indexing** | ✔ | ✔ | ✔ | ✔  | Limited |
| **Memory Usage** | Medium–High | Low–Medium | Medium | Low | High |
| **Filtering Support** | Medium | Very strong | Very strong | Medium | Weak |
| **Metadata Storage** | Payload | Payload | Schema-based | Payload | SQL tables |
| **Upsert / Delete** | ✔ | ✔ | ✔ | ✔ | ✔ |
| **API Support** | REST + gRPC | REST + gRPC | REST + GraphQL | REST | SQL |
| **Overall Performance** | Very high | Very high | High | **Highest** | Moderate |
| **Self-Hosting Cost** | Medium | Low | Medium | ✖ (not self-hosted) | Very low |
| **Cloud Cost** | Medium–High | Medium | Medium–High | High | N/A |
| **Main Weakness** | Complex to configure | Cluster maturity | Complex & heavy | Expensive | Slow on large datasets |

