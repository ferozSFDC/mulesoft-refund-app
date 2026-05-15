# MuleSoft Agentic Refund Solution
### 3-Day Course Reference Implementation

End-to-end, enterprise-grade agentic customer refund workflow.
**All 4 apps run locally in mock mode — no Salesforce org, Bedrock, or Slack account needed to prove the flow.**

---

## Architecture

```
Slack /refund              Experience API            Process API
/refund order #ORD-7781  → 04-refund-experience-api → 03-refund-reasoner-api
                                                          │
                              ┌───────────────────────────┤
                              ▼                           ▼
                    01-customer-360-mcp         02-service-cloud-mcp
                    (Data Cloud System API)     (Service Cloud System API)
                    MCP JSON-RPC Server         MCP JSON-RPC Server
```

| App | Port | Role | Layer |
|-----|------|------|-------|
| `01-customer-360-mcp` | 8081 | Data Cloud customer 360 lookup | System API |
| `02-service-cloud-mcp` | 8082 | Case + Refund creation (idempotent) | System API |
| `03-refund-reasoner-api` | 8083 | Orchestrates: guardrails → Bedrock → Service Cloud | Process API |
| `04-refund-experience-api` | 8084 | Slack slash command + Block Kit responses | Experience API |

---

## Prerequisites

- **Anypoint Studio 7.18+** or **Anypoint Code Builder** with Mule 4.6+ runtime
- Java 17
- Maven 3.9+ (with Anypoint credentials in `~/.m2/settings.xml`)
- Postman (for the Postman collection proof)

### Maven settings.xml (required for Anypoint Exchange artifacts)

```xml
<server>
  <id>anypoint-exchange-v3</id>
  <username>YOUR_ANYPOINT_USERNAME</username>
  <password>YOUR_ANYPOINT_PASSWORD</password>
</server>
<server>
  <id>mulesoft-releases</id>
  <username>YOUR_ANYPOINT_USERNAME</username>
  <password>YOUR_ANYPOINT_PASSWORD</password>
</server>
```

---

## Running Locally (Mock Mode — No External Credentials Needed)

All `config.yaml` files ship with `mock.enabled: "true"`. In this mode:
- Data Cloud calls return a pre-built GOLD-tier customer profile
- Bedrock calls return a mock LLM decision (APPROVED / ESCALATION based on amount)
- Salesforce calls generate fake Case and Refund IDs
- Slack calls are skipped unless real tokens are provided

### Option A — Anypoint Studio

1. Import each app: **File → Import → Anypoint Studio Project from File System**
2. Run in the order: 01 → 02 → 03 → 04
3. Studio's console will show `DEPLOYED` for each

### Option B — Maven / CLI

```bash
cd 01-customer-360-mcp && mvn mule:run &
cd ../02-service-cloud-mcp && mvn mule:run &
cd ../03-refund-reasoner-api && mvn mule:run &
cd ../04-refund-experience-api && mvn mule:run &
```

### Verify all 4 apps are up

```bash
curl http://localhost:8081/health
curl http://localhost:8082/health
curl http://localhost:8083/health
curl http://localhost:8084/health
```

All should return `{ "status": "UP" }`.

---

## Proving It Works — Postman Collection

Import `postman-collection.json` into Postman.

Run the collection in order. All 14 tests should pass:

| Folder | What it proves |
|--------|---------------|
| 1. Health Checks | All 4 apps deployed and responding |
| 2. C360 MCP | MCP protocol (initialize, tools/list, tools/call), auth rejection |
| 3. SC MCP | Case creation, idempotency (same key = same Case ID), refund processing |
| 4. Reasoner API | Guardrails (over-cap deny, auto-approve, escalation), mock LLM, prompt injection blocked |
| 5. Full E2E | Single call → guardrails → mock LLM → createCase → processRefund → structured response |

### Quick curl proof (E2E happy path)

```bash
curl -s -X POST http://localhost:8083/api/v1/refunds/evaluate \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": "CUST-SARAH",
    "orderId": "ORD-ATHENA-001",
    "refundAmount": 120.00,
    "reason": "Jacket zipper broken on arrival",
    "requestId": "ORD-ATHENA-001-SARAH-TEST"
  }' | python3 -m json.tool
```

Expected output:
```json
{
  "decision": "APPROVED",
  "confidence": 0.92,
  "reasoning": "Customer is GOLD tier with low refund history; claim is consistent with order.",
  "refundAmount": 120.0,
  "requiresHumanApproval": false,
  "caseId": "CASE-XXXXX",
  "refundId": "REF-XXXXX"
}
```

### Idempotency proof

Run the same curl twice. The caseId and refundId will be identical — the agent can retry safely.

---

## Switching to Real Integrations

### 1. Salesforce Data Cloud (`01-customer-360-mcp`)

1. Set `mock.enabled: false` in `config.yaml`
2. Uncomment the `mule-salesforce-data-cloud-connector` dependency in `pom.xml`
3. Fill in org credentials in `config.yaml`
4. Uncomment the `<salesforce-data-cloud:query>` block in `customer-360-mcp.xml`

### 2. Salesforce Service Cloud (`02-service-cloud-mcp`)

1. Set `mock.enabled: false` in `config.yaml`
2. Uncomment the `mule-salesforce-connector` in `pom.xml`
3. Fill in `salesforce.*` credentials in `config.yaml`
4. Add custom fields to Case object: `Refund_Amount__c`, `Refund_Decision__c`, `Refund_Idempotency_Key__c`
5. Create `Refund__c` custom object with: `Case__c (lookup)`, `Amount__c`, `Status__c`, `Idempotency_Key__c`
6. Uncomment `<sfdc:create>` and `<sfdc:update>` blocks in `service-cloud-mcp.xml`

### 3. AWS Bedrock (`03-refund-reasoner-api`)

1. Set `mock.enabled: false` in `config.yaml`
2. Fill in `bedrock.accessKeyId`, `bedrock.secretAccessKey`, `bedrock.region`
3. Ensure your IAM role has `bedrock:InvokeModel` permission for `anthropic.claude-3-5-sonnet-*`
4. For production, use the MAC Bedrock Connector from Anypoint Exchange instead of raw HTTP — it handles AWS Signature V4 signing automatically

### 4. Slack (`04-refund-experience-api`)

1. Create a Slack app at api.slack.com/apps
2. Add slash command `/refund` pointing to `https://your-domain/slack/events`
3. Enable Interactivity, set Request URL to `https://your-domain/slack/interactions`
4. Add bot scopes: `chat:write`, `channels:read`
5. Fill in `slack.signingSecret`, `slack.botToken`, `slack.approvalChannelId` in `config.yaml`
6. Use ngrok for local testing: `ngrok http 8084`

---

## Decision Logic (Guided Determinism)

```
Incoming refund request
        │
        ▼
┌─────────────────────────────────┐
│   DETERMINISTIC GUARDRAILS      │  (no LLM cost, no latency)
│  amount ≤ 0        → DENIED     │
│  amount > $1,000   → DENIED     │
│  amount ≤ $50      → APPROVED   │
└─────────────┬───────────────────┘
              │ $50 < amount ≤ $1,000
              ▼
┌─────────────────────────────────┐
│   DATA CLOUD ENRICHMENT         │
│   getCustomerProfile            │
│   getRefundHistory              │
└─────────────┬───────────────────┘
              ▼
┌─────────────────────────────────┐
│   BEDROCK REASONING             │
│   Claude 3.5 Sonnet             │
│   Structured JSON output        │
│   decision + confidence +       │
│   reasoning + auditNotes        │
└─────────────┬───────────────────┘
              │
    ┌─────────┼──────────┐
    ▼         ▼          ▼
APPROVED  ESCALATION  DENIED
    │         │          │
 createCase  createCase  (no case)
 processRefund  (wait)
    │         │
    └────┬────┘
         ▼
   Slack response
```

---

## MUnit Tests

```bash
# Run all tests for one app
cd 01-customer-360-mcp && mvn test

# Tests cover:
# App 1: MCP profile response, tools/list structure
# App 2: createCase idempotency (2 calls → same caseId), processRefund PROCESSED status
# App 3: Over-cap deny, auto-approve, zero-amount deny, mock LLM approve, prompt injection
# App 4: Block Kit header for APPROVED, DENIED, ESCALATION_REQUIRED
```

---

## Course Module Mapping

| Module | This App | Key Code |
|--------|----------|----------|
| 1 — Application Networks | All 4 | Architecture diagram above |
| 2 — MCP Servers | `01-customer-360-mcp` | `customer-360-mcp.xml` — tools/list, tools/call, session auth |
| 3 — Guided Determinism | `03-refund-reasoner-api` | `deterministic-guardrails-subflow` |
| 4 — Bedrock + AI Gateway | `03-refund-reasoner-api` | `bedrock-reason-subflow`, system prompt |
| 5 — Slack + Service Cloud | `02-service-cloud-mcp` + `04-refund-experience-api` | Block Kit builders, idempotency store |
| 6 — Governance | `02-service-cloud-mcp` | `IdempotencyStore`, bearer token guards |
| 7 — Observability | All 4 | `/health` endpoints, structured logging |
| 8 — Eval + CI/CD | All 4 | MUnit suites, Postman collection |
| Capstone | All 4 | Full solution = this repo |
