# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the B2BSignalHarbor product concept. It is not an approved execution plan, technical specification, architecture, privacy assessment, or release gate.

## Users and workflow

- Who is the primary buyer and day-to-day user?
- Which B2B sales workflows need better interaction-to-CRM capture?
- Which interaction types are most important: calls, meetings, messages, or a defined subset?
- Which account-management decisions should become easier when interaction context is structured?
- What current manual work should the product reduce, and how would that improvement be measured?

## Interaction permissions and privacy

- Which channels and jurisdictions are in scope?
- What notice, consent, or other documented processing basis is required for each interaction source?
- How are participants informed, and what happens when authorization is unknown or withdrawn?
- Who controls each source artifact and what rights exist to access, process, retain, or delete it?
- What customer, employee, and commercially sensitive information needs special handling?
- What access, tenant boundaries, audit, retention, and deletion expectations apply?

## Account and speaker identity

- Which CRM identifiers and source evidence can support an account/contact association?
- What level of evidence is required before a speaker or customer identity is considered confirmed?
- How should unknown or ambiguous identities be represented and reviewed?
- What should happen when account names are similar or several records could match?
- How can corrections remain traceable without silently changing existing CRM identity records?

## Structured knowledge and evidence quality

- Which fact categories should be supported first?
- How should needs, objections, competitor mentions, commitments, follow-ups, and open questions be defined?
- How will direct source facts be distinguished from summaries and inferences?
- What evidence span is necessary to support each extracted item?
- Which categories need separate precision, recall, and reviewer-quality evaluation?
- How should stale, incomplete, noisy, contradictory, or malformed source material be handled?

## Human review and CRM enrichment

- Which roles may review, accept, correct, or reject suggested account context?
- What exactly must a salesperson confirm before a CRM update?
- Which CRM records and fields may be updated in the validated use cases?
- How should rejected suggestions and reviewer corrections be used in later evaluation?
- How can duplicate or incorrect CRM updates be detected and corrected?
- Which follow-up suggestions remain informational rather than executable actions?

## Language and channel coverage

- Which languages, accents, channels, and recording conditions should be supported first?
- What evidence is needed to evaluate speech recognition separately from speaker attribution and fact extraction?
- How should code-switching, domain vocabulary, noise, overlap, and incomplete recordings be evaluated?
- Which language or channel capabilities must not be implied before being tested?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Interactions without a valid, documented authorization basis for the intended use should not enter the product workflow.
2. Every extracted item should be traceable to the relevant source evidence and the applicable processing context.
3. Unknown or ambiguous speakers and account identities should remain unresolved for review rather than being guessed.
4. Direct source facts and inferred assertions should be distinguishable to the reviewer.
5. Proposed commitments, follow-ups, and CRM changes should require explicit human confirmation.
6. Customer and tenant boundaries should be protected, and retention/deletion expectations should be testable.
7. Extraction quality should be evaluated separately by fact category using human-reviewed reference examples.

## Evidence required before claims are made

Do not claim transcription quality, speaker-attribution accuracy, account-matching accuracy, extraction precision, time savings, follow-up effectiveness, churn prediction, privacy compliance, or production readiness without evidence appropriate to the exact claim and context.

Useful evidence may eventually include authorized representative interaction samples, human-adjudicated examples, account/contact ambiguity cases, evidence-span checks, reviewer outcomes, CRM update verification, deletion tests, and feedback from intended sales users. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. In particular, it does not choose source adapters, transcription or diarization providers, language models, extraction models, identity-resolution methods, event formats, schemas, databases, APIs, CRM vendors, deployment platforms, delivery forms, or release processes.

Those decisions should follow validated user needs, permitted data use, the CRM-enrichment boundary, and measurable evidence requirements rather than being inferred from this discovery note.
