---
title: "Week 8 Worklog"
date: 2026-11-06
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

In Week 8 (11/02/2026 to 11/06/2026), Backend 1 fixed the login session and Backend 2 prepared private hosting for the frontend on CloudFront. I followed both changes because they decide how the web app logs in and how it is served. I also posted my first blog in AWS Study Group VN.

**Office location:** Bitexco Financial Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City.

### Week 8 Objectives:

* Understand the JWT session fix and what it changes for the frontend.
* Review the CloudFront and S3 setup that Backend 2 prepared and compare it with my Week 6 notes.
* Know which deployment steps for the frontend are still missing.
* Publish Blog 1.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 3 | - Worked at the office <br> - Read the Backend 1 report on the JWT session regression and the new test coverage <br> - Checked how the frontend reacts when a session expires: an API call returns 401 and the user should go back to the login page | 11/03/2026 | 11/03/2026 | [JWT session fix report](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/docs/report/seal-be1-jwt-session-regression-fix-2026-11-03.md), [Backend commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3eda1fb) |
| 4 | - Published **Blog 1: Upload to S3 with presigned URLs** in AWS Study Group VN <br> - The topic came from the project, since avatars and files are uploaded from the web app | 11/04/2026 | 11/04/2026 | [Blog 1]({{< relref "3-BlogsPosted/3.1-Blog1" >}}), [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| 5 | - Reviewed the frontend hosting setup from Backend 2: private bucket with OAC, SPA fallback of 403 and 404 to `index.html`, `index.html` uploaded with no-cache, hashed assets cached as immutable, invalidation of `/` and `/index.html` after a release <br> - Matched it with what I researched in Week 6 | 11/05/2026 | 11/05/2026 | [CloudFront hosting commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/0d2f53b), [infra/cloudfront README](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/infra/cloudfront/README.md), [Restrict access to an S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| 6 | - Read the Issue #14 status report: HTTPS for frontend and API, CORS and CSRF were checked by the operator <br> - Noted the gap for the frontend: the workflow only keeps the build as an artifact and does not yet upload it to S3 or invalidate CloudFront | 11/06/2026 | 11/06/2026 | [Issue #14 status](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/docs/report/issue-14-execution-status-2026-11-05.md), [Invalidating files](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html) |

### Week 8 Achievements:

* Understood the session fix and how the frontend should handle an expired login.
* Confirmed that the CloudFront setup follows the same choices as my Week 6 research (OAC, SPA fallback, cache rules), so the frontend build does not need special changes to be hosted there.
* Found the missing step for the frontend release: upload the build to S3 and invalidate the cache.
* Published Blog 1 on 11/04/2026.
* Worked at the office on 11/03.

### Lessons Learned:

* `index.html` and the hashed asset files need different cache rules. If `index.html` is cached for a long time, users keep loading an old version even after a new release.
* A green CI run that only builds the frontend does not mean the new version is live. The upload and invalidation are separate steps.

<!-- [TO CONFIRM: check days 3, 5 and 6, then remove this line.] -->
