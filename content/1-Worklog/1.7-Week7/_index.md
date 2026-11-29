---
title: "Week 7 Worklog"
date: 2026-10-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

Internship Week 7 (10/26/2026 to 10/31/2026) is Week 2 of the FCAJ Hackathon System project. The team moved from the proposal to implementation, and my frontend task for this phase was written in [Issue #12](https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/12). Most of my time went into reading what Backend 1 had prepared for AI jobs so the UI could follow the same states.

**Office location:** Bitexco Financial Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City.

### Week 7 Objectives:

* Break Issue #12 into smaller frontend tasks: AI job UI, API integration with mock data, hosting on S3 + CloudFront.
* Understand the AI job API and the job states that Backend 1 built in the local mock.
* Read the AI job contract to know what a success result and a failure look like.
* Attend the office and the FCAJ Community Day.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Received [Issue #12](https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/12) from the lead <br> - Split it into three parts: UI to create a job and show its status and result, integration with Backend 1 (mock data while the API is not ready), deployment to S3 + CloudFront together with Backend 2 | 10/26/2026 | 10/26/2026 | [Issue #12](https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/12), [Issue #11 (Lead)](https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/11) |
| 3 | - Worked at the office <br> - Read the Backend 1 report on the local AI job mock: three routes (create a job, get its status, get its result) and the status flow `PENDING_DISPATCH` → `QUEUED` → `SUCCEEDED` or `FAILED` <br> - Mapped these backend states to the four UI states noted in Week 6 (waiting, processing, succeeded, failed) | 10/27/2026 | 10/27/2026 | [Local mock job report](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/docs/report/local-mock-job-completion-2026-10-27.md) |
| 4 | - Worked at the office <br> - Pulled the Backend 1 handoff commit (backend moved to `fcaj-api`, durable AI jobs and a mock worker) and checked that the frontend still builds and its tests pass <br> - Noted that the job routes require login and a CSRF token, so the frontend has to send the session cookie and the token with each request | 10/28/2026 | 10/28/2026 | [Backend handoff commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/bab44e5), [Vitest](https://vitest.dev/guide/) |
| 5 | - Read the `ai-job-v1` contract and its examples (`job.json`, `success.json`, `failure.json`) <br> - Listed the fields the result view needs (score per criterion, comments) and the error codes that need a readable message | 10/29/2026 | 10/29/2026 | [AI job contract v1](https://github.com/nhatnhm1405/fcaj-hackathon-system/tree/main/docs/contracts/ai-job-v1) |
| 6 | - Sketched the AI judging panel with mock data for the four states <br> - Wrote down open questions for Backend 1: how often the UI should poll the status, and what to show when the worker is offline and the job stays pending | 10/30/2026 | 10/30/2026 | [Issue #12](https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/12), [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 7 | - Attended AWS First Cloud AI Journey Community Day 2026 at Bitexco | 10/31/2026 | 10/31/2026 | [Event 3]({{< relref "4-EventParticipated/4.3-Event3" >}}) |

### Week 7 Achievements:

* Turned Issue #12 into a frontend task list with a clear order: UI with mock data first, then the real API, then hosting.
* Understood the AI job routes and status flow, and matched each backend status with a UI state.
* Knew which result fields and error codes the UI must handle, based on the shared contract.
* Confirmed the frontend still builds after the Backend 1 handoff, and noted the login and CSRF requirement for job requests.
* Worked at the office on 10/27 and 10/28 and attended Community Day on 10/31.

### Lessons Learned:

* A UI state should come from the backend state, not from what looks nice. Reading the status flow first saved me from inventing states that the API never returns.
* A job that waits in `PENDING_DISPATCH` is a normal case when the worker is off, so the UI needs a clear waiting message instead of an endless spinner.

<!-- [TO CONFIRM: check days 5 and 6 against what you really did, add a link to your sketch or notes if you have one, then remove this line.] -->
