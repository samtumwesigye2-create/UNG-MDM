# UNG-ERP Integration and Security Contract
**Status:** Proposed architecture contract  
**Version:** 1.0  
**Scope:** UNG-MDM, UNG-PROCURE, UNG-VECTOR, UNG-MIDAS, UGAFORCE-HR, UGASHIP, NEXUS, JANUS, ATLAS, SENTINEL

## 1. Purpose

UNG-ERP is the unified enterprise workspace and process layer. It does not replace the domain services. Each domain service remains authoritative for its own transactions and data; UNG-ERP provides one navigation, identity, workflow, reporting, and cross-domain experience.

This document establishes the integration and security rules that new ERP integrations must follow. It is an architecture contract, not a claim that every requirement is already implemented.

## 2. System ownership

| Domain | System of record | Owns |
|---|---|---|
| Shared master data | UNG-MDM | Canonical identifiers, master-data domains, reference records, stewardship metadata |
| Procurement | UNG-PROCURE | Requisitions, sourcing, bids, purchase orders, procurement approvals |
| Inventory and warehousing | UNG-VECTOR | Materials, locations, stock balances, receipts, transfers, adjustments |
| Finance | UNG-MIDAS | General ledger, journals, AP, treasury, reconciliation, financial statements |
| Human resources | UGAFORCE-HR | Employee lifecycle and HR records |
| Destination and logistics | UGASHIP / logistics services | Destination resolution and, as implemented, shipment records and delivery events |
| Enterprise workflow and UI | UNG-ERP | Cross-domain user experience, process orchestration, consolidated views; not duplicate domain ledgers |

A service must not write directly into another service's database. Cross-domain changes use authenticated APIs or NEXUS events.

## 3. Identity and authorization

### 3.1 Human and delegated access

- JANUS is the authority for user identity, authentication, token introspection, roles, and permissions.
- Every externally reachable domain API must validate the presented JANUS bearer token or use a documented trusted gateway assertion that preserves equivalent verification.
- Services must derive permissions from the verified principal, not from caller-supplied permission headers.
- Deny by default. Each route declares a specific permission, such as `midas.ledger.read`, `vector.inventory.write`, or `procure.orders.approve`.
- Use narrowly scoped domain permissions. MDM should move from bootstrap permissions to dedicated `mdm.*` permissions before broad production adoption.
- Record the authenticated actor identity on every material business mutation.

### 3.2 Service-to-service access

- Service identities are provisioned and authorized through JANUS.
- Each service receives only the destination scopes it needs.
- Secrets are supplied through the deployment secret manager; never commit tokens or credentials.
- A missing, expired, invalid, or insufficient credential fails closed. No fallback to unauthenticated calls or caller-provided permission lists.
- Rotate credentials without changing business identifiers or event idempotency keys.

### 3.3 Audit

Material actions must emit audit facts containing actor/service identity, action, target entity, timestamp, correlation ID, outcome, and relevant reason code. SENTINEL is the audit destination. Do not place credentials or unnecessary sensitive employee data in audit payloads.

## 4. API conventions

- Prefix versioned APIs with `/v1`.
- Use JSON request and response bodies with explicit schemas.
- Use stable UUIDs or other globally unique immutable IDs; human-readable codes are separate fields.
- Use UTC RFC 3339 timestamps.
- Return consistent HTTP semantics: 400 invalid input, 401 unauthenticated, 403 unauthorized, 404 absent resource, 409 state/conflict, 422 domain validation, 503 unavailable dependency.
- Mutating endpoints support an idempotency key where clients may retry.
- Expose `/health` for process health and `/ready` for dependency readiness. Readiness must not claim ready when required authorization or persistence dependencies are unavailable.
- Do not expose database URLs, secret values, tokens, stack traces, or internal exception details in API responses.

## 5. NEXUS event contract

Cross-service business events use the NEXUS message path and a versioned envelope. Required fields:

```json
{
  "event_id": "immutable-unique-event-id",
  "event_type": "procurement.purchase_order.issued",
  "schema_version": "1.0",
  "source_system": "UNG-PROCURE",
  "target_system": "UNG-VECTOR",
  "occurred_at": "2026-11-29T12:00:00Z",
  "correlation_id": "business-process-id",
  "causation_id": "prior-event-id-or-null",
  "idempotency_key": "stable-business-operation-key",
  "actor": {
    "type": "user-or-service",
    "id": "verified-principal-id"
  },
  "payload": {}
}
```

Rules:

1. Event IDs are immutable and globally unique.
2. Event type and schema version are explicit; incompatible changes require a new schema version.
3. Producers persist the business mutation and an outbox record in the same database transaction.
4. NEXUS dispatches durable outbox records; transient delivery failure must not lose the event.
5. Consumers persist an inbox/deduplication record keyed by event ID (and validate idempotency key where applicable) before applying effects.
6. Repeated delivery must not duplicate stock, journals, invoices, or shipment actions.
7. Consumers validate source, target, event type, schema version, and authorization before processing.
8. Retry transient failures with bounded backoff. Invalid or permanently rejected events go to an observable dead-letter/quarantine path with replay controls.
9. Event payloads contain only the minimum data needed; use domain API references for larger or sensitive records.

## 6. Core enterprise workflows

### 6.1 Procure to pay

1. A requester creates a requisition in PROCURE.
2. The approval workflow records authorized decisions and actor identity.
3. PROCURE issues a purchase order and emits an event through its durable outbox.
4. VECTOR records expected receipt and later confirms actual receipt and stock movement.
5. MIDAS receives the approved purchase and receipt facts, performs invoice matching, and records the supplier liability.
6. MIDAS executes authorized payment and reconciliation.
7. SENTINEL receives auditable action facts; UNG-ERP displays a consolidated process status.

No stage should report completion until the authoritative service confirms its own state transition.

### 6.2 Order to cash

Customer/order management creates the order; VECTOR confirms available or allocated stock; manufacturing services fulfill shortages where applicable; UGASHIP/logistics records dispatch and proof of delivery; MIDAS invoices and records receivables and cash settlement. The owning service remains authoritative at each step.

### 6.3 Hire to retire

UGAFORCE-HR owns employee lifecycle records. MDM may hold only the shared reference identity required by enterprise policy; it must not become a second HR database. Finance receives approved payroll accounting events, not direct access to HR tables.

## 7. Data integrity and ownership

- Each entity has one authoritative writer.
- MDM owns shared reference/master records, not domain transaction histories.
- Domain services own their operational records and lifecycle state.
- Use explicit lifecycle states and legal state transitions; do not infer completion from event delivery alone.
- Monetary amounts require currency codes and decimal-safe storage/calculation.
- Inventory quantities require units of measure and non-negative balance enforcement unless a specifically approved exception exists.
- Financial postings are immutable after posting; corrections use reversal/adjustment entries.
- Employee data is access-controlled and minimized in cross-service events.
- Reconciliation jobs compare authoritative records and surface discrepancies; they do not silently overwrite them.

## 8. Observability and operations

Every cross-service request/event carries a correlation ID. Services publish structured logs, metrics for request/error/latency and queue age, and readiness for required dependencies. Operators need visibility into outbox backlog, retry count, dead-letter count, consumer lag, and reconciliation exceptions.

Production deployments, credential provisioning, database migrations, and production configuration changes require explicit authorization. This document does not authorize any of those actions.

## 9. Conformance gates

A service is ERP-integration-ready only when it demonstrates:

- JANUS-verified user or service identity and route-level permission enforcement.
- No trust in caller-supplied permission headers.
- Explicit data ownership and API/event schemas.
- Durable producer outbox and idempotent consumer behavior for business events.
- Audit attribution and correlation IDs.
- Tests for unauthorized access, duplicate delivery, retry, dependency outage, and invalid schema.
- Health/readiness behavior that reflects required dependencies.
- Documented migration and rollback plan before any production data change.

## 10. Implementation sequence

1. Adopt the authorization contract across MIDAS, MDM, PROCURE, VECTOR, UGAFORCE-HR, and UGASHIP.
2. Publish shared event-envelope and schema-validation libraries/contracts.
3. Add or verify durable outbox/inbox behavior for each business-critical producer/consumer.
4. Establish MDM stewardship, versioning, and dedicated permissions.
5. Implement the unified UNG-ERP workspace and workflow status aggregation.
6. Add end-to-end acceptance tests for procure-to-pay, order-to-cash, and hire-to-retire.

## 11. Current-state note

This contract records the target architecture. Repository inspection has confirmed that several foundations already exist, including MDM domain/record APIs, procurement and planning modules, VECTOR inventory/material functions, MIDAS finance modules, and a separate UGAFORCE-HR application. It does not certify full end-to-end production readiness. Each conformance gate must be verified against code and tests before a service is marked compliant.
