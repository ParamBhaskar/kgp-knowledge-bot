# IIT KGP Senior Chatbot: Domain-Specific AI with Novel Dataset Curation

🚀 **Research-driven chatbot demonstrating how targeted datasets empower smaller models to excel in specialized domains**

## Key Innovations:
- **Novel Multi-source Dataset**: 13,640 documents (official IIT KGP + Metakgp wiki + Reddit discussions)
- **Advanced DPO-RAG Pipeline**: Alignment amplification + retrieval-augmented generation
- **Proven Effectiveness**: 1.5B model outperforms general-purpose assistants on IIT KGP-specific queries

## Features:
- 📚 126,713 knowledge chunks with efficient FAISS retrieval
- 🎯 Direct Preference Optimization for response quality
- 🔄 Continuous knowledge updates via embeddings (no retraining needed)
- ⚡ GPU-accelerated inference with Qwen2.5-1.5B

## Contribution:
Demonstrates that carefully curated domain-specific datasets combined with DPO alignment can make smaller models (1.5B parameters) outperform larger general-purpose models in specialized tasks.

## Tech Stack:
- **LLM**: Qwen2.5-1.5B-Instruct
- **Vector DB**: FAISS
- **Embeddings**: SentenceTransformers
- **Framework**: Flask + Transformers
- **Alignment**: Direct Preference Optimization

*Proof that in AI, quality of data and targeted alignment can beat brute-force scaling.*
