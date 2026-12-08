# How RAG Works

### **I. Core Definition and Derivation Logic of RAG**

#### **1. Core Definition**
**RAG (Retrieval-Augmented Generation)** is an AI question-answering architecture that combines information retrieval with text generation. Its core mechanism can be summarized as two major stages—retrieval and generation: first retrieve content relevant to the question from an external knowledge base, then use the retrieved content to drive the LLM to generate the final answer.

#### **2. Background and Derivation Logic**
General-purpose large language models (e.g., GPT-4o, DeepSeek) lack enterprise private data or domain-specific proprietary knowledge. If a complete long document is fed into the model together with the question, three core bottlenecks arise:

1. **Context window limit**: The context window is the maximum number of tokens a single input can hold; anything beyond it is truncated outright, and even within the window, information in middle positions may be underutilized ("lost in the middle"), so long-document QA accuracy cannot be guaranteed.
2. **High inference cost**: Model call cost is proportional to the input token count; carrying the full document on every call incurs extremely high compute overhead.
3. **Slow inference**: A large input volume significantly increases the model's burden of digesting and processing, causing severe latency in response generation.

**Core conclusion**: When documents exceed the context window, or when the cost, latency, and accuracy of full input are unacceptable, RAG is typically used: split long documents in advance into fine-grained chunks, select only a small number of chunks highly relevant to the user's question, and feed them to the LLM together with the question, thereby balancing answer accuracy, inference cost, and response speed. (Long-context models can take medium-length documents directly; RAG is a trade-off, not the only solution.)

---

### **II. Foundational Concepts**

#### **1. Vector**
A vector is a mathematical quantity with both magnitude and direction; in computing it is usually represented as a one-dimensional array, and the number of numbers in the array is the **vector dimension**. Low-dimensional vectors can be mapped intuitively in a geometric coordinate system, whereas RAG in practice usually uses high-dimensional vectors of hundreds to thousands of dimensions. **Key conclusion**: Vector dimension is determined by the Embedding model architecture; given sufficient training and a matched task, higher dimensions can usually hold richer semantic features, but higher is not always better (high dimensions also bring distance concentration, storage, and compute overhead). Retrieval reliability should be judged by actual evaluation (e.g., MTEB or in-domain recall@k), not by comparing models solely on dimension.

#### **2. Embedding (Text Vectorization)**
Embedding is the process of converting natural language text into high-dimensional vectors using a dedicated **Embedding model** (not a general-purpose conversational LLM; industry practice commonly refers to the **MTEB leaderboard** for model selection). **Core mechanism**: Texts with similar semantics, after Embedding, have vectors whose distance in vector space is very close; vectors of semantically unrelated texts lie far apart. This property lets computers quantitatively assess semantic relatedness between texts through mathematical computation.

#### **3. Vector Database**
A vector database is a database system optimized for persistent storage and efficient retrieval of high-dimensional vectors, with built-in vector similarity functions. **Storage structure**: It typically needs to store the original text, or a reference plus metadata that can look up the original by ID; the vector serves only as an intermediate retrieval medium for computing semantic similarity—after a hit, the corresponding original text must be fetched and sent to the LLM to complete the final QA generation. Whether the original text is stored in the same table as the vector depends on the architecture (it may also live in an external document store/object storage).

---

### **III. Breaking Down the Full RAG Pipeline**

The full RAG pipeline is divided by "the user asks a question" into the **pre-query data preparation stage** (building the knowledge base offline) and the **post-query answering stage** (online retrieval and generation); the two stages can be broken down into five core steps:

```mermaid
flowchart LR
    subgraph Pre-query Data Preparation
        A[Raw long document] -->|1. Chunking| B[Multiple text chunks]
        B -->|2. Indexing: Embedding conversion| C[(Vector database: text + vectors)]
    end
    subgraph Post-query Answer Generation
        D[User question] -->|Embedding conversion| E[Question vector]
        E -->|3. Retrieval: coarse vector similarity filtering| F[Top-K candidate chunks]
        E -.->|compare against stored vectors| C
        F -->|4. Reranking: Cross-Encoder fine filtering| G[Top-N highly relevant chunks]
        G -->|5. Generation: concatenate question and chunks| H[LLM output answer]
    end
```

#### **1. Chunking — Pre-query**
Split a complete long document into multiple independent text chunks according to configured rules. Common splitting strategies include fixed character count, natural paragraphs, chapter structure, or page numbers.

#### **2. Indexing — Pre-query**
Iterate over all chunks, call the Embedding model on each to convert it into a vector, then write "original chunk text" and "corresponding vector" as pairs into the vector database. Completion of index construction marks the knowledge base as ready.

#### **3. Retrieval — Post-query**
Receive the user question and call the Embedding model to convert it into a question vector, then perform **approximate nearest neighbor (ANN) retrieval** through the vector index: compute the similarity between the question vector and candidate chunks and return the Top-K (e.g., Top 10 \~ 20). Production environments typically use ANN indexes such as HNSW, IVF, and PQ, trading a small amount of recall for latency far below full traversal; Flat/brute-force indexes are used only for small-scale scenarios or when exact results are required. Sorting direction depends on the chosen metric: cosine similarity and dot product rank **from high to low**, Euclidean distance ranks **from small to large**.

The three similarity computation methods commonly used by vector databases are compared below:

| Computation method              | Core mathematical principle                                    | Decision criterion and applicable characteristics         |
| :------------------------------ | :------------------------------------------------------------- | :-------------------------------------------------------- |
| **Cosine Similarity**           | Computes the cosine of the angle between two vectors in space ($\cos\theta$) | The smaller the angle, the closer the cosine is to $1$ and the higher the semantic similarity; only directional consistency is considered |
| **Euclidean Distance**          | Computes the straight-line distance between the endpoints of two vectors in geometric space | The smaller the straight-line distance, the closer the two vectors and the higher the semantic similarity (for semantic retrieval, L2 normalization is usually applied first, otherwise vector magnitude interferes with distance) |
| **Dot Product**                 | Algebraic product of one vector's projected length and the other vector's magnitude | Accounts for both direction and magnitude: same direction and longer means a larger product (higher similarity); opposite direction is negative, perpendicular is $0$ |

#### **4. Reranking — Post-query**
Perform a second, deeper evaluation of the candidate chunks selected in retrieval (e.g., 10), using a high-precision model to recompute the match between each chunk and the user question, ultimately selecting the very few most relevant chunks (e.g., Top 3).

**Derivation logic of the two-stage "retrieval + reranking" architecture**:
Taking only the top 3 chunks at the retrieval stage is feasible, but far less effective than "retrieve first, then rerank," because the underlying similarity computation in the two stages involves a significant efficiency-accuracy trade-off:

| Comparison dimension    | Retrieval stage (coarse filtering)             | Reranking stage (fine filtering)                 |
| :---------------------- | :--------------------------------------------- | :----------------------------------------------- |
| **Core technical approach** | Vector similarity computation (cosine/Euclidean/dot product) | **Cross-Encoder**                    |
| **Compute cost and latency** | Extremely low cost, extremely short latency | Higher cost, longer latency                   |
| **Discriminative accuracy** | Relatively low accuracy                     | Extremely high accuracy                         |
| **Core role**           | Quickly narrow down a small candidate set from tens of thousands of chunks | Perform deep semantic interaction within a small candidate set and select the best results |

#### **5. Generation — Post-query**
Assemble and merge the highly relevant text chunks finally selected in the reranking stage (e.g., Top 3) with the user's original question, feed them together as context to the LLM, and use a prompt to require the model to answer primarily based on the given chunks and cite its sources; also keep a refusal mechanism for cases where "the answer cannot be derived from the chunks." **Note**: RAG can reduce hallucination but cannot eliminate it entirely—the model may still ignore the retrieved context or blend in parametric knowledge, and the retrieval stage may return wrong chunks, so citation verification and evaluation are still required.
