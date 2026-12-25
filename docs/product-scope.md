# Product scope

## Product boundary

B2BSignalHarbor is intended to convert authorized B2B sales interactions into structured, evidence-linked account knowledge for review and potential CRM enrichment.

The stated interaction context includes calls, meetings, and messages. The intended outputs include customer needs, objections, competitor signals, commitments, follow-up opportunities, unresolved questions, and churn-related concerns.

## Interaction and information categories

| Category | Intended purpose | Documentation status |
|---|---|---|
| Calls, meetings, and messages | Provide authorized commercial interaction context. | Part of the stated product concept; permitted channels and capture conditions remain open. |
| Customer needs and pain points | Preserve customer requirements and concerns expressed in interactions. | Intended output category; extraction quality has not been validated. |
| Objections and competitor signals | Capture objections and competitor mentions for account context. | Intended output category; interpretation criteria remain open. |
| Commitments and follow-ups | Preserve commitments, deadlines, next steps, and unresolved questions. | Intended output category; human confirmation remains central. |
| Churn-related concerns | Surface statements or signals that may warrant salesperson attention. | Intended context; no automated churn classification or prediction claim is established. |
| Evidence traceability | Link an extracted statement or insight to the source interaction. | Product expectation; evidence representation and quality criteria remain open. |
| CRM enrichment | Present reviewed account context for possible CRM updates. | Intended outcome; salesperson confirmation is required before proposed updates. |

## Product-level expectations

The concept suggests that future outputs should be:

- grounded in interactions that are authorized for the intended purpose;
- traceable to the source material supporting each statement;
- clear about direct source facts versus summaries and inferences;
- explicit when account or speaker identity is uncertain;
- reviewable and correctable by responsible sales users; and
- kept separate from CRM changes until an authorized salesperson confirms them.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## CRM and human-review boundary

The existing customer CRM remains the system of record. B2BSignalHarbor is not intended to silently create or merge customer identities or update CRM records without review.

The product concept calls for a human to confirm the exact target account/contact and the proposed update before any write-back. No autonomous customer communication or sales action is established.

## Non-goals and boundaries

- **Not a CRM replacement.** The product enriches the existing CRM rather than replacing it.
- **Not an autonomous sales agent.** It does not contact customers, negotiate, change prices or discounts, or close deals.
- **Not an employee-performance monitor.** Employee performance, personality, emotion, or related inference is outside the stated product boundary.
- **Not an automated churn classifier.** Churn-related concerns may be surfaced for human review; predictive classification is not established.
- **Not an unrestricted interaction collector.** Technical availability of a call, meeting, or message does not establish permission to process it.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, production operation, or measured commercial outcomes.

## Scope still to be resolved

- initial user roles, customer segment, and supported sales workflows;
- channels, platforms, languages, and relevant jurisdictions;
- notice, consent, or other applicable processing-basis requirements;
- customer, account, contact, and speaker identity review expectations;
- extraction categories, evidence standards, and human-adjudication criteria;
- CRM systems, allowed fields, and user-confirmed update scope;
- privacy, security, tenant isolation, retention, and deletion expectations;
- evaluation datasets, representative scenarios, and measurable criteria; and
- supported delivery, compatibility, and maintenance expectations.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe ingestion services, transcription pipelines, event ledgers, entity-resolution components, data schemas, APIs, model providers, scoring systems, databases, or deployment topology.
