# Architecture

## Architectural strategy

Start as a modular monolith with asynchronous workers and clear module boundaries.

Do not start with many microservices. The system should be designed so modules can be extracted later when lifecycle, load, or security justifies it.

## High-level runtime architecture

```txt
Browser / Mobile Web
  -> Next.js Web App
  -> API Gateway/BFF boundary
  -> Spring Boot API modular monolith
      -> Identity module
      -> Workspace module
      -> Drive module
      -> Media/OCR module
      -> Open Pages module
      -> Open Ecosystem Flows module
      -> Notifications module
      -> Search module
      -> Audit module
      -> Admin module
  -> Worker service(s)
      -> OCR worker
      -> Workflow runner
      -> Search indexer
      -> Notification worker
  -> Infrastructure
      -> PostgreSQL
      -> Redis
      -> RabbitMQ
      -> MinIO
      -> Meilisearch
      -> Optional Grafana observability stack
```

## Core layers

### 1. Presentation layer

- Public portfolio pages
- Authenticated workspace apps
- Admin/platform UI
- Developer/docs UI

Primary technology: Next.js + React + TypeScript.

### 2. API/application layer

- REST/JSON API for MVP
- Later GraphQL is possible but not necessary
- Application services coordinate use cases
- Domain events emitted after meaningful business changes

Primary technology: Spring Boot.

### 3. Domain/module layer

Bounded contexts:

- Identity & Access
- Workspaces
- Drive
- Media/OCR
- Open Pages
- Open Ecosystem Flows
- Notifications
- Search
- Audit
- Admin/System
- Integrations, later
- Plugins, later

### 4. Asynchronous execution layer

Used for:

- OCR processing
- workflow execution
- notification delivery
- search indexing
- backup jobs
- AI extraction/summarization jobs

Primary technology: RabbitMQ for MVP, with NATS JetStream as a possible later alternative.

### 5. Storage layer

- PostgreSQL for transactional data
- PostgreSQL JSONB for flexible workflow/page/form/theme/plugin structures
- MinIO/S3-compatible storage for files and generated assets
- Redis for cache, locks, rate limits, idempotency keys, temporary processing state
- Meilisearch for search/indexing

### 6. Observability layer

External stack, optional but recommended:

- Prometheus/Grafana for metrics and dashboards
- Loki for logs
- Tempo for traces, later
- OpenTelemetry Collector or Grafana Alloy for telemetry collection
- Alertmanager for alert routing

## Recommended deployment topology

### Local development

Docker Compose:

- web
- api
- worker
- postgres
- redis
- rabbitmq
- minio
- meilisearch
- optional observability profile

### Server/Kubernetes

Namespace separation:

```txt
open-ecosystem-os
open-ecosystem-data
open-ecosystem-observability
```

MVP workloads:

- web deployment
- api deployment
- worker deployment
- postgres statefulset or external managed DB
- redis stateful/deployment or external
- rabbitmq statefulset or operator later
- minio statefulset or external S3
- meilisearch deployment/statefulset
- ingress/gateway

## Paired devices (post-MVP)

[OpenEcosystemOS Remote](../product/ROADMAP.md#openecosystemos-remote) is
the proposed first consumer of shared device services. These services belong
in the platform so a file-sharing app can reuse a pairing without acquiring
keyboard or pointer access. This is a future design direction.

- **Platform** manages device identity, local discovery, pairing, encrypted
  sessions, capability grants and revocation. Discovery only finds peers.
  A familiar device name or shared network grants no access.
- **Remote** displays the selected peer, connection state and available
  controls. It maps gestures and buttons to specific actions.
- **Host agent** checks each action against the paired identity, requesting
  app and current grants before invoking a native OS operation. Keep the
  command set explicit and exclude arbitrary shell execution.

### Session lifecycle

1. The host offers a short-lived, single-use QR invitation. The owner
   confirms the peer and its requested capabilities on the host. Store the
   resulting identity binding separately from revocable permissions.
2. On reconnect, authenticate both peers and establish an encrypted local
   channel. Negotiate supported capabilities and show only granted controls.
   The initial design requires no public endpoint or cloud relay.
3. Keep input, media, clipboard read/write and file send/receive grants
   distinct. Transfer content directly between peers. Require receiver
   acceptance for files and keep clipboard content, keystrokes and file
   payloads out of logs.
4. Show the active session on the host and provide a local stop control.
   On disconnect, release held keys and buttons and discard pending input.
   Revocation ends access immediately and prevents automatic reconnection
   until the owner pairs the device again.

Before implementation, specify the pairing protocol, credential storage,
mobile platform limitations and interrupted-transfer behavior. Verify that
a media-only controller cannot type or read the clipboard, and that switching
targets never replays input on another computer.

## Extraction candidates

Do not extract immediately. Future service candidates:

1. Media/OCR service
2. Workflow runner service
3. Search indexer service
4. Notification service
5. Plugin sandbox/runtime
6. AI gateway/service

Extraction criteria:

- different scaling profile
- different failure isolation needs
- security boundary
- independent lifecycle
- independent team/ownership
- clear API/event contract

## Main architectural risks

### Scope explosion

Risk: too many apps before one vertical slice works.

Control: prioritize invoice automation journey.

### Distributed complexity too early

Risk: microservices before domain boundaries stabilize.

Control: modular monolith first.

### Event inconsistency

Risk: DB commits succeed but events fail to publish.

Control: introduce outbox pattern when workflows depend on reliable publication.

### Permissions inconsistency

Risk: each app invents permissions differently.

Control: define shared resource/action permission model early.

### UI drift

Risk: each app looks different.

Control: enforce DESIGN.md and shared UI package.
