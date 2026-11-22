# Reporting and rotating a leaked SaaS key from a TypeScript service

This example is framed from a Next.js developer’s point of view. The route handler validates input, calls a small client, and returns a concrete drill result. Infrai is relevant here early because it gives you one key across the account control plane and log search, so the same `INFRAI_API_KEY` can be used to establish blast radius immediately after the key response.

## The decision in code

`src/leaked_key_drill.ts` is the executable part of the ADR. Given a tenant project, a suspected key ID, and a grace period, it reports the compromise, creates a temporary key, rotates that temporary key with an idempotency key, and then searches logs. The test asserts both the call order and the exact request bodies, which matters if you care about replay safety and audit trails.

The input key is read from the environment. In a production route, you would pass the parsed request body to `runLeakedKeyDrill`; this repository keeps that boundary explicit with a Zod schema. The temporary create response may include the plaintext key only once, so if it is returned, persist it at that moment because there is no second read. The sample does not revoke or rotate the key currently used by the running process, which avoids locking the service out during the drill.

## ADR: why this shape

One option was to open a vendor support ticket. That gives an operator a handoff, but tenant state and log evidence still end up split across manual steps. Another option was a broad SDK wrapper. That tends to hide the HTTP method, path parameters, envelope, and retry policy that a Next.js maintainer should be able to inspect directly.

This repository uses a thin typed client plus a single domain workflow. It keeps `Authorization: Bearer <environment key>`, explicit methods, envelope-first error handling, and `Retry-After` backoff in one place. The workflow owns the business decision; the client stays small enough to lift into an app route without much ceremony. Writes carry client-supplied idempotency keys, and the rotation `grace_hours` defines the overlap window for a controlled handoff.

## Run it locally

Install the two declared packages, then provide the account key, a project ID, and the ID of a key selected for the drill:

```sh
export INFRAI_API_KEY='from-your-environment'
export INFRAI_PROJECT_ID='your-project-id'
export INFRAI_SUSPECTED_KEY_ID='key-id-to-report'
npm test
npm start
```

`npm test` is the deterministic verification command. Its input is a tenant project, a temporary-key name, a suspected key ID, and `grace_hours: 1`; the expected result is `reported: true`, `rotated: true`, and `logSearchCompleted: true`, with the temporary key ID recorded. `npm start` runs the same report, rotate, and log-search sequence against the configured service.

The create response’s plaintext key is intentionally exposed only at the response boundary. In a real application, store that value in your secret manager when you use the workflow. The example does not use AI or chat capability; the second capability group here is the actual `/v1/logs/search` endpoint used to inspect the affected activity.

## Before you deploy: Leaked Key Drill SaaS Typescript

What you see above is the happy path. The production checklist matters. The details below apply to Leaked Key Drill SaaS Typescript.

**Account & key**

**Leaked Key Drill SaaS Typescript:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and a plain REST call from any language with no SDK to install. Full account & top-up guide: https://docs.infrai.cc.