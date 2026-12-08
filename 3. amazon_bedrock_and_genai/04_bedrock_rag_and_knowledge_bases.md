# Bedrock RAG & Knowledge Bases

## What is a Knowledge Base?

A Knowledge Base is an organized collection of information a system can look up — company documents, manuals, FAQs, tickets, papers, wikis, databases. It lives *outside* the model, so it can be updated at any time without retraining anything. In practice it's usually stored in a **vector database**: each document chunk is converted into an embedding (a list of numbers capturing meaning), and since similar meanings produce similar vectors, you can search by meaning instead of by exact keyword match.

Amazon Bedrock Knowledge Bases is AWS's managed implementation of this idea — it handles fetching, parsing, chunking, embedding, storing, searching, and (optionally) generating the final answer **with citations**, so you're not hand-building a RAG pipeline from scratch.

## RAG — Retrieval-Augmented Generation

RAG lets a Foundation Model reference a data source outside its training data. The process runs in three steps:

1. **Retrieve:** convert the user's question into an embedding, and search the knowledge base for the most relevant chunks.
2. **Augment:** insert those chunks into the prompt alongside the original question.
3. **Generate:** the LLM writes an answer grounded in the retrieved material.

```
Query: "Who's the product manager for John?"
  → embed query → search Knowledge Base (Vector DB, fed from a Data Source like S3)
  → retrieve: "Product Manager: Jessie Smith"
  → augmented prompt = query + retrieved text
  → FM generates: "Jessie Smith is the Product Manager for John."
```

RAG matters for a few concrete reasons: it overcomes the model's knowledge cutoff, it works with private or company-specific data the base model never saw, it reduces hallucinations (answers can cite sources), and it's far cheaper and faster than retraining or fine-tuning every time the underlying information changes. A useful analogy: a plain LLM is a closed-book exam; RAG turns it into an open-book exam. As a rule of thumb, reach for RAG when you need the model to know something new, and reach for fine-tuning when you need it to behave differently.

## Types of Bedrock Knowledge Bases

There isn't just one kind of Knowledge Base — which one you pick changes how much infrastructure you manage and what kind of data you're actually querying:

- **Managed Knowledge Base** (the newest option, generally available June 2026) — no vector database, ingestion pipeline, or retrieval infrastructure to stand up or manage yourself. Connects directly to S3, SharePoint, Confluence, Web Crawler, Google Drive, or OneDrive. Parsing is handled by **Smart Parsing**, an automatic strategy picked per data type (tables kept as structured data, OCR run on images containing text, document header/section hierarchy preserved) — it's the *only* parsing option on a Managed KB, with no manual override. The vector store is fully managed and always runs **hybrid search** (keyword + semantic combined) — there's no semantic-only mode. It also supports **agentic retrieval** for complex, multi-hop questions, where the system plans the query, evaluates intermediate results, and reranks before answering. It uses the same APIs as the classic/customizable KB, so migrating is really just creating a new KB ID. Not yet available in every region (Mumbai, for example, wasn't in the initial launch list — check the current region list before assuming availability).
- **Customizable vector store KB (the "classic" option)** — full manual control over the parser, chunking strategy, embedding model, and vector store choice. This is the option the rest of this file goes deep on, since it's where most of the interesting decisions live.
- **Structured data KB** — connects to structured data stores via the Amazon Redshift query engine, translating natural-language questions into SQL. No embeddings involved at all; this is for "how many orders shipped late last quarter," not unstructured document search.
- **Kendra-backed KB** — uses an existing Amazon Kendra index as the hybrid-search backend.
- **GraphRAG, via Amazon Neptune Analytics** — auto-builds a graph linking related content, suited to relationship-heavy questions ("which policies reference this clause," "who approved this and under which prior ruling") that plain vector similarity handles poorly.

## Building a customizable Knowledge Base: the ingestion pipeline

Ingestion runs whenever documents are added or changed, and the pipeline has four real decision points worth understanding in depth, since getting any one of them wrong is a common, very real production RAG-quality problem.

**1. Data sources.** S3, Confluence, Microsoft SharePoint, Salesforce, Web Crawler (your own site or a social feed), plus a **custom** option — pushing documents directly via the `IngestKnowledgeBaseDocuments` API for real-time updates rather than waiting on a scheduled sync. Syncs themselves are incremental — only changed or new documents get reprocessed. One gotcha that catches people in production more than it should: **a Knowledge Base does not auto-update just because a file changed in S3.** Nothing re-embeds until an ingestion job actually runs — either on a schedule you set up yourself, or triggered by an S3 event (e.g. an EventBridge rule on `ObjectCreated`/`ObjectRemoved` invoking a Lambda that calls `StartIngestionJob`). Forgetting this is a common cause of "I updated the policy PDF but the bot is still giving the old answer."

**2. Parsing** — turning a raw file into clean text before it gets chunked:
- **Default parser** — plain text extraction. Fast and free, but tables and images are simply lost. This is what you get if you don't configure anything.
- **Bedrock Data Automation (BDA)** — multimodal parsing; audio and video get converted into transcripts and scene summaries before chunking.
- **Foundation model as parser** — an LLM reads each page (including tables and charts) and converts it to clean text, with a customizable parsing prompt. Most accurate option for messy real-world documents, at the cost of consuming tokens for every page parsed.
- Both BDA and FM-based parsing require an S3 location to stage the extracted multimodal data.
- A concrete example of why this matters: an insurance company's premium tables came out garbled and unusable through the default parser — switching to FM-based parsing fixed it, because the parser could actually "read" the table structure instead of flattening it into disconnected text.

**3. Chunking** — splitting a parsed document into pieces before embedding, and the single highest-leverage setting for RAG quality. It's a direct trade-off: smaller chunks give more precise retrieval but lose surrounding context; larger chunks preserve context but dilute the embedding, hurting retrieval precision.
- **Default** — roughly 300 tokens per chunk, splitting on sentence boundaries where possible.
- **Fixed-size** — you set max tokens and an overlap percentage (e.g. 300 tokens, 20% overlap), so consecutive chunks share some text and a fact split across a chunk boundary still has a chance of surfacing.
- **Hierarchical** — parent and child chunk sizes; search happens on the smaller child chunk (for precision) but the larger parent chunk gets returned (for full context). Not recommended when the vector store is S3 Vectors.
- **Semantic** — splits wherever the meaning actually shifts, rather than at a fixed token count; costs extra, since it requires its own embedding pass just to detect those shifts.
- **No chunking** — the whole file becomes a single chunk. Right for short, self-contained content like FAQs or product cards, where splitting would just break something that's already a complete unit.
- **Custom Lambda** — write your own chunking and enrichment logic when none of the built-in strategies fit.
- One subtlety: text chunking settings only apply to text. Multimodal chunking (for images/audio/video that went through BDA) happens at the embedding-model level instead.
- Picking a strategy in practice: FAQs/product cards → no chunking. Long structured manuals → hierarchical. Papers or articles that shift topic internally → semantic. Everyday mixed documents → default or fixed-size with overlap.

**4. Embedding model** — Titan Text Embeddings V2 (the default for Bedrock Knowledge Bases), Cohere Embed, or Nova Multimodal Embeddings. The model and its output dimensions also constrain which vector stores are even compatible. Changing the embedding model later means a full re-ingest — there's no partial migration.

**5. Vector store choice.** OpenSearch Serverless and OpenSearch managed clusters, Amazon Aurora (PostgreSQL + pgvector), Amazon Neptune Analytics, Amazon S3 Vectors, plus third-party options Pinecone, MongoDB Atlas, and Redis Enterprise Cloud. Some of these have a "quick-create" path in the console that provisions the store for you.

| Vector store | When it fits |
|---|---|
| OpenSearch Serverless | The common default — real hybrid search, scalable k-NN, millions of embeddings. Has an idle baseline cost even with zero traffic, so delete test/throwaway collections rather than leaving them running |
| OpenSearch Managed Cluster | Added alongside Serverless in March 2025 as a second OpenSearch option |
| Amazon S3 Vectors | Reached general availability in December 2025. Very low cost, sub-second query performance — good for large or less latency-sensitive workloads, and for learning/prototyping |
| Amazon Aurora (pgvector) | Makes sense if you're already running Postgres and don't want to introduce a new storage system |
| Amazon Neptune Analytics | Graph database — the backend for GraphRAG, when relationships between content matter more than pure similarity |
| Pinecone / MongoDB Atlas / Redis Enterprise Cloud | Third-party managed options, if you're already standardized on one of them elsewhere |

Only the two OpenSearch options currently support storing **binary vectors**, which matters once you care about index size and cost at large scale — every other option here is float-only. Vector-store support is one of the fastest-moving parts of Bedrock right now (OpenSearch Serverless even picked up a "NextGen collections" variant that isn't yet compatible with the Knowledge Bases Retrieve API) — worth re-checking the official "Supported vector stores" page before a production decision.

**6. Metadata.** A sidecar file lets you attach structured fields (region, department, document date, customer ID) to every chunk that comes from a given source file, so they can be filtered on at query time — covered in depth in the next section, since this is one of the most practically important levers in a real deployment, not just a minor ingestion setting.

## Querying a Knowledge Base

Two distinct retrieval APIs, with very different division of responsibility:

- **`Retrieve`** — returns chunks only: text, source, relevance score, metadata. You build the final prompt yourself and call whichever model you want.
- **`RetrieveAndGenerate`** — does the full RAG round-trip in one call, including **citations** back to the source chunks, with multi-turn support via a session ID.

Both expose tunable settings worth knowing: **number of results** (default 5), **search type** (semantic-only vs. **hybrid**, which helps noticeably with exact codes, IDs, or part numbers that pure semantic search tends to miss), **metadata filters**, **reranking** (retrieve a wider set — say, 20 — then use a dedicated reranker model, Amazon Rerank or Cohere Rerank, to keep only the best ~5), **query decomposition** (splitting a complex multi-part question into sub-questions before retrieving), a custom **prompt template**, attaching **guardrails**, and standard **inference parameters** (a low temperature is the sensible default here, since you want faithful answers, not creative ones).

Example flow end to end: *"How many casual leaves do I get?"* → embed the question → apply a metadata filter for `region: India` → run hybrid search, retrieving 20 candidate chunks → rerank down to the best 5 → the model answers, citing page 4 of the leave policy PDF.

In code, two different `boto3` clients are involved: **`bedrock-agent`** is for *building and managing* Knowledge Bases (creating the KB, registering a data source, triggering a sync), while **`bedrock-agent-runtime`** is for *querying* one (`retrieve`, `retrieve_and_generate`). Mixing these up is an easy first-time mistake.

## Metadata filtering in production: explicit vs. implicit

Semantic search finds *what's similar in meaning* — it cannot reliably enforce *exact* matches or numeric comparisons. "Pipes for outdoor use" and "outdoor-rated piping" land close together in vector space, but "find products where `total_sales > 60000`" is not a meaning-similarity question at all, and embeddings handle it badly. This is exactly the gap metadata filters close, and it's worth understanding properly because it's one of the levers that actually matters once a Knowledge Base goes into real use, not just a minor config checkbox.

**How the metadata sidecar file actually works.** For a source file `product_P001.csv` in a data source, the companion metadata file must be named exactly `product_P001.csv.metadata.json` and live in the *same* S3 location — get the name slightly wrong and Bedrock silently ignores it (no error, the file just never gets tagged, which is a genuinely easy mistake to lose an afternoon to). The source file is the content — chunked, embedded, searched. The metadata file is a parallel set of key-value labels attached to every chunk that comes from it, stored as structured fields alongside the vectors rather than inside them:

```json
{
  "metadataAttributes": {
    "product_type": { "value": { "type": "STRING", "stringValue": "Pipe" }, "includeForEmbedding": false },
    "total_sales":   { "value": { "type": "NUMBER", "numberValue": 72500 }, "includeForEmbedding": false }
  }
}
```

Typed fields matter: a `NUMBER` field supports `>`/`<` comparisons that plain text inside a CSV can't give you. For a multi-row CSV, the metadata file can also declare which columns are content versus metadata so each row becomes its own retrievable record, rather than the whole file collapsing into one undifferentiated blob.

**`includeForEmbedding` — what it actually changes, precisely.** This is easy to get slightly wrong, so it's worth being exact: **metadata is never part of the chunk text you get back in results, regardless of this setting** — results always contain only the raw source content. The flag only controls what goes into the *vector* used for semantic ranking:
- **`false`** — only the chunk's own text is embedded. The metadata is still stored and fully usable for filtering, it just has zero influence on semantic similarity scoring.
- **`true`** — the key-value pair gets concatenated onto the chunk text (roughly `product_type: Pipe\n\n<chunk text>`) *before* embedding, so a query that happens to mention that value gets a small similarity boost. The metadata still never appears in the returned chunk text — only the vector used to find it changes.

Either setting leaves a field fully filterable; the only question `includeForEmbedding` answers is whether that field also nudges semantic ranking. In practice: leave it **`false`** for fields that are only useful for filtering and would otherwise just add noise to semantic search — `customer_id`, `year`, internal IDs, exact SKUs. Set it **`true`** for descriptive fields that match how a user would actually phrase a question — `product_type`, `department`, `category` — where the extra semantic signal genuinely helps retrieval. There's also a quieter gotcha worth flagging: AWS's docs only state the default behavior for the *simplified* metadata format (a bare `{"product_type": "Pipe"}`, where it's documented as behaving like `false`) — for the full typed format shown above, the default if you omit the field isn't documented, so don't rely on one. Always set `includeForEmbedding` explicitly in the full format.

**Metadata isn't just a CSV thing — it's how real production Knowledge Bases enforce correctness and security on PDFs and text too.** A few patterns worth internalizing because they come up constantly outside the exam:

- **Multi-region/multi-country policy docs:** tag each PDF with `country: India` or `country: US` so an Indian employee's HR chatbot never retrieves the US leave policy just because it's semantically similar — "similar wording" is not "the right document."
- **Time-sensitive compliance content:** tag with `effective_year: 2026` so a query doesn't get answered from a superseded version of a regulation.
- **Multi-tenant SaaS — the big one:** tag every document with `customer_id` and *always* pass that filter from application code, never let the model or an implicit filter decide it. This is metadata used for access control, not relevance — getting it wrong means customer A's RAG bot can retrieve customer B's documents, which is a real data-leak class of bug, not a theoretical one.

Rule of thumb: reach for a metadata filter the moment "similar meaning" isn't precise enough and you actually need "exactly this subset."

**Filtering and semantic search aren't an either/or — the filter narrows the pool first, then semantic search ranks inside it.** For "which pipe is best for outdoor use?" with a `product_type = Pipe` filter, a T-Connector is removed from consideration entirely before similarity ranking ever runs on the remaining candidates.

**Two ways a filter actually gets applied, and the production answer is almost always the first one:**

**a) Explicit filter from application code (the right default for anything production-grade, especially anything security-related).** The app already knows the context — logged-in user, their country, their tenant ID, a dropdown they picked — so it passes the filter directly:

```python
response = bedrock_agent_runtime.retrieve(
    knowledgeBaseId="KB123",
    retrievalQuery={"text": "Which pipe is best for outdoor use?"},
    retrievalConfiguration={
        "vectorSearchConfiguration": {
            "numberOfResults": 5,
            "filter": {
                "andAll": [
                    {"equals": {"key": "product_type", "value": "Pipe"}},
                    {"greaterThan": {"key": "total_sales", "value": 60000}}
                ]
            }
        }
    }
)
```

No filter passed at all just means plain, unrestricted semantic search over everything the caller's credentials can see.

**b) Implicit filtering — letting a model generate the filter from the question.** Set up once: describe each metadata field (name, type, a plain-English description, ideally with example values) and point Bedrock at a model to do the translation — usually small and fast, since this is a cheap, narrow task. At query time: the field descriptions plus the user's question get sent to that model, it outputs a filter as JSON (this is ordinary text generation — translating English into filter syntax, the same pattern as an LLM writing SQL from a natural-language question; LangChain calls the equivalent pattern a "self-query retriever," and implicit filtering is really the managed Bedrock version of it), Bedrock applies that filter in the vector store, runs semantic search inside the filtered pool, and the retrieved chunks go to the (possibly different, bigger) generation model for the final answer.

Three things worth remembering before reaching for implicit filtering in anything real: the filter-generating model **never sees your actual data** — only the field schema and the question, so it can't leak content through this step, only get the filter wrong; **good field descriptions are the whole game** — a vague description like "fittings" might not map to a value like "T-Connector" in your data, and the model will simply fail to generate a filter and fall back to plain semantic search with no warning; and because it's a model guessing, **it can guess wrong** — which is exactly why anything access-control-related (the multi-tenant `customer_id` case above) should be an explicit filter from code, never something inferred from the user's phrasing.

## When vector search can't answer the question: aggregation needs SQL, not retrieval

Vector search retrieves the top few chunks — it cannot aggregate across an entire dataset. It has no way to compute "total sales of all pipes," "which product had the highest Q3 sales," or "average order value by region" from embeddings, because those answers require scanning and computing over *every* row, not finding the handful of chunks closest in meaning to the question. With a 10,000-row product catalog, asking a vector-backed Knowledge Base an aggregation question doesn't fail loudly — it retrieves 5 chunks and the model confidently computes an answer from that tiny, arbitrary slice, which is wrong and gives no indication that it's wrong. This is a genuinely dangerous failure mode in production because it looks exactly like a correct answer.

| Question shape | Right approach |
|---|---|
| "Tell me about the 1-inch PVC pipe" | Semantic search |
| "Describe pipes with sales above 60k" | Semantic search + metadata filter |
| "Total / average / top-N by sales" | SQL, via a **structured data KB** (Amazon Redshift) — see the Types of Bedrock Knowledge Bases section above |

The fix isn't a RAG tuning knob at all — it's routing the question to the right tool. Bedrock's structured data Knowledge Base exists for exactly this: it converts the natural-language question into SQL, runs it against Redshift, and answers from the actual query result, not from a handful of retrieved chunks. In a real system handling both document questions and analytics questions, expect to route at the application layer (or via an Agent, see `05_bedrock_guardrails_agents_and_monitoring.md`) based on the question's shape, rather than hoping one Knowledge Base type handles both well.

## Top-k results and score thresholds — the gotcha that produces confidently wrong answers

`numberOfResults = 10` means "give me the 10 closest chunks," **not** "give me chunks above some quality bar." Even when every candidate is a genuinely poor match, the API still returns the 10 least-bad ones — there's no built-in minimum-similarity setting on the Retrieve API. Ask a product-catalog Knowledge Base an off-topic question like "what's the weather today?" and it will still hand back product chunks, just with low scores (0.21, 0.19, 0.17 — nowhere near a real match). If the application doesn't account for this, the generation model receives irrelevant context and often fabricates a plausible-sounding answer from it anyway, which is worse than returning nothing. (You do get *fewer* than k results when fewer chunks exist in the base to begin with, or when a metadata filter shrinks the pool below k — but a bad score on its own never reduces the count.)

Production systems handle this with some combination of all three of these, not just one:

1. **A score threshold in application code**, filtering out low-confidence results before they ever reach the prompt:
   ```python
   good = [r for r in response["retrievalResults"] if r["score"] >= 0.5]
   if not good:
       answer = "Sorry, I couldn't find anything about that in our data."
   ```
   There's no universal "good" threshold — tune it by testing real questions against your actual embedding model and data, since different embedding models produce different score distributions.
2. **Reranking** — retrieve a wider candidate set (10–20), let a dedicated reranker model reorder by true relevance, and keep only the top few. This tends to be a bigger accuracy win than tuning the threshold alone.
3. **A strict system prompt** — "Answer only from the provided context. If the context doesn't contain the answer, say you don't know." — as a last line of defense even after filtering and reranking, since no retrieval-side fix is ever perfectly reliable on its own.

## Tuning a Knowledge Base — the real workflow

RAG quality problems show up in exactly two places, and it matters which one you're actually looking at: **retrieval** (the wrong chunks came back) or **generation** (the right chunks came back, but the model wrote a bad answer from them). The practical loop:

1. Build 100–200 real questions with known-good expected answers.
2. Run a **RAG evaluation** (see `06_bedrock_model_evaluation.md`) in both modes — retrieve-only and retrieve-and-generate — to see which stage is actually failing.
3. Diagnose from the result: low **coverage** → try hierarchical or semantic chunking, or return more results. Low **relevance** → add metadata filters, switch to hybrid search, or add reranking. Wrong numbers pulled from a table → switch to FM-based or BDA parsing. Good retrieved context but low **faithfulness** in the generated answer → tighten the prompt template, lower the temperature, or try a different generation model.
4. Change exactly one thing, re-sync, re-evaluate, and compare against the previous run before changing anything else.

A real example of this loop catching the *actual* problem: an HR Knowledge Base built from 400 PDFs showed low context coverage on a retrieve-only evaluation — tables were being split mid-row during parsing. Switching the chunking/parsing strategy fixed both coverage and downstream answer correctness, without ever needing to touch the generation model. Without the retrieve-only evaluation step, the natural (and wrong) instinct would have been to blame the LLM.

## Real-world RAG use cases

- **Customer service chatbot** — Knowledge Base: products, features, specs, troubleshooting guides, FAQs. The RAG app answers customer queries directly from that material.
- **Legal research and analysis** — Knowledge Base: laws, regulations, case precedents, legal opinions, expert analysis. The RAG app surfaces relevant information for specific legal queries.
- **Healthcare question-answering** — Knowledge Base: diseases, treatments, clinical guidelines, research papers, patient data. The RAG app answers complex medical queries grounded in that material.

## Embedding models in practice

An embedding model converts content — a sentence, a paragraph, an image — into a fixed-length vector capturing its meaning. `"How do I reset my password?"` and `"I forgot my login credentials"` end up with very similar vectors despite sharing almost no words, while `"Best biryani in Hyderabad"` lands somewhere entirely different. Similarity between two vectors is measured with cosine similarity:

```
cos(A, B) = (A · B) / (‖A‖ × ‖B‖)     range: −1 (opposite) to 1 (identical meaning)
```

It's worth being precise about the distinction from generative LLMs: an LLM outputs text, while a dedicated embedding model outputs *only* a vector. Generative LLMs do build internal embeddings too, but dedicated embedding models are specifically trained so their output vectors compare well for similarity search, which is what makes them useful for RAG and Knowledge Bases (chunks embedded and stored, the query embedded the same way, closest chunks retrieved for the LLM), semantic search (search by meaning rather than exact keywords), recommendations ("similar products," "similar articles"), and clustering or classification (grouping support tickets, detecting duplicates).

On Bedrock, the available embedding models include **Titan Text Embeddings V2** — the default embedding model for Bedrock Knowledge Bases — **Nova Multimodal Embeddings** (and **Nova 2 Multimodal Embeddings**), and **Cohere Embed** (English and Multilingual variants); you choose one at the point you create a Knowledge Base.

There's one rule here that's easy to violate by accident and silently gets everything wrong: **use the same embedding model for indexing your documents and for embedding incoming queries.** Two different embedding models produce vectors that live in different, incompatible spaces — comparing them gives meaningless similarity scores without raising any error. It's also worth knowing that embedding models can't be brought in via Custom Model Import — that's a separate category restricted to generative models.

## Costs to keep in mind

- **Ingestion:** embedding tokens, plus parsing-model tokens if you used FM-based parsing, plus extra embedding passes if you used semantic chunking.
- **Storage:** the vector store's own cost — S3 Vectors is cheap; OpenSearch Serverless carries an idle baseline charge even with no traffic.
- **Query:** the question's embedding, plus reranker cost (if enabled), plus generation tokens on `RetrieveAndGenerate`.
- Managed Knowledge Base has its own pricing shape worth sanity-checking on the live pricing page before quoting it: reported at roughly $4.00 per 1,000 agentic retrieval calls and $1.00 per 1,000 plain retrieval calls, with Smart Parsing, managed embeddings, and reranking reported as free when using AWS-managed models.

## Decision table

| Need | Choice |
|---|---|
| Fast start, enterprise connectors, no infra to manage | Managed Knowledge Base |
| Full control over parsing/chunking/embeddings/store | Customizable vector store KB |
| Querying database tables, not documents | Structured data KB (Redshift) |
| Relationship-heavy questions | GraphRAG (Neptune Analytics) |
| Already have a Kendra index | Kendra-backed KB |
| Short, self-contained documents (FAQs, cards) | No chunking |
| Long, structured manuals | Hierarchical chunking |
| Documents with tables, charts, or scans | FM-based parsing or BDA |
| Need exact codes/IDs to be findable | Hybrid search |
| Retrieved chunks are often irrelevant | Add reranking and/or metadata filters |
| Access control between users/tenants | Explicit metadata filter from application code — never an implicit/model-generated one |
| "Total / average / top-N" style questions | Structured data KB (SQL via Redshift), not vector retrieval |
| Off-topic questions returning confident garbage | Score threshold + reranking + a strict "answer only from context" prompt |

Also worth noting that Bedrock Knowledge Bases aren't only queried directly — they're a core building block for **Bedrock Agents** (covered in `05_bedrock_guardrails_agents_and_monitoring.md`) and for **AgentCore Gateway**, and a Managed Knowledge Base connects to AgentCore Gateway natively.
