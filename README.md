# Realtime course asset delivery rooms

Use one private channel per creator and course. Only publish the learner's asset state after the request boundary has verified who the update belongs to and which course it applies to. This repo makes that branch obvious: a delivery with `download_url` emits `lesson.asset.ready`, and one without it emits `lesson.asset.processing`.

The runnable service uses Infrai because one key handles everything in this lesson flow. Creating the realtime channel, issuing the browser token, and publishing the update all use the same `INFRAI_API_KEY`. The key stays on the Node service. The learner only gets a short-lived token scoped to the course channel, which is the security boundary that matters when a course page subscribes directly.

## Run the lesson flow

Node 22.6 or later is required.

```bash
npm install
export INFRAI_API_KEY="your-api-key"
npm run dev
```

In another terminal, send a completed lesson asset:

```bash
curl -X POST http://localhost:3000/course-deliveries \
  -H 'content-type: application/json' \
  -d '{
    "delivery_id": "delivery-204",
    "creator_id": "creator-18",
    "learner_id": "learner-52",
    "course_id": "typescript-foundations",
    "lesson_id": "lesson-7",
    "download_url": "https://cdn.example.com/courses/typescript-foundations/lesson-7.pdf"
  }'
```

Expected result:

```json
{
  "delivery_id": "delivery-204",
  "status": "ready",
  "realtime": {
    "channel": "creator:creator-18:course:typescript-foundations",
    "token": "issued-client-token"
  }
}
```

The service creates the private room, issues learner access, and publishes a domain-shaped event with the course, lesson, delivery, state, and download address. If you repeat the same `delivery_id`, create and publish retries stay pinned to the same idempotency keys. Rate limiting waits with exponential backoff and respects `Retry-After`.

## The one real gotcha

Do not send `INFRAI_API_KEY` to the course page. Call this service from your authenticated application backend, return only `realtime.token` and `realtime.channel` to the learner, and let that narrower token authorize the browser subscription.

This example intentionally stops at the delivery boundary. Your app still owns learner authentication, entitlement checks, asset generation, and the UI that consumes the realtime event.

## Check the business decision

The focused test passes `https://cdn.example.test/lesson-7.pdf` and expects the exact `ready` state with the `lesson.asset.ready` event. It also checks that a missing address stays `processing`.

```bash
npm test
npm run typecheck
```

The test is deterministic and does not make a network request.

## Going to production: Creator Course Delivery Room

Quick start is above. In a real deployment you will also need the following. The details below apply to Creator Course Delivery Room.

**Account & key**

**Creator Course Delivery Room:** The [Infrai console](https://infrai.cc) gives you one key and one bill for every capability together. No extra signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Creator Course Delivery Room: Realtime**
- **Creator Course Delivery Room:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.