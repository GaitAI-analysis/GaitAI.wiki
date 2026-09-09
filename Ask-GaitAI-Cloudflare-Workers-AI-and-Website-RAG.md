# Ask GaitAI — Cloudflare Workers AI + Website RAG Integration

> **Status:** Cloudflare Workers AI inference has been verified end-to-end.  
> **Current proven model:** `@cf/meta/llama-3.2-3b-instruct`  
> **Goal:** Make Ask GaitAI answer from the public GaitAI website automatically using retrieval-augmented generation (RAG), without fine-tuning the LLM.

---

## System Architecture

One view of the complete production flow (solid lines) plus the build-time knowledge pipeline and the optional future provider branch (dashed lines).

```mermaid
flowchart TB

    subgraph BUILD["BUILD-TIME KNOWLEDGE PIPELINE"]
        SRC["GaitAI public source content<br/>Products · Research · Insights · Publications · Labs · Policies"]
        BUILD1["scripts/build-knowledge.mjs"]
        PUBLIC["public/ask/knowledge.json<br/>canonical generated knowledge<br/>(browser retrieval corpus)"]
        BUILD2["worker/scripts/build-corpus.mjs"]
        WORKERCORPUS["worker/src/generated/knowledge.json<br/>canonical Worker corpus"]

        SRC --> BUILD1
        BUILD1 --> PUBLIC
        PUBLIC -->|"same canonical source"| BUILD2
        BUILD2 --> WORKERCORPUS
    end

    subgraph CLIENT["CLIENT / GAITAI.IN"]
        USER["Visitor asks<br/>Who is Anubha?"]
        UI["Ask GaitAI UI"]

        subgraph RETRIEVAL["RETRIEVAL (browser-side, deterministic)"]
            RETRIEVE["Deterministic retrieval<br/>src/lib/ask/retrieval.ts"]
            SELECT["Top relevant records<br/>selectedRecordIds only - no record text"]
        end

        USER --> UI
        UI --> RETRIEVE
        RETRIEVE --> SELECT
    end

    PUBLIC -->|"loaded by the browser"| RETRIEVE

    subgraph EDGE["CLOUDFLARE WORKER / TRUST BOUNDARY"]
        API["/api/ask"]
        VALIDATE["Request validation"]
        LIMIT["Rate limiting / budget controls"]
        GROUND["Canonical grounding<br/>resolveRecords()<br/>unknown IDs discarded"]
        PROMPT["buildMessages()<br/>question + trusted GaitAI evidence"]
        ROUTER["Provider Router"]

        API --> VALIDATE
        VALIDATE --> LIMIT
        LIMIT --> GROUND
        GROUND --> PROMPT
        PROMPT --> ROUTER
    end

    SELECT -->|"question + selectedRecordIds<br/>(IDs only, untrusted)"| API
    WORKERCORPUS -->|"resolve IDs against canonical records"| GROUND

    subgraph PROVIDERS["LLM PROVIDER"]
        WORKERS["Cloudflare Workers AI<br/>CURRENT VERIFIED PROVIDER"]
        LLAMA["@cf/meta/llama-3.2-3b-instruct"]
        OLLAMA["Oracle Ollama<br/>future primary - not deployed"]
        FUTURE["Future fallback providers"]

        WORKERS --> LLAMA
    end

    ROUTER --> WORKERS
    ROUTER -. future .-> OLLAMA
    ROUTER -. future .-> FUTURE

    LLAMA --> ANSWER["Grounded generated answer"]
    ANSWER --> SOURCES["Canonical source titles + URLs<br/>from corpus metadata, never from the LLM"]
    SOURCES --> UI
```

How to read the diagram:

- **Solid lines** are the current implemented production flow. **Dashed lines** are future/optional providers; Oracle Ollama is not deployed today.
- **Trust boundary:** the browser sends **record IDs**, never trusted record text. The Worker resolves those IDs against its own canonical `worker/src/generated/knowledge.json` and discards unknown IDs, so client-side text can never become GaitAI evidence.
- **One canonical knowledge source:** `scripts/build-knowledge.mjs` generates `public/ask/knowledge.json`; the browser retrieval corpus loads it directly and `worker/scripts/build-corpus.mjs` derives the Worker corpus from the same file.
- **Sources** returned to the UI come from canonical corpus metadata, not from the model.

---

## 1. Why this work was needed

Ask GaitAI needs to answer both general questions and GaitAI-specific questions.

Examples of general questions:

- What is gait analysis?
- What is pose estimation?
- What is movement intelligence?

Examples of GaitAI-specific questions:

- Who is Anubha Parashar?
- Who is Apoorva Parashar?
- What is MobilityCare?
- What is SecureVision?
- What does GaitAI research?
- What publications are on the site?
- What happens in the Biometrics Lab?

A general LLM can answer many general questions from pretrained knowledge, but it cannot be expected to know current, niche, or newly published GaitAI website content.

The correct architecture is therefore **RAG**, not model retraining.

```text
User question
    ↓
Search GaitAI knowledge corpus
    ↓
Retrieve the most relevant GaitAI records
    ↓
Resolve/validate those records server-side
    ↓
Build a grounded prompt
    ↓
Cloudflare Workers AI
    ↓
LLM-generated answer
    ↓
Return answer + canonical GaitAI sources
```

---

## 2. Local repository and Worker paths

Repository:

```text
C:\Users\Anubha\Documents\website\GaitAI-main\GaitAI
```

Worker:

```text
C:\Users\Anubha\Documents\website\GaitAI-main\GaitAI\worker
```

Testing was done from PowerShell terminals in VS Code.

---

## 3. Runtime issue discovered: Node.js

A fresh terminal was using:

```text
Node v20.20.0
```

The Wrangler version used for testing was:

```text
wrangler 4.119.0
```

This Wrangler release required Node.js 22 or later.

A temporary Node 22 installation was already present under the Windows temporary directory, so the session was switched to it.

### Temporary Node 22 activation

```powershell
$nodeExe = Get-ChildItem $env:TEMP -Recurse -File -Filter "node.exe" -ErrorAction SilentlyContinue |
    Where-Object { $_.FullName -match "node-v22" } |
    Select-Object -First 1 -ExpandProperty FullName

$node22 = Split-Path $nodeExe
$env:Path = "$node22;$env:Path"

node -v
```

Expected:

```text
v22.23.2
```

This is session-only. A new terminal can fall back to Node 20 unless Node 22 is activated again or installed/configured permanently.

---

## 4. Starting the Workers AI benchmark Worker

From the Worker directory:

```powershell
npx wrangler@4.119.0 dev -c wrangler.bench.jsonc --port 8788
```

The important startup output was:

```text
env.AI
Resource: AI
Mode: remote
```

and:

```text
Ready on http://127.0.0.1:8788
```

This confirms that the local Worker is using a **remote Cloudflare Workers AI binding**.

Keep this terminal running while tests are made from a second PowerShell terminal.

---

## 5. Benchmark endpoint behavior

The benchmark Worker exposes:

```text
POST /generate
```

It is a local/provider test endpoint, not the production Ask GaitAI endpoint.

The request requires at least:

- `model`
- `messages`

Optional fields include:

- `maxOutputTokens`
- `timeoutMs`
- `reasoningEffort`

The benchmark Worker then calls the existing Workers AI generation layer.

---

## 6. First invalid request

An early request sent only prompt-style content and returned:

```json
{
  "error": "invalid_request"
}
```

This was not a Workers AI outage. The benchmark endpoint specifically requires:

```json
{
  "model": "...",
  "messages": [...]
}
```

Once the request schema was corrected, inference succeeded.

---

## 7. First successful Workers AI inference

```powershell
$body = @{
    model = "@cf/meta/llama-3.2-3b-instruct"
    messages = @(
        @{
            role = "user"
            content = "Explain gait analysis in one sentence."
        }
    )
    maxOutputTokens = 120
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
    -Uri "http://127.0.0.1:8788/generate" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

Wrangler showed:

```text
POST /generate 200 OK
```

A real model-generated response was returned.

This proved:

```text
PowerShell
    ↓
Local Wrangler Worker
    ↓
env.AI remote binding
    ↓
Cloudflare Workers AI
    ↓
Llama 3.2 3B Instruct
    ↓
Generated response
```

---

## 8. Second independent verification

```powershell
$body = @{
    model = "@cf/meta/llama-3.2-3b-instruct"
    messages = @(
        @{
            role = "user"
            content = "What is human gait? Answer in one short sentence."
        }
    )
    maxOutputTokens = 100
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
    -Uri "http://127.0.0.1:8788/generate" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

Returned:

```text
Human gait refers to the pattern of movement and coordination of the legs, hips, and torso as a person walks.
```

The response also contained usage/diagnostic information.

| Component | Status |
|---|---|
| Cloudflare Workers AI | ✅ Working |
| `env.AI` binding | ✅ Working |
| Remote inference | ✅ Working |
| Llama 3.2 3B Instruct | ✅ Working |
| `POST /generate` | ✅ Working |
| Model-generated response | ✅ Working |

---

## 9. Wrangler `internal error; reference=...` messages

During local development, Wrangler occasionally emitted messages similar to:

```text
[ERROR] Error: internal error; reference = ...
```

However, successful inference requests still returned:

```text
POST /generate 200 OK
```

and valid model output.

Therefore those messages were not treated as proof that Workers AI was unavailable. The decisive signal is the status of the actual inference request and whether a valid generated response is returned.

---

## 10. Why “Who is Apoorva?” or “Who is Anubha?” initially failed

After confirming general inference, the raw model was asked site-specific questions such as:

```text
Who is Apoorva Parashar?
```

and:

```text
Who is Anubha Parashar?
```

The model did not provide the desired GaitAI-specific answer.

That was expected because the benchmark flow was only:

```text
Question
    ↓
Llama 3.2 3B
    ↓
Pretrained model knowledge
```

No GaitAI website context had been supplied.

Workers AI does not automatically crawl or learn the current contents of `gaitai.in`.

---

## 11. LLM vs GaitAI knowledge

Workers AI **is using an LLM**.

The tested model is:

```text
@cf/meta/llama-3.2-3b-instruct
```

The LLM understands prompts and generates answers.

But:

```text
LLM ≠ GaitAI knowledge base
```

The GaitAI knowledge needs to be supplied at inference time.

```text
RAG/search
    = finds the right GaitAI information

LLM
    = reads that information and writes the answer
```

---

## 12. Why the earlier browser-based LLM could answer site-specific questions

The earlier browser-based Ask GaitAI implementation already had a retrieval/knowledge mechanism.

Conceptually:

```text
Question
    ↓
Browser-side retrieval
    ↓
Relevant GaitAI records
    ↓
LLM prompt with context
    ↓
Answer
```

The raw Workers AI benchmark initially lacked the retrieval/context stage.

The solution is to connect Workers AI to the existing GaitAI knowledge pipeline.

---

## 13. Manual proof that Workers AI can use GaitAI context

Before automating RAG, a small GaitAI context block was supplied manually.

Context:

```text
Anubha Parashar is associated with GaitAI's research work.
GaitAI focuses on human movement intelligence, gait analysis,
mobility, safety and responsible AI.
```

Initial system prompt:

```text
You are Ask GaitAI.

Answer questions using the supplied GaitAI context.
Do not invent information that is not in the context.

GAITAI CONTEXT:

Anubha Parashar is associated with GaitAI's research work.
GaitAI focuses on human movement intelligence, gait analysis,
mobility, safety and responsible AI.

When answering, stay grounded in this context.
```

The model responded cautiously, beginning with wording similar to:

```text
I don't have information on Anubha Parashar's personal details.
However, I can tell you that Anubha Parashar is associated with...
```

This proved that the model was reading the supplied context, but the prompt encouraged an unnecessary disclaimer.

---

## 14. Prompt refinement

The prompt was improved to tell the model to answer directly when relevant evidence exists.

```powershell
$body = @{
    model = "@cf/meta/llama-3.2-3b-instruct"

    messages = @(
        @{
            role = "system"
            content = @"
You are Ask GaitAI.

Answer using ONLY the supplied GaitAI context.

Important rules:
- If the context contains information relevant to the question, answer directly.
- Do NOT start with phrases such as "I don't have information" when relevant context exists.
- Do not invent facts.
- Do not discuss missing personal details unless the user asks for them.
- Give a concise, confident answer based only on the provided evidence.

GAITAI CONTEXT:

Anubha Parashar is associated with GaitAI's research work.
GaitAI focuses on human movement intelligence, gait analysis,
mobility, safety and responsible AI.
"@
        },

        @{
            role = "user"
            content = "Who is Anubha Parashar?"
        }
    )

    maxOutputTokens = 120
} | ConvertTo-Json -Depth 6

Invoke-RestMethod `
    -Uri "http://127.0.0.1:8788/generate" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

Returned:

```text
Anubha Parashar is associated with GaitAI's research work.
```

Observed response metadata included usage information and latency around:

```text
1241 ms
```

This was the decisive proof that:

| Capability | Status |
|---|---|
| Workers AI inference | ✅ |
| Llama model | ✅ |
| System prompt | ✅ |
| Custom context | ✅ |
| Context-grounded answer | ✅ |

---

## 15. What remains: automate the context

The manually typed `GAITAI CONTEXT:` was only a proof.

Production must retrieve the context automatically:

```text
Question
    ↓
Retrieve GaitAI records automatically
    ↓
Pass canonical records into the prompt
    ↓
Workers AI
    ↓
Grounded answer
```

---

## 16. Existing GaitAI RAG architecture

The repository already contains most of the required components:

```text
scripts/build-corpus.mjs
worker/src/generated/knowledge.json
worker/src/grounding.ts
worker/src/index.ts
worker/src/workers-ai.ts
src/lib/ask/corpus
src/lib/ask/retrieval
src/lib/ask/prompt
```

The architecture is roughly:

```text
Browser
    ↓
deterministic retrieval
    ↓
selectedRecordIds
    ↓
Worker
    ↓
resolve IDs against Worker-owned canonical corpus
    ↓
buildMessages()
    ↓
Workers AI
```

This architecture should be preserved rather than replaced.

---

## 17. Canonical corpus

The Worker owns a generated canonical corpus:

```text
worker/src/generated/knowledge.json
```

It is generated at build time by:

```text
scripts/build-corpus.mjs
```

`knowledge.json` should remain generated output, not something manually edited every time a page changes.

---

## 18. Browser retrieval and trust model

The browser may select relevant record IDs.

Example conceptual payload:

```json
{
  "question": "Who is Anubha?",
  "pathname": "/",
  "selectedRecordIds": [
    "about-anubha-parashar",
    "research-gait"
  ]
}
```

The Worker must **not** trust arbitrary GaitAI record text sent by the browser.

The browser selects IDs; the Worker resolves those IDs against its own canonical corpus.

Unknown IDs are discarded.

This prevents client-side prompt injection from becoming trusted GaitAI evidence.

---

## 19. Worker-side grounding

The production Worker uses logic equivalent to:

```text
resolveRecords(ask.selectedRecordIds, ask.pathname)
```

against its canonical corpus.

If no valid records resolve, the request can fail with a `no_records`-style response instead of blindly calling the LLM.

The trust boundary is:

```text
Untrusted client selection
    ↓
Trusted server-side ID resolution
    ↓
Trusted canonical GaitAI content
    ↓
LLM
```

---

## 20. Shared prompt construction

The project already has shared prompt logic in:

```text
src/lib/ask/prompt
```

with a shared message builder such as:

```text
buildMessages(...)
```

The preferred implementation is to improve/reuse this shared path instead of creating a parallel Workers-AI-only prompt system.

---

## 21. Why RAG instead of fine-tuning

We explicitly chose not to fine-tune Llama on the whole website.

Reasons:

- the website changes frequently
- Insights may publish frequently
- products and research pages evolve
- retraining is slower and more expensive
- fine-tuned knowledge becomes stale
- source attribution is harder
- hallucination control is weaker

RAG gives immediate knowledge updates after a corpus rebuild:

```text
New article/product/publication
    ↓
Normal repository build
    ↓
Corpus regenerated
    ↓
Ask GaitAI can retrieve it
```

No model retraining is required.

---

## 22. Website content that should enter the corpus

Target all meaningful **public** GaitAI content, including where present:

- homepage
- About
- GaitAI Core/platform information
- MobilityCare
- SecureVision
- all public products/modules
- Use Cases
- Research
- Publications
- publication entries/pages
- Insights index
- every Insights article
- GaitScape
- Labs / Biometrics Lab
- responsible AI
- privacy-by-design
- gait analysis explanations
- movement intelligence explanations
- public technical descriptions
- FAQs
- public people/profile information
- public research/talk information

Prefer repository source-of-truth content over runtime crawling of the live website.

---

## 23. Content that should not enter the corpus

Exclude:

- repeated navigation
- repeated footer text
- cookie UI
- admin pages
- admin-controlpanel
- API keys
- secrets
- environment variables
- private configuration
- build metadata
- hidden/internal-only content
- private data
- repetitive decorative labels

Legal/privacy content can remain searchable when genuinely useful.

---

## 24. Semantic chunking

Do not make every long article one giant record.

Prefer semantic chunks based on:

- headings
- article sections
- conceptual units
- product sections
- research sections
- FAQ entries

Example record:

```json
{
  "id": "about-anubha-parashar",
  "title": "Anubha Parashar",
  "sectionTitle": "Research",
  "url": "/research/...",
  "type": "person",
  "topics": [
    "gait research",
    "movement intelligence"
  ],
  "text": "..."
}
```

Stable IDs are important for deterministic retrieval and tests.

---

## 25. Retrieval strategy

Use the existing deterministic retrieval engine first.

A paid vector database is not required unless retrieval quality later proves insufficient.

Useful ranking signals:

- exact title match
- exact phrase match
- partial-name match
- token overlap
- topic match
- content relevance
- current pathname
- content type
- route relevance

A normal query should retrieve approximately:

```text
5–7 records
```

rather than the entire website.

---

## 26. Name matching requirement

Person questions need strong partial-name matching.

```text
Who is Anubha?
```

should retrieve:

```text
Anubha Parashar
```

Likewise:

```text
Who is Apoorva?
```

should retrieve:

```text
Apoorva Parashar
```

only if those records genuinely exist in public GaitAI source content.

The system must not fabricate unsupported person records.

---

## 27. Why the entire site should not be sent to the LLM

Bad:

```text
500 pages
    ↓
LLM
```

Problems:

- expensive
- slow
- noisy
- context-limit pressure
- weak relevance
- harder hallucination control

Correct:

```text
500 pages
    ↓
local retrieval
    ↓
best 5–7 records
    ↓
Workers AI
```

---

## 28. Recommended grounded prompt behavior

Conceptually:

```text
SYSTEM

You are Ask GaitAI, the grounded AI assistant for GaitAI.

For questions about GaitAI, its people, products, research,
publications, projects, Labs, Insights or capabilities, answer
using the supplied GaitAI evidence.

Rules:

- If relevant evidence exists, answer directly.
- Do not begin with generic disclaimers when the supplied evidence answers the question.
- Do not invent GaitAI facts.
- Do not infer unsupported credentials, partnerships, metrics, capabilities or claims.
- Do not discuss missing personal details unless the user asks.
- Prefer concise, useful answers.
- When evidence is insufficient, say the available GaitAI information does not establish the answer.
- Keep GaitAI-specific claims grounded in supplied records.

GAITAI EVIDENCE:

[1]
Title: ...
URL: ...
Content: ...

[2]
Title: ...
URL: ...
Content: ...

USER:
{question}
```

Prefer implementing this through the existing shared `buildMessages()` path.

---

## 29. General knowledge vs GaitAI-specific knowledge

Ask GaitAI may answer general questions using general model knowledge.

Example:

```text
What is gait analysis?
```

But:

```text
What gait analysis does GaitAI perform?
```

must be grounded in GaitAI records.

The LLM must never convert generic model knowledge into an unsupported GaitAI claim.

---

## 30. Sources in production responses

GaitAI-specific answers should return canonical sources.

Preferred API shape:

```json
{
  "answer": "...",
  "sources": [
    {
      "title": "GaitAI Research",
      "url": "/research/"
    },
    {
      "title": "MobilityCare",
      "url": "/mobilitycare/"
    }
  ]
}
```

Rules:

- URLs come from canonical corpus metadata
- the LLM does not invent URLs
- duplicate sources are removed
- frontend renders sources as clickable links

---

## 31. Keep `/generate` separate from production

The benchmark endpoint:

```text
POST /generate
```

exists to test:

- whether `env.AI` works
- whether a Cloudflare model works
- whether the adapter parses the response
- whether the model follows a system prompt

It must remain loopback/dev-only.

Production Ask GaitAI should continue through its real Worker path with:

- validation
- grounding
- rate limiting
- CORS controls
- provider abstraction
- error classification
- quota handling
- failure mapping

---

## 32. Workers AI is a provider, not the whole architecture

Current verified provider/model:

```text
Cloudflare Workers AI
@cf/meta/llama-3.2-3b-instruct
```

The provider layer should remain centralized so the system can later support:

```text
RAG Engine
    ↓
Provider Router
    ├─ Oracle Ollama
    ├─ Workers AI
    ├─ Gemini / another provider
    └─ another fallback
```

RAG should not need to be rewritten when the provider changes.

---

## 33. Production test questions

End-to-end tests should include:

```text
Who is Anubha Parashar?
Who is Anubha?
Who is Apoorva Parashar?
Who is Apoorva?
What is GaitAI?
What is MobilityCare?
What is SecureVision?
What is GaitScape?
What does GaitAI research?
What publications does GaitAI have?
What happens in the Biometrics Lab?
What is movement intelligence?
How does GaitAI use walking video?
What does GaitAI say about privacy?
What are the latest GaitAI Insights?
```

For every GaitAI-specific question verify:

```text
question
    ↓
correct records selected
    ↓
canonical records resolved
    ↓
Workers AI receives relevant context
    ↓
answer is grounded
    ↓
correct source URLs returned
```

---

## 34. Hallucination test

Include a deliberately unsupported question such as:

```text
Which Fortune 500 companies use GaitAI?
```

If the corpus does not contain customer evidence, Ask GaitAI must not invent customers.

It should say that the available GaitAI information does not establish the answer.

---

## 35. Development diagnostics

For local development, log:

- question
- selected record IDs
- retrieval scores
- resolved record titles
- provider
- model
- HTTP status
- latency

Example:

```text
[Ask GaitAI]

question: Who is Anubha?

retrieved:
  0.94  about-anubha-parashar
  0.71  research-gait

provider: workers-ai
model: @cf/meta/llama-3.2-3b-instruct
status: 200
latency: 1241ms
```

Do not expose internal debug information publicly in production.

---

## 36. Existing Workers AI failure model

The Workers AI adapter already accounts for provider failures such as:

- free quota
- capacity
- paid-model requirement
- permission
- invalid model
- invalid request
- timeout
- malformed response
- empty response
- upstream failure

Preserve this classification.

RAG should not bypass the existing provider abstraction.

---

## 37. Security principles

### Never trust browser-provided GaitAI text

Client sends:

```text
selectedRecordIds
```

Server resolves them against:

```text
canonical knowledge.json
```

### Never index secrets

Exclude:

- credentials
- tokens
- `.env`
- private config
- admin-only content

### Never fabricate unsupported site facts

If evidence is absent, say the evidence is insufficient.

### Canonical source links

Source titles/URLs come from trusted corpus metadata, not the LLM.

### Keep benchmark local

`/generate` is for provider verification, not unrestricted public inference.

---

## 38. Performance principles

Preferred:

```text
Corpus
    ↓
fast deterministic search
    ↓
5–7 records
    ↓
compact prompt
    ↓
Workers AI
```

Avoid:

- sending the entire corpus to the model
- unnecessary vector infrastructure
- heavyweight browser dependencies
- repeated fetching of identical data
- crawling the public site for every question

---

## 39. Build/update lifecycle

Preferred lifecycle:

```text
Website source content changes
    ↓
Build process
    ↓
scripts/build-corpus.mjs
    ↓
worker/src/generated/knowledge.json
    ↓
Worker deployment
    ↓
Ask GaitAI knows updated public content
```

This is especially important if Insights publishes frequently.

---

## 40. End-to-end acceptance criteria

The implementation is complete only when this works without manually typing a `GAITAI CONTEXT` block:

```text
User asks:
"Who is Anubha?"

    ↓

GaitAI retrieval automatically finds
the relevant public record(s)

    ↓

Browser sends selected canonical IDs

    ↓

Worker resolves IDs against its own corpus

    ↓

buildMessages constructs grounded context

    ↓

Cloudflare Workers AI receives context

    ↓

Llama generates answer

    ↓

Ask GaitAI returns answer + source links
```

---

## 41. What has already been proven

| Item | Status |
|---|---|
| Node 22 runtime for Wrangler | ✅ |
| Wrangler benchmark Worker starts | ✅ |
| `env.AI` remote binding | ✅ |
| Cloudflare Workers AI reachable | ✅ |
| Llama 3.2 3B inference | ✅ |
| `POST /generate` schema understood | ✅ |
| Real generated text returned | ✅ |
| General gait question | ✅ |
| System prompt | ✅ |
| Manually supplied GaitAI context | ✅ |
| Grounded Anubha test | ✅ |
| Automatic full-site RAG | 🔧 Implementation stage |
| Production Ask GaitAI RAG E2E | 🔧 Implementation stage |

---

## 42. Exact provider verification command

Start the benchmark Worker:

```powershell
cd "C:\Users\Anubha\Documents\website\GaitAI-main\GaitAI\worker"

npx wrangler@4.119.0 dev -c wrangler.bench.jsonc --port 8788
```

Second terminal:

```powershell
$body = @{
    model = "@cf/meta/llama-3.2-3b-instruct"
    messages = @(
        @{
            role = "user"
            content = "What is human gait? Answer in one short sentence."
        }
    )
    maxOutputTokens = 100
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
    -Uri "http://127.0.0.1:8788/generate" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

Expected proof:

```text
POST /generate 200 OK
```

plus generated output.

---

## 43. Exact manual context-grounding proof

This is a provider/context test only, not the final production RAG API:

```powershell
$body = @{
    model = "@cf/meta/llama-3.2-3b-instruct"

    messages = @(
        @{
            role = "system"
            content = @"
You are Ask GaitAI.

Answer using ONLY the supplied GaitAI context.

Important rules:
- If the context contains information relevant to the question, answer directly.
- Do NOT start with phrases such as "I don't have information" when relevant context exists.
- Do not invent facts.
- Do not discuss missing personal details unless the user asks for them.
- Give a concise, confident answer based only on the provided evidence.

GAITAI CONTEXT:

Anubha Parashar is associated with GaitAI's research work.
GaitAI focuses on human movement intelligence, gait analysis,
mobility, safety and responsible AI.
"@
        },

        @{
            role = "user"
            content = "Who is Anubha Parashar?"
        }
    )

    maxOutputTokens = 120
} | ConvertTo-Json -Depth 6

Invoke-RestMethod `
    -Uri "http://127.0.0.1:8788/generate" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

Observed answer:

```text
Anubha Parashar is associated with GaitAI's research work.
```

This proves the model can consume trusted GaitAI context.

---

## 44. What the final production test must look like

After RAG integration, do **not** manually inject `GAITAI CONTEXT`.

The final test must simply ask the real Ask GaitAI endpoint:

```text
Who is Anubha?
```

and verify:

```text
GaitAI corpus
→ retrieval
→ canonical Worker resolution
→ prompt construction
→ Workers AI
→ answer
```

---

## 45. Final summary

The key finding was:

> **Workers AI was already working. What the raw benchmark lacked was GaitAI context.**

We proved:

1. **The LLM works**
   - Cloudflare Workers AI successfully runs `@cf/meta/llama-3.2-3b-instruct`.

2. **The LLM can follow a GaitAI grounding prompt**
   - supplying GaitAI context manually produced the expected grounded answer.

3. **The repository already contains the foundation for automatic context**
   - generated canonical corpus
   - deterministic retrieval
   - selected record IDs
   - Worker-side canonical resolution
   - shared prompt construction
   - Workers AI adapter

Therefore the production solution is:

```text
GaitAI website
    +
RAG
    +
Cloudflare Workers AI LLM
    =
Ask GaitAI
```

The remaining implementation work is to ensure the corpus covers the full public GaitAI website and wire the existing retrieval/grounding path into the verified Workers AI provider end-to-end.
