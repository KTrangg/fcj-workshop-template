---
title: "AWS First Cloud AI Journey Community Day 2026"
date: 2026-10-31
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

### Event information

- **Date:** October 31, 2026 (Saturday)
- **Time:** 09:00 a.m. to 12:00 p.m. (UTC+7)
- **Location:** 26th floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
- **Role:** Attendee

### Event objectives

- Bring FCAJ interns, students and people working in the industry together in one morning of talks.
- Share real experience from companies (CloudThinker, STYL Solutions, NAB) and from FCAJ members.
- Give newcomers a starting point for learning AWS.

![Poster of AWS First Cloud AI Journey Community Day 2026.](/images/4-EventParticipated/4.3-Event3/poster.png)

### Speakers

| Speaker | Organization | Topic |
| --- | --- | --- |
| Tran Minh Tuan | FCAJ | New to AWS? Where should you start? |
| Henry Duc Bui | CloudThinker | Lessons learned from building software factories |
| Khang Duong | FCAJ | An online card game on AWS and her FCAJ journey |
| Thinh Nguyen | STYL Solutions | AWS Lambda Web Functions: rethinking serverless web architecture |
| Luong Cam Dao | FCAJ | Content generation flow with an AI service and Amazon Bedrock |
| Hung Tran | NAB | Kubernetes engineering and open source contributions |

### Key highlights

#### 1. Where to start with AWS

The opening session pointed to three places to learn: AWS Study Group for community labs, AWS Skill Builder for courses, and AWS Builder Center for content from other builders. It was a good reminder that the labs I did in Weeks 1 to 4 came from the first one.

#### 2. A software factory with AI agents

Henry Duc Bui showed how his team runs AI agents as a full development workflow. A central control folder holds notes, skills and guides so every agent session starts from the same context. A shared test cache lets sessions reuse results when the code did not change. His four rules were the part I remember most: start with one repeatable task, agree on the approach before building, keep each change small, and turn every failure into a rule.

#### 3. Serverless for a small web product

Khang Duong built an online card game on AWS and explained why serverless fits a side project: less server work, automatic scaling and paying only for usage. She also said clearly that the code and the IAM setup are still the builder's job. Thinh Nguyen then looked at AWS Lambda for whole web applications, not only for small functions.

#### 4. Synchronous AI calls

The slide from Luong Cam Dao showed a user waiting while an API calls an AI service on Amazon Bedrock. This was interesting to me because our project chose the opposite: AI judging runs as a background job, and the UI shows the job status instead of keeping the user waiting on one request.

#### 5. Getting into open source

Hung Tran from NAB shared his path as a Kubernetes engineer and his contributions to AWS CDK. His advice was practical: look for issues labeled "good first issue" or "ready to implement", or take a batch refactoring task that already has a clear pattern.

### Reflection

The software factory talk was the most useful one for me. Our project also has an AI part, and his rule of keeping each change small is exactly what I did not do in Week 11, when my dashboard PR grew to dozens of files. The session about synchronous AI calls also helped me explain to myself why our AI flow goes through a queue.

![Check-in photo with my team at Community Day 2026, I am on the right.](/images/4-EventParticipated/4.3-Event3/group-check-in.jpg)

![My Luma registration for FCAJ Community Day, marked as attended.](/images/4-EventParticipated/4.3-Event3/luma-attended.jpg)

*My registration on Luma for FCAJ Community Day, with the status "attended".*
