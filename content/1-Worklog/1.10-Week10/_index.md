---
title: "Week 10 Worklog"
date: 2026-11-20
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

In Week 10 (11/16/2026 to 11/20/2026), I worked on the dashboards that each role sees after logging in (Admin, Coordinator, Judge, Mentor, Participant). The AI worker also moved to an AWS Lambda handler this week, which confirmed that AI judging is asynchronous and the UI has to follow the job status. I posted my second blog on 11/19.

**Office location:** Bitexco Financial Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City.

### Week 10 Objectives:

* Understand how the Lambda AI worker affects the AI judging screen.
* Give the role dashboards a shared layout and shared components instead of five different styles.
* Show the current phase of an event in a consistent way on every dashboard.
* Make the dashboard navigation usable on mobile.
* Publish Blog 2.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Read the AI worker update: a Lambda handler that reads messages in the `fcaj.ai.message.v1` format from SQS <br> - Confirmed that the UI must create a job, then poll its status until it succeeds or fails, because the result is not returned in the same request | 11/16/2026 | 11/16/2026 | [AI worker Lambda commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/c2646a2), [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| 3 | - Worked at the office <br> - Created shared dashboard components (cards, stat blocks, section headers) and moved the Admin and Coordinator dashboards to them | 11/17/2026 | 11/17/2026 | [DashboardUI.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/dashboard/components/DashboardUI.tsx) |
| 4 | - Wrote an `eventPhase` helper that shows one phase banner per event status (Draft, Open, Setup, In progress, Completed, Cancelled) and uses the dates only as extra context <br> - Added unit tests for the phase rules | 11/18/2026 | 11/18/2026 | [eventPhase.ts](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/dashboard/components/eventPhase.ts), [Vitest](https://vitest.dev/guide/) |
| 5 | - Published **Blog 2: Incomplete multipart uploads on S3** in AWS Study Group VN <br> - Added a `useMediaQuery` hook and made the dashboard navigation responsive on small screens | 11/19/2026 | 11/19/2026 | [Blog 2]({{< relref "3-BlogsPosted/3.2-Blog2" >}}), [useMediaQuery.ts](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/shared/hooks/useMediaQuery.ts), [MDN matchMedia](https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia) |
| 6 | - Moved the Judge and Mentor dashboards and the participant screens (no team, existing team, invitations, event detail) to the new style <br> - Ran the frontend tests | 11/20/2026 | 11/20/2026 | [JudgeDashboard.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/dashboard/dashboards/JudgeDashboard.tsx) |

### Week 10 Achievements:

* Understood the asynchronous AI flow on Lambda and what it means for the AI judging screen.
* All role dashboards share one layout and one set of components on my branch.
* The event phase comes from the event status in one tested helper, so a card can no longer show "Registration open" while the contest is running.
* The navigation works on mobile screens.
* Published Blog 2 on 11/19/2026 and worked at the office on 11/17.

### Lessons Learned:

* Putting the phase logic in one tested helper was easier than fixing the same date check in five components.
* Shared components make a redesign faster, but every screen that uses them has to be checked again after a change.

<!-- [TO CONFIRM: the dashboard work was committed on 11/25, so check the days, and confirm the Blog 2 date (11/19), then remove this line.] -->
