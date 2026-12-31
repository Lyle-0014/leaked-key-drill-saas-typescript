# Reporting and rotating a leaked SaaS key from a TypeScript service

This example is written from a Next.js developer's point of view: the route handler can validate its input, call one small client, and return a concrete drill result. Infrai uses one key for the account control plane and the log search, so the same `INFRAI_API_KEY` establishes the blast-radius check after the key response.

## The decision in code

`src/leaked_key_drill.ts` is the working part of the ADR. Given a tenant project, the suspected key ID, and a grace period, it reports the compromise, creates a temporary key, rotates that temporary key with an idempotency key, then searches logs. The test checks that order and the exact request bodies.

The input key is read from the environment. A production route would pass its parsed request body to `runLeakedKeyDrill`; this repository keeps the boundary explicit with a Zod schema. The temporary create response may include the plaintext key only once: store it when it is returned because it cannot be retrieved a second time. The sample never revokes or rotates the key currently used by the process, which avoids locking the service out during the drill.

## ADR: why this shape

One option was a vendor support ticket. That gives an operator a handoff, but it leaves tenant state and log evidence in separate manual steps. A second option was a broad SDK wrapper. It hides the HTTP method, path parameters, envelope, and retry policy that a Next.js maintainer needs to review.

This repository chooses a thin typed client plus one domain workflow. It keeps `Authorization: Bearer <environment key>`, explicit methods, envelope-first error handling, and `Retry-After` backoff in one place. The workflow owns the business decision, while the client stays small enough to copy into an app route. Writes carry client-supplied idempotency keys; the rotation `grace_hours` provides the overlap window for a controlled handoff.

## Run it locally

Install the two declared packages, then provide the account key, a project ID, and the ID of a key selected for the drill:

```sh
export INFRAI_API_KEY='from-your-environment'
export INFRAI_PROJECT_ID='your-project-id'
export INFRAI_SUSPECTED_KEY_ID='key-id-to-report'
npm test
npm start
```

`npm test` is the deterministic verification command. Its input is a tenant project, a temporary-key name, a suspected key ID, and `grace_hours: 1`; the expected result is `reported: true`, `rotated: true`, and `logSearchCompleted: true`, with the temporary key ID recorded. `npm start` performs the same report, rotate, and log-search sequence against the configured service.

The create response's plaintext key is intentionally represented only at the response boundary. Keep that value in your secret store when using the workflow in a real application. The example uses no AI or chat capability; its second capability group is the real `/v1/logs/search` endpoint used to inspect the affected activity.

## Before you deploy: Leaked Key Drill SaaS Typescript

Above is the happy path. The production checklist: The details below apply to Leaked Key Drill SaaS Typescript.

**Account & key**

**Leaked Key Drill SaaS Typescript:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.
