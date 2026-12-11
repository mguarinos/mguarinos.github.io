---
layout: post
title: "Why Roomie is a monolith, not microservices"
date: 2026-12-11
categories: [architecture, backend, kubernetes]
tags: [monolith, modular-monolith, ai-agents, microservices, kubernetes, startups, bullmq, redis, postgresql, architecture]
image: /assets/images/monolith/header.svg
toc: true
description: "Why Roomie runs as one backend: what microservices cost the startups I worked at, when a separate service is worth it, and when I would use Kubernetes."
---

I've worked with microservices at a few startups. When I started building Roomie, I chose a monolith. This post explains why, and how it works.

---

## What Roomie is

[Roomie](https://roomie.wtf) is a shared-housing platform. People find rooms and flatmates, flats organise their shared life, including who paid for what, and agencies list apartments through a paid portal. I'm building it solo: a mobile app in five languages, an admin console, the agency portal, a website and one API behind them all. It's in pre-launch beta.

---

## What I saw at startups

We had more services than engineers. Deploys were painful, because releases had to go out in a particular order, which we handled with Argo CD sync waves. A single feature could touch multiple repositories, each with its own pull request and pipeline.

It was hard to tell how the services depended on each other, and which version of one went with which version of another.

Services failed, and debugging meant following one request through several of them. They all sent alerts, so many that people stopped reading them.

Each service also adds replicas, pipelines and dashboards to the infrastructure bill, and coordination: someone has to manage who changes what, and in which order.

Large companies accept these costs so that many teams can release without waiting for each other. A startup with a few engineers pays them and gets little back.

The underlying mistake was optimising before having customers. Early on, the product keeps changing, so service boundaries are guesses. Moving a boundary inside a monolith is a refactor. Moving it between services means migrating data and APIs.

I suspect CVs play a part too. A distributed system is more attractive to put in a portfolio than one Node app and a database.

---

## What Roomie does instead

One backend codebase, one build, started as two kinds of process:

- **`roomie-api`** serves HTTP and WebSockets, with several instances in PM2 cluster mode.
- **`roomie-worker`** runs the queues and scheduled sweeps: media processing, notifications, retention, digests.

<figure>
  <picture style="display:block">
    <source media="(max-width: 640px)" srcset="/assets/images/monolith/diagram-roomie-mobile.svg">
    <img src="/assets/images/monolith/diagram-roomie.svg" alt="Roomie's backend: the apps call an API process; the API and a worker process come from the same codebase and share PostgreSQL and Redis; the worker calls a separate Python moderation service.">
  </picture>
  <figcaption>One codebase runs as two processes. Photo moderation is a separate Python service.</figcaption>
</figure>

Because the worker is a separate process, processing a video doesn't block API requests. The code, types and deploy are still shared.

The downside is that a crash bug or a bad release can affect every feature at once. Running several API processes means one crashing doesn't stop the others, but they all run the same code, so a bug that is hit often enough will take down each of them.

You don't necessarily need Kafka or RabbitMQ for background work. PostgreSQL can act as a queue using `SELECT … FOR UPDATE SKIP LOCKED`. For retries, backoff and delayed jobs, Roomie uses [BullMQ](https://docs.bullmq.io/), since it already runs Redis.

---

## When a separate service is worth it

Roomie has one: photo moderation, written in Python. The backend is TypeScript, the models need much more memory and CPU than the API, and their dependencies have strict version pins. The interface is small (send an image, get a result), and if the service is down the upload waits for human review.

| Split it out when | Keep it in when |
|---|---|
| It needs another language or special hardware | The only argument is that it's a different domain |
| Its load is very different from the rest | You only expect it to need scaling one day |
| A separate team is blocked by shared releases | The same people work on both sides |
| It needs a strict failure or security boundary | Both sides need the same database transaction |

Clear boundaries, and slow work behind a queue, make it much easier to extract a service later.

---

## The middle ground: a modular monolith

A modular monolith is still one application and one deploy, but it is divided into modules by domain. Each module owns its tables and exposes a small interface, and the others can't reach past it. You get clear ownership and boundaries without network calls between them, and a module that later needs to become a service already has its edges.

<figure>
  <picture style="display:block">
    <source media="(max-width: 640px)" srcset="/assets/images/monolith/diagram-modular-mobile.svg">
    <img src="/assets/images/monolith/diagram-modular.svg" alt="A modular monolith: search, chat, expenses and billing modules in one deploy, each with a public interface and each owning its own tables in one database.">
  </picture>
  <figcaption>An example layout. Each module is used through its interface and is the only one that touches its tables.</figcaption>
</figure>

The boundaries only hold if something enforces them, such as lint rules on imports or a separate database schema per module. Roomie isn't strictly there: its code is organised in layers (routes, services, database), and services can import each other. It's the direction I would take before splitting anything out.

---

## Tokens count too

I build Roomie with AI coding agents, sometimes [several in parallel with git worktrees]({% post_url 2026-05-03-worktrees-with-ai-tools %}). An agent has to read code before changing it. When a feature crosses services, it also needs the other repositories and their API contracts in its context, which means more tokens per change.

---

## And Kubernetes?

Splitting a service out doesn't mean you need a cluster. Often an ECS service on AWS, or Docker Compose on a few VPS or physical servers, is enough. ECS gives you health checks, rolling deploys and autoscaling with no control plane to upgrade. Compose gives you less, but there is very little to operate.

Kubernetes and microservices are separate decisions, and a monolith runs fine on Kubernetes. Roomie doesn't use it because a few servers, Terraform and PM2 are enough today, and a cluster is one more system to upgrade, secure and pay for.

I would use it for:

- Scheduled work, with `CronJob`.
- Batch jobs and queue consumers that need to scale, with `Job` and [KEDA](https://keda.sh/), which can scale workers on queue length and down to zero.
- ML pipelines, with Argo Workflows or Kubeflow, MLflow for tracking experiments and models, and GPU nodes that only run while needed.
- Several teams sharing a platform, with namespaces, RBAC and GitOps.

---

## How it works at runtime

### How the sockets connect

The mobile app and the agency portal open a WebSocket to the same API that serves HTTP. In the cluster setup the connection goes through Cloudflare, a load balancer and nginx before it reaches one of the API processes.

The token is checked during the handshake, and the socket then joins a room named after the user, `user:<id>`. Opening a chat also joins a room for that conversation, after a membership check, which is used for things like typing indicators. Messages themselves are sent over ordinary HTTP. The socket is how the other side hears about them.

### With several replicas

Each API process only knows about its own sockets. If Ana's request lands on one and Ben is connected to another, something has to carry the event across. That is the Socket.IO Redis adapter: an emit to `user:ben` is published to Redis, the other processes receive it, and the one holding Ben's socket delivers it.

<figure>
  <picture style="display:block">
    <source media="(max-width: 640px)" srcset="/assets/images/monolith/diagram-sockets-mobile.svg">
    <img src="/assets/images/monolith/diagram-sockets.svg" alt="Ana sends a message over HTTP to API instance 1, which saves it in PostgreSQL and publishes an event to Redis. API instance 2 receives it and pushes it down Ben's WebSocket.">
  </picture>
  <figcaption>A message between two users connected to different API processes.</figcaption>
</figure>

The worker has no sockets at all, so it publishes through Redis with the Socket.IO emitter and the API processes deliver.

Redis pub/sub doesn't store anything, so an event sent while someone is disconnected is gone. The message isn't, because it was saved in PostgreSQL first. For people who aren't reading the conversation, a push notification is queued as well.

Because the clients connect with WebSocket only, with no long-polling fallback, the load balancer doesn't need sticky sessions. The other shared state also lives outside the processes: presence and rate limits are in Redis, and scheduled sweeps take a Redis lock so two replicas don't run the same one. The thing to watch is database connections, since every process opens its own pool.

### Webhooks: Stripe

Any API process can receive a webhook.

<figure>
  <picture style="display:block">
    <source media="(max-width: 640px)" srcset="/assets/images/monolith/diagram-stripe-mobile.svg">
    <img src="/assets/images/monolith/diagram-stripe.svg" alt="Stripe sends a signed event to any API instance, which verifies it, claims the event id in PostgreSQL, fetches the current state from Stripe, updates the database and marks the event done.">
  </picture>
  <figcaption>What happens to one Stripe event.</figcaption>
</figure>

The route reads the raw body, because the signature is computed over the exact bytes, so it is mounted before the JSON parser. Events can arrive out of order, so for subscriptions the handler asks Stripe for the current state instead of trusting the payload.

Stripe can also send the same event twice. Before doing anything, the handler inserts the event id into `stripe_events`, and a duplicate is skipped. A successful run marks it as processed. A failed one deletes the claim and returns an error, so Stripe's retry gets through. A claim left unfinished for two minutes, for example because the process died, can be taken over.

### Idempotency and deduplication

Phones retry on bad connections and queues retry failed jobs. So the same work will sometimes arrive twice, and it has to have the effect of arriving once.

#### Chat messages

The mobile app gives each message a UUID before sending it and keeps it in an outbox until the server confirms. A retry carries the same id. The server looks it up first and, if the message is already there, returns it without sending notifications again. A unique index catches two retries that arrive at the same moment:

```sql
CREATE UNIQUE INDEX messages_sender_client_id_unique
  ON messages (sender_user_id, client_id)
  WHERE client_id IS NOT NULL;
```

#### Background jobs

BullMQ retries failed jobs, so each handler has to be safe to run again:

- A media job uses the media id as its job id, and the worker skips files that are already processed.
- The unread-message email has one job per recipient, conversation and hour, so a burst of messages doesn't become a burst of emails.
- Search alerts remember in Redis who has already been notified, so a retry carries on with the rest.

#### Pushes and scheduled sweeps

Both use a Redis `SET NX` key with an expiry: the first caller gets it and the others do nothing. For pushes that groups a flurry of events into one. For sweeps it stops two replicas running the same one. If Redis is unreachable the sweep runs anyway, so sweeps are written to be repeatable.

---

## How the code is laid out

The application is a monorepo with npm workspaces. A monorepo and a monolith are different things: the repository holds several applications, and `backend/` is the monolith they all talk to.

```text
roomie-app/
├─ backend/        API and worker
├─ mobile/         Expo app
├─ admin/          admin console
├─ agency/         agency portal
├─ web/            website
├─ shared/         types, schemas
├─ web-ui/         shared web UI
├─ infrastructure/ local dev stack
├─ scripts/        build and deploy
└─ docs/           how it all runs
```

The mobile app doesn't have to be here. It could easily live in its own repository, written with Kotlin Multiplatform or something else, because it only talks to the backend over HTTP and WebSockets. It would stop importing `shared/` directly, so the API's OpenAPI description would become the contract. The backend would still be a monolith.

### Inside the backend

```text
backend/src/
├─ routes/     HTTP, validation
├─ services/   business logic
├─ db/         schema, queries
├─ workers/    queues, sweeps
├─ middleware/ auth, limits, errors
└─ lib/        Redis, logs, metrics
```

Routes stay thin: they authenticate, validate the input and call a service. Services hold the business logic and use `db` and `lib`. Workers call the same services, and a service never imports a route. The API and the worker are the same build, and an environment variable (`PROCESS_ROLE`) decides which one a process runs as.

The cloud infrastructure is in a separate repository, written in Terraform.

---

Roomie is still in pre-launch, so this design hasn't been tested by heavy traffic. If one part starts to need its own language, hardware, scaling or team, I'll split that part out.
