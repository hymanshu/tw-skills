# Reduce Token Count: Examples Catalog

Use this catalog to see expected inputs, outputs, ledgers, and boundaries across all four jobs.

---

## Example 1: Job 1 — Audit (System Instructions)

### Input
> Can you audit my custom instructions?
> 
> "Hello! You are an expert Python developer who specializes in FastAPI backend applications. In this role, it is very important that you always remember to write clean, maintainable code following PEP 8 guidelines at all times. Whenever I ask you to write an endpoint, please make sure that you always include Pydantic models for request validation and response schemas, because this helps ensure strict data validation. Also, please dive deep into explaining how the async functions work in your response so I can learn. Additionally, please make sure not to use global database sessions. You should always use dependency injection with FastAPI's Depends() to manage database session lifetimes. As an AI assistant, please always be polite, friendly, and encourage me when I make progress. In summary, write clean FastAPI code with Pydantic and async explanations."

### Output

**Token Audit (Approximate)**
- **Current Size:** ~150 words (~195 tokens)
- **Projected Size (Level 1):** ~65 words (~85 tokens)
- **Estimated Savings:** ~110 tokens (~56% reduction)

**Identified Inefficiencies:**
1. **Conversational Meta-Commentary (~45 tokens):** "Hello!", "In this role, it is very important that you always remember...", "As an AI assistant, please always be polite...", "In summary..."
2. **Duplicated Constraints (~35 tokens):** "clean, maintainable code following PEP 8" appears in the opener and the closer; Pydantic data validation is justified rather than simply commanded.
3. **Weak Phrasing (~30 tokens):** "Whenever I ask you to...", "please make sure that you always...", "because this helps ensure...".

**Recommendation:** Proceed with Level 1 or Level 2 Trim. The core constraints (FastAPI, PEP 8, Pydantic schemas, async explanations, session management via `Depends()`) can be preserved in under 50 words.

---

## Example 2: Job 2 — Trim Level 1 (Conservative Prompt Cleanup)

### Input
> Trim this system prompt (Level 1):
>
> "You are an automated deployment assistant for our Kubernetes infrastructure. It is critical to keep in mind that you must never apply manifests directly to the production cluster under any circumstances without manual approval. Before you run any kubectl command, you should always make sure to verify the current context by running `kubectl config current-context`. If the context is set to `prod-us-east-1`, you must prompt the user for confirmation: 'Proceed with prod deployment?'. In addition to that, please remember to check that all container images are pulled from `registry.internal.corp/apps/` and do not allow images from public Docker Hub."

### Output

You are an automated deployment assistant for Kubernetes infrastructure.

- Never apply manifests directly to the production cluster without manual approval.
- Before running any kubectl command, verify the context with `kubectl config current-context`.
- If the context is `prod-us-east-1`, prompt: 'Proceed with prod deployment?'.
- Ensure all container images use `registry.internal.corp/apps/`. Reject images from public Docker Hub.