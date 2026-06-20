Multi-Modal Pipeline Orchestration: Engineered a decoupled, end-to-end data pipeline integrating a Vision Transformer (Salesforce BLIP) for semantic feature extraction and an LLM (Llama-3 8B via Ollama) for contextual text expansion.

High-Dimensional Vector Space Database: Implemented advanced semantic search capabilities using ChromaDB and sentence-transformers, enabling abstract conceptual querying via Cosine Similarity calculations instead of traditional literal keyword constraints.

Microservice Containerization: Architected and deployed the entire ecosystem into production-grade microservices using Docker and Docker Compose, isolating the frontend execution space from the heavy local generative inference daemon node.

Hardware Acceleration & Efficiency: Configured localized model runtime executions optimized for Apple Silicon hardware, leveraging MPS (Metal Performance Shaders) backends to offload tensor operations directly to the M2 GPU cores for low-latency computation without cloud dependencies.

Persistency Layout & State Management: Designed a relational transaction ledger using SQLite with strict foreign key constraints to link binary asset uploads, dynamically rendering the interface based on application session state flags.

Enterprise Version Control Practices: Established production-ready deployment patterns, utilizing strategic .gitignore architecture to block heavy localized cache files (__pycache__, vector blocks, and local DB instances) from contaminating the remote repository origin.
