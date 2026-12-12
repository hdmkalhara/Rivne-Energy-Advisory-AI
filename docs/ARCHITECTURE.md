# Technical approach and architecture

The correction continues the Vue, Vuex and Express implementation on GENIE.AI at `0c4a798f630d8f31a7339b6f5fa8145fba015ff1`. GENIE.AI remains responsible for account identity, saved conversations, hierarchy, routing and history. The Rivne overlay introduces a small, bilingual catalogue and a CPU-only advisory branch. Other category scopes still take their existing GENIE.AI retrieval path.

```mermaid
flowchart LR
  User["Resident, association, business or municipal adviser"]
  UI["GENIE.AI Vue dashboard and calculator"]
  Gate["Trusted HTTPS gateway"]
  Auth["Keycloak RS256 verifier and account provisioning"]
  API["Express query and history endpoints"]
  DB["ArangoDB volumes"]
  Branch{"Approved Rivne scope or General Chat?"}
  Native["Native GENIE.AI retrieval"]
  Policy{"Calculation, reviewed workflow or model explanation?"}
  Engine["Shared deterministic energy engine"]
  Catalogue["Bilingual catalogue with document locators"]
  Model["Private llama.cpp and Qwen 1.5B"]
  Evidence["Evidence status, assumptions and source references"]
  User --> UI --> Gate --> API
  API --> Auth
  API --> DB
  API --> Branch
  Branch -->|Native scope| Native
  Branch -->|Rivne| Policy
  Policy --> Engine
  Policy --> Catalogue
  Catalogue --> Model
  Engine --> Evidence
  Catalogue --> Evidence
  Model --> Evidence --> API
  API -->|SSE| UI
```

```mermaid
sequenceDiagram
  participant U as User
  participant V as Vue and Vuex
  participant K as Gateway and verifier
  participant Q as Query service
  participant M as Inference
  U->>V: Choose scope and submit question
  V->>K: Locale, scope, UUID and recent valid turns
  K->>Q: Authenticated request and authorized hierarchy
  alt Recognized numeric request
    Q->>Q: Normalize units, validate period, calculate and format
  else Reviewed building profile or heating workflow
    Q->>Q: Return localized checklist or evidence guidance
  else Evidence-aware model turn
    Q->>Q: Retrieve up to three localized reference records
    Q->>M: Bounded prompt and JSON schema
    M-->>Q: Candidate answer, citation IDs and completion reason
    Q->>Q: Validate identifiers, numeric tokens, language and completion
  end
  Q-->>V: Answer, metadata and terminal event after persistence
  opt User stops or leaves the conversation
    V--xK: Abort its fetch
    Q--xM: Cancel the private request if started
  end
```

## Design decisions

- The welcome header and toolbar stay in the layout. The collapsed sidebar has a 50 px viewport reservation at off-canvas widths. The header and toolbar leave room for its handle. New Chat and saved-chat loading operate on the same Vuex state. Each new or restored conversation gets a separate request UUID. Legacy client snapshots receive one on rehydration and existing saved conversations retain their content and scope.
- A request generation counter guards late stream callbacks. Once a user cancels, the incomplete turn stays visible with a retry action and is excluded from later context and saves. New Chat invalidates pending saved-chat reads. Keyboard dismiss returns from the calculator to its trigger.
- `src/rivne/energy.cjs` is the single calculation engine. Vue imports it directly and the advisory backend uses the same file via a read-only bind in Compose. Natural-language parsing covers explicit annual intensity. `/calc` handles the complete numeric workflow with named fields and conservative validation. User inputs and estimated scenarios are labeled. Division by zero produces an undefined result.
- Retrieval is a bounded bilingual lexical ranking over 16 curated records. A relevant follow-up can reuse prior topical text. Reviewed initial heating measures are ordered from checking schedules and temperature to recording observations and then commissioning a capital assessment. The reviewed intake checklist asks for metering boundaries for apartments.
- Abbreviated prompts and a 288-token JSON budget serve the existing model. A length-limited, mixed-language, unsupported-numeric or uncited candidate falls back to relevant reference summaries. Membership of a citation ID is checked. Factual entailment across arbitrary model output requires human evaluation.
- Use Keycloak cryptographic verification and configured realm trust. `RIVNE_JWT_AUDIENCE` optionally binds tokens to a resource audience using the existing verifier. The current checkout historically left this opt-in. It remains unset until the operator confirms a matching Keycloak audience mapper. TLS certificate checking remains enabled. Diagnostics use bounded error categories and omit body content, JWT payloads and identity strings.
- Compose keeps model networking internal and does a single frontend build. Database and gateway hardening may be activated in a maintenance window using `--harden-infrastructure`. Docker Compose's merge override puts ArangoDB's existing host port on IPv4 loopback. Kong's access format excludes the query string and headers. Application log changes apply on a normal correction install.
