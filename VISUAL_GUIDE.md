# Visual System Architecture Guide

## 🎯 High-Level System Diagram

```
                          ┌─────────────────────┐
                          │   CUSTOMER QUERY    │
                          │  "Where's my order?"│
                          └──────────┬──────────┘
                                     │
                                     ▼
                          ┌─────────────────────┐
                          │ INTENT CLASSIFIER   │
                          │  (OpenAI GPT-4)     │
                          │ Classifies intent   │
                          └──────┬──────────────┘
                                 │
                    ┌────────────┴───────────┐
                    │                        │
           Intent: order_tracking    Intent: faq
                 Conf: 0.98           Conf: 0.85
                    │                        │
                    ▼                        ▼
         ┌──────────────────┐    ┌──────────────────┐
         │  ORDER TRACKING  │    │  FAQ RESOLUTION  │
         │     AGENT        │    │     AGENT        │
         └────────┬─────────┘    └────────┬─────────┘
                  │                       │
                  │                       ▼
                  │              ┌──────────────────┐
                  │              │ RAG PIPELINE     │
                  │              ├──────────────────┤
                  │              │ 1. Vector Search │
                  │              │    (FAISS)       │
                  │              │                  │
                  │              │ 2. Reranking     │
                  │              │    (Cross-Enc)   │
                  │              │                  │
                  │              │ 3. LLM Answer    │
                  │              └────────┬─────────┘
                  │                       │
                  ▼                       ▼
         ┌──────────────────┐    ┌──────────────────┐
         │ ORDER API CALL   │    │ BEST FAQ MATCH   │
         │ Bearer Token     │    │ + Generated Ans  │
         │ JSON Response    │    └────────┬─────────┘
         └────────┬─────────┘             │
                  │                       │
                  └───────────┬───────────┘
                              │
                              ▼
                   ┌──────────────────────┐
                   │ METRICS COLLECTOR    │
                   │ - Latency            │
                   │ - Success/Failure    │
                   │ - Tools Used         │
                   │ - Confidence         │
                   └─────────┬────────────┘
                             │
                             ▼
                   ┌──────────────────────┐
                   │ RESPONSE TO USER     │
                   │ {                    │
                   │   answer: "...",     │
                   │   agent: "...",      │
                   │   confidence: 0.95,  │
                   │   latency: 1.2s      │
                   │ }                    │
                   └──────────────────────┘
```

---

## 📦 Component Interaction Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     STREAMLIT UI LAYER                          │
│  ┌──────────────┐      ┌────────────┐     ┌──────────────────┐ │
│  │ Query Input  │─────▶│ Orchestr.  │────▶│ Response Display │ │
│  └──────────────┘      └────────────┘     └──────────────────┘ │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Metrics Dashboard (live updates)                         │   │
│  │ - Total queries | Success rate | Avg latency | Errors   │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ▲
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  ORCHESTRATOR (agents/)                         │
│                                                                  │
│  ┌─────────────────────┐         ┌──────────────────────────┐  │
│  │ Intent Classifier   │         │ Agent Selector           │  │
│  │ - Uses OpenAI LLM   │────┬───▶│ - Route to appropriate   │  │
│  │ - Outputs: intent   │    │    │   agent                  │  │
│  │  + confidence       │    │    └──────────────────────────┘  │
│  └─────────────────────┘    │                                   │
│                              │                                   │
│                    ┌─────────┴──────────┐                       │
│                    │                    │                       │
│           ┌────────▼──────┐    ┌────────▼──────┐                │
│           │ Order Agent   │    │ FAQ Agent     │                │
│           └────────┬──────┘    └────────┬──────┘                │
│                    │                    │                        │
└────────────────────┼────────────────────┼────────────────────────┘
                     │                    │
        ┌────────────▼──────────┐    ┌────▼──────────────┐
        │   ORDER API TOOLS     │    │  RAG PIPELINE     │
        │  (tools/)             │    │  (rag/)           │
        │                       │    │                   │
        │ - get_order_status    │    │ - Vector Store    │
        │ - get_order_history   │    │ - Reranker        │
        │ - search_order_by_id  │    │                   │
        │                       │    │                   │
        └───────────┬───────────┘    └────────┬──────────┘
                    │                         │
        ┌───────────▼──────────────┐  ┌──────▼─────────────┐
        │  External Order API      │  │  FAISS Index       │
        │  POST/GET requests       │  │  FAQ Knowledge     │
        │  Bearer token auth       │  │  Base              │
        └───────────┬──────────────┘  └──────┬─────────────┘
                    │                        │
                    └────────────┬───────────┘
                                 │
                    ┌────────────▼──────────┐
                    │ METRICS COLLECTOR     │
                    │ (observability/)      │
                    │                       │
                    │ Record performance    │
                    │ data                  │
                    └───────────────────────┘
```

---

## 🔄 Data Flow Sequence

### Order Tracking Flow

```
1. USER QUERY
   ↓ query = "Where is ORDER-1001?"
   
2. INTENT CLASSIFICATION
   ↓ classify(query)
   → IntentClassification(
       intent="order_tracking",
       confidence=0.98
     )
   
3. AGENT SELECTION
   ↓ if intent == "order_tracking"
   → Call _handle_order_tracking()
   
4. EXTRACT DATA
   ↓ Parse order_id from query
   → order_id = "ORDER-1001"
   
5. CALL ORDER API
   ↓ GET /api/v1/orders/ORDER-1001
   ↓ Headers: Authorization: Bearer {api_key}
   → Response: {
       status: "shipped",
       tracking_number: "TRK123",
       estimated_delivery: "2024-12-22",
       ...
     }
   
6. RECORD METRICS
   ↓ metrics.record_tool_call(
       tool_name="get_order_status",
       latency=0.245,
       success=true
     )
   
7. RETURN RESPONSE
   ↓ return {
       success: true,
       answer: "Your order is shipped...",
       agent: "order_tracking",
       confidence: 0.98,
       latency: 1.245,
       tools_used: ["get_order_status"]
     }
```

### FAQ Resolution Flow

```
1. USER QUERY
   ↓ query = "How do I use a discount code?"
   
2. INTENT CLASSIFICATION
   ↓ classify(query)
   → IntentClassification(
       intent="faq",
       confidence=0.92
     )
   
3. AGENT SELECTION
   ↓ if intent == "faq"
   → Call _handle_faq_resolution()
   
4. VECTOR SEARCH (Bi-Encoder)
   ↓ self.vector_store.retrieve(query, k=10)
   ↓ Convert query to embedding
   ↓ Search FAISS index
   → [doc1, doc2, doc3, ..., doc10]
      (Top 10 FAQ documents)
   
5. RERANKING (Cross-Encoder)
   ↓ self.reranker.rerank(query, docs, k=3)
   ↓ Score each (query, doc) pair
   ↓ Sort by score (descending)
   → [doc1: 0.98, doc2: 0.72, doc3: 0.45]
      (Top 3 best matches)
   
6. FORMAT CONTEXT
   ↓ context = "\n---\n".join([
       f"[Relevance: {score}]\n{content}"
       for each doc
     ])
   
7. LLM GENERATION
   ↓ prompt = FAQ_RESOLUTION_SYSTEM_PROMPT
   ↓ chain = prompt | self.llm
   ↓ response = chain.invoke({
       context: context,
       query: query
     })
   → response.content = "You can apply a code at checkout..."
   
8. RECORD METRICS
   ↓ metrics.record_query(
       agent_type="faq",
       latency=1.240,
       success=true
     )
   ↓ metrics.metrics["retrieval_metrics"]["bi_encoder_queries"] += 1
   ↓ metrics.metrics["retrieval_metrics"]["cross_encoder_reranks"] += 1
   
9. RETURN RESPONSE
   ↓ return {
       success: true,
       answer: "You can apply a code at checkout...",
       agent: "faq",
       confidence: 0.92,
       latency: 1.240,
       tools_used: ["search_faq", "rerank"],
       metadata: {
         reranked_docs_count: 3,
         top_relevance_score: 0.98
       }
     }
```

---

## 📊 Configuration Dependency Graph

```
                        .env FILE
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
    LLM SETTINGS      EMBEDDING SETTINGS   API SETTINGS
    ├─ API Key        ├─ Model              ├─ Order API Base
    ├─ Model          ├─ Device (cuda/cpu)  └─ Order API Key
    ├─ Temp           └─ Cache Dir
    └─ Max Tokens
        │                  │                  │
        │                  │                  │
        ▼                  ▼                  ▼
    ┌──────────┐     ┌──────────┐     ┌──────────────┐
    │ ChatOpenAI
    │    LLM   │     │  Hugging │     │ OrderTools   │
    └──────────┘     │  Face    │     └──────────────┘
                     │Embedding │
                     │   Model  │
                     └──────────┘
                           │
                           ▼
                     ┌──────────────┐
                     │ FAISS Vector │
                     │     Store    │
                     └──────────────┘
```

---

## 🎨 Component Relationships

```
┌──────────────────────────────────────────────────────┐
│                    ORCHESTRATOR                      │
│  (Main coordinator - orchestrates all components)   │
├──────────────────────────────────────────────────────┤
│                                                      │
│  ┌─ INTENT CLASSIFIER ─────────────────────────────┐ │
│  │ Depends on: OpenAI API, settings                 │ │
│  │ Used by: orchestrator                            │ │
│  │ Output: intent + confidence                      │ │
│  └──────────────────────────────────────────────────┘ │
│                                                      │
│  ┌─ ORDER TOOLS ────────────────────────────────────┐ │
│  │ Depends on: Order API, settings, requests lib   │ │
│  │ Used by: Order Tracking Agent                   │ │
│  │ Output: order status, history                    │ │
│  └──────────────────────────────────────────────────┘ │
│                                                      │
│  ┌─ VECTOR STORE ────────────────────────────────────┐ │
│  │ Depends on: FAISS, HuggingFace embeddings       │ │
│  │ Used by: FAQ Resolution Agent                   │ │
│  │ Output: similar documents (k=10)                │ │
│  └──────────────────────────────────────────────────┘ │
│                                                      │
│  ┌─ RERANKER ────────────────────────────────────────┐ │
│  │ Depends on: Sentence Transformers               │ │
│  │ Used by: FAQ Resolution Agent                   │ │
│  │ Output: top-k best documents                    │ │
│  └──────────────────────────────────────────────────┘ │
│                                                      │
│  ┌─ METRICS COLLECTOR ───────────────────────────────┐ │
│  │ Depends on: Python logging, datetime             │ │
│  │ Used by: All agents and tools                    │ │
│  │ Output: performance metrics                      │ │
│  └──────────────────────────────────────────────────┘ │
│                                                      │
└──────────────────────────────────────────────────────┘
         │
         │ Used by
         ▼
┌──────────────────────────────────────────────────────┐
│        STREAMLIT APPLICATION (ui/streamlit_app.py)  │
│                                                      │
│ - Query input → orchestrator.process_query()       │
│ - Metrics display ← metrics_collector.get_summary() │
│ - Conversation history tracking                    │
│ - Debug information display                        │
└──────────────────────────────────────────────────────┘
```

---

## 🌊 Event Flow Timeline

```
TIME    EVENT                          COMPONENT           LATENCY
────────────────────────────────────────────────────────────────
0ms     User submits query             UI                  0ms
│
├─→ 10ms   Intent classification       Intent Classifier   +10ms
│
├─→ 15ms   Classify result ready       Intent Classifier   +5ms
│
├─→ 20ms   Route to FAQ Agent          Orchestrator        +5ms
│
├─→ 30ms   Vector search starts        Vector Store        +10ms
│
├─→ 280ms  Search completes            Vector Store        +250ms
│
├─→ 290ms  Reranking starts            Reranker            +10ms
│
├─→ 450ms  Reranking completes         Reranker            +160ms
│
├─→ 470ms  LLM call starts             OpenAI API          +20ms
│
├─→ 1200ms LLM response received       OpenAI API          +730ms
│
├─→ 1210ms Format response             Orchestrator        +10ms
│
├─→ 1215ms Record metrics              Metrics Collector   +5ms
│
└─→ 1220ms Return to UI                Orchestrator        +5ms
                                       
                    TOTAL LATENCY: ~1220ms (1.22 seconds)
```

---

## 📈 Performance Characteristics

```
Component              Typical Latency    Scalability
─────────────────────────────────────────────────────
Intent Classifier      50-200ms          Linear with query length
Vector Search (FAISS)  100-300ms         Constant (indexed lookup)
Cross-Encoder Rank     50-150ms          Linear with K (top docs)
LLM Generation         500-1500ms        Depends on response length
Order API Call         100-500ms         Depends on API
─────────────────────────────────────────────────────
Total (FAQ)            1000-2500ms       
Total (Order)          200-800ms         

GPU Acceleration: 2-3x faster for embeddings
Batch Processing: 5-10x throughput gain
Caching: 10-50x for repeated queries
```

---

## 🔐 Security Architecture

```
┌─────────────────────────────────────────────┐
│         PUBLIC INTERNET (User)              │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│   STREAMLIT UI (localhost:8501)             │
│   - Query text only sent internally         │
└──────────────────┬──────────────────────────┘
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
┌──────────────────┐  ┌──────────────────┐
│  Configuration   │  │  Orchestrator    │
│   (.env file)    │  │                  │
│ - API Keys       │  │ - Query routing  │
│ - Endpoints      │  │ - Tool calls     │
│ (Encrypted)      │  │ - Metrics        │
└──────────────────┘  └────────┬─────────┘
                                │
                    ┌───────────┴────────────┐
                    ▼                        ▼
            ┌──────────────┐         ┌──────────────┐
            │ OpenAI API   │         │ Order API    │
            │ (HTTPS)      │         │ (HTTPS)      │
            │ Bearer Auth  │         │ Bearer Auth  │
            └──────────────┘         └──────────────┘

Sensitive Data Protection:
✅ API keys in .env (not in code)
✅ HTTPS for all external calls
✅ Bearer token authentication
✅ No logging of sensitive data
✅ Error messages don't expose internals
```

---

**Last Updated**: December 19, 2025  
**Status**: ✅ Production Ready
