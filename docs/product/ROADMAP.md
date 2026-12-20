# Roadmap

**Current milestone plan — 2026-10-18.** This reorganizes the original
phase catalog below. Proposed acceptance contracts live in
[MVP milestones](../superpowers/specs/2026-10-18-mvp-milestones-design.md),
and evidence-backed state is tracked in the
[implementation inventory](../superpowers/reviews/2026-10-18-mvp-implementation-inventory.md).
The milestone and Drive/Trash specs are approved; other capability
specs still require review before implementation plans.

## MVP Core: personal, usable and private

| Sequence                      | Outcome                                                                              | Baseline / next boundary                                                            |
| ----------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| 1. Drive lifecycle            | File read/preview/download; nested folders, rename/move, ZIP trees and 30-day Trash  | Upload/list/metadata exist; folders, file delivery, Trash and restore missing       |
| 2. Document search foundation | Filename indexed after upload; OCR text indexed after processing                     | Search API/worker exist; these two independent source indexes missing               |
| 3. Reusable OCR               | Local PDFs/images with visible text/provenance and statuses                          | Real OCR exists; needs Drive-first OCR-only action and E2E verification             |
| 4. Invoice review             | Built-in extraction, editable draft, explicit confirmation, approved-field indexing  | Heuristic extractor exists; review/confirm missing and current index gate incorrect |
| 5. Image-to-PDF               | Reorder selected images, generate and store one encrypted PDF                        | No implemented assembly workflow                                                    |
| 6. Core acceptance            | Repeatable private Compose user journeys, durable data, privacy and regression tests | Infra/CI foundation exists; Core E2E and deletion-race proofs missing               |

Sequence is a suggested dependency order, **not an implementation
authorization**. Create a focused plan for each approved modular spec.
Core does not require a public demo, Open Pages, advanced PDF editor or
user-authored automation builder.

## MVP Complete: distribution and public demo

1. Replace seeded development headers with real authentication/session
   security; add real users, invitations/onboarding and hardened permissions.
2. Provide reproducible installation, configuration, upgrades and
   backup/restore with a demonstrated recovery test.
3. Deploy a publicly accessible **isolated, disposable demo** with fake
   documents and resource controls; expose no real private workspace.
4. Publish accurate public product/docs and self-hosting instructions,
   operational status and a release-quality security/E2E validation path.

These workstreams require their own SDD specs before implementation. MVP
Complete does **not** implicitly include every app from the older phase
catalog.

## Post-MVP product expansion

- Open Pages and collaboration-lite knowledge documents.
- Advanced PDF editing beyond Core's image-to-PDF generation.
- Open Ledger's personal/household finance tracker.
- Rich visual workflow builder, integrations, AI assistant, developer/SDK
  features, marketplace, media apps, community and other later modules.
- [OpenEcosystemOS Remote](#openecosystemos-remote) for controlling a paired
  computer and moving content between devices.
- Independently opt-in, server-hosted local AI capability plugins (detailed
  below).

### OpenEcosystemOS Remote

Remote is an optional post-MVP app. Its first use case is controlling a
Windows computer from an Android phone on the same local network. Neither
Remote nor the [shared device services](../architecture/ARCHITECTURE.md#paired-devices-post-mvp)
are prerequisites for MVP Core or MVP Complete.

**First release.** Install the Windows agent, pair the phone once using a QR
code and confirm the requested permissions on the computer. On subsequent
visits, select the computer by name without scanning another code. Keep the
active target visible while controlling it.

| Action                      | Expected behavior                                                                |
| --------------------------- | -------------------------------------------------------------------------------- |
| Use the phone as a touchpad | Move the pointer, click, drag and scroll.                                        |
| Type on the computer        | Enter text and use shortcuts in the focused application.                         |
| Copy and paste              | Send selected clipboard text in either direction on demand.                      |
| Transfer files              | Send from either device, review the offer and accept or decline on the receiver. |
| Control audio and playback  | Adjust volume, mute, play, pause and skip tracks.                                |

For example, someone watching a film can pause it from the sofa, type a
search and resume playback. Someone working at a desk can send a photo to
the computer and copy a link back to the phone without repeating pairing.

**Later releases.** Add tablet layouts, Wear OS shortcuts, iOS controllers
and Linux/macOS agents. Offer presentation controls, application launch,
system actions, audio output selection and application-specific layouts.
Let users customize controls, compose macros and install community
integrations within the permissions they grant.

Evaluate automatic clipboard sync, screen viewing, full remote desktop and
internet access separately. Each expands what a paired device can see or
do and needs its own opt-in and design review.

### Future initiative: self-hosted AI capability plugins

**Scope: post-MVP only.** This initiative is **not part of MVP Core or MVP
Complete**, and must not expand the existing Core OCR acceptance contract.
The [runonweb.ai project](https://github.com/midudev/runonweb.ai) is
inspiration for useful standalone capabilities, **not** a dependency, fork,
browser-inference runtime, or implementation to copy. Build the OpenEcosystemOS
plugins and their server-side integrations from scratch.

**Product model**

- Each capability is a separate plugin that each user can explicitly enable
  or disable. A disabled plugin must not process that user's content.
- Models and inference run on the self-hosted instance's server-side CPU/GPU,
  not in the browser. The instance administrator controls which model weights,
  runtimes and plugins are installed, updated, licensed and made available;
  user opt-in does not automatically install arbitrary models.
- Keep the existing Tesseract OCR path as the dependable baseline. Offer a
  separately enabled neural/local-model OCR option with explicit engine
  selection, provenance, comparative quality/latency testing and safe fallback
  to Tesseract when the optional engine is unavailable.

**Initial plugin candidates (subject to model and license evaluation)**

1. **Scan:** neural OCR/document text recognition as an alternative to
   Tesseract, reusing Drive/Media's authorized file and OCR result flows.
2. **Remover:** local image background removal, producing a new user-controlled
   file rather than silently overwriting the original.
3. **Scribe:** local speech-to-text transcription for user-selected audio,
   with reviewable output and explicit retention behavior.
4. Evaluate other standalone capabilities (for example translation,
   text-to-speech or image utilities) only after measuring demand, model
   quality, hardware cost and maintenance burden.

**Shared platform work before individual plugins**

- Define a versioned plugin manifest, capability/API contract, per-user
  enablement and scoped permissions; enforce source-file authorization and
  explicit user initiation or consent.
- Provide a shared server-side inference adapter/service with asynchronous
  jobs, bounded CPU/GPU scheduling, quotas, cancellation, timeouts, retries,
  sanitized status/events and operational metrics. Prefer isolated model
  workers so optional Python/model dependencies do not burden the Core API.
- Establish model download/version pinning, integrity and license checks,
  admin resource controls, privacy-preserving temporary storage and cleanup.
  No third-party inference or transmission of private content by default.
- Integrate results with existing Drive/Media workflows, preserving source
  provenance, review controls, access restrictions and audit-safe metadata.

**Suggested sequence:** approve a focused SDD design and plugin/security
contracts; deliver the shared inference foundation; pilot and benchmark neural
OCR against Tesseract on representative documents; then add Remover and Scribe
as independent plugins; expand the catalog only after operational validation.
Model choices, CPU/GPU requirements, packaging and release order remain
research/benchmark decisions, not commitments made by this roadmap entry.

---

## Historical phase catalog (superseded release boundaries)

The phases below remain a useful record of the original architecture and
product aspirations. Their "MVP" naming and ordering do **not** override
the current milestone scopes above, and a phase's presence does not mean
its deliverables were implemented.

## Phase 0 — Blueprint and repository foundation

Deliverables:

- monorepo created
- docs and decision files added
- DESIGN.md and AGENTS.md added
- Docker Compose scaffold
- Kubernetes scaffold
- initial CI skeleton

## Phase 1 — UI and backend foundations

Deliverables:

- Next.js app shell
- design tokens
- shared UI components
- dashboard page
- Spring Boot API skeleton
- PostgreSQL connection
- health/readiness endpoints
- initial auth placeholder
- Dockerized web/api/worker

## Phase 2 — Drive and object storage

Deliverables:

- file upload
- file metadata
- MinIO storage
- Drive file list
- file detail panel
- FileUploaded event
- audit record for upload

## Phase 3 — Media/OCR pipeline

Deliverables:

- OCR job entity
- queue-based worker
- job status lifecycle
- extracted text storage
- OcrCompleted/OcrFailed events
- Media/OCR UI
- search indexing of OCR text

## Phase 4 — Open Ecosystem Flows MVP

Deliverables:

- workflow definition model
- workflow versions
- manual trigger
- file-upload/OCR-completed trigger
- basic action nodes
- execution history
- retries
- dead-letter handling
- workflow run detail UI

## Phase 5 — Flagship invoice automation demo

Deliverables:

- seeded invoice PDF
- OCR processing
- AI/mock structured extraction
- workflow automation
- notification
- audit log
- search result
- case study page
- demo reset command

## Phase 6 — Open Pages MVP

Deliverables:

- nested pages
- block editor using existing editor framework
- comments-lite
- search indexing
- AI summary action
- page events

## Phase 7 — Security, permissions, and admin hardening

Deliverables:

- RBAC model
- resource permissions
- sharing modal logic
- security settings
- activity/audit log filtering
- backup/restore MVP

## Phase 8 — Kubernetes and observability

Deliverables:

- Kubernetes manifests or Helm chart
- dev and prod overlays
- Prometheus/Grafana/Loki profile
- metrics dashboards
- worker metrics
- alert rules

## Phase 9 — Extensibility

Deliverables:

- App management
- Event catalog
- API explorer
- Plugin developer portal
- Plugin review queue
- Marketplace MVP

## Phase 10 — Later apps

Candidates:

- music player
- video/Plex-like media app
- advanced analytics
- community forum
- billing/subscriptions for hosted/support plans

## Phase 11 — Open Ledger finance tracker

Open Ledger should be implemented after the core OCR, events, search, notifications, and workflow foundations are stable.

Deliverables:

- Open Ledger app shell and navigation
- dashboard with monthly income, expenses, net balance, savings rate, recent transactions, rules, receipt queue, and insights
- manual expense/income creation
- transactions table/list with filters and details panel
- receipt upload/scan review queue
- OCR/AI extraction draft for receipts
- budgets and rules page
- products and prices page with initial product alias support
- reports page with charts and AI summary placeholder
- settings page for household, categories, payment methods, OCR/AI, privacy, and localization
- finance events emitted for audit/search/notifications/workflows
- finance data export/delete flows

This phase should explicitly avoid bank integrations.
