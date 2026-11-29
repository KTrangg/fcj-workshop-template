---
title: "Week 11 Worklog"
date: 2026-11-28
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

Week 11 (11/23/2026 to 11/28/2026) was the integration week before the project deadline on 11/29. I pushed the frontend work from Weeks 9 and 10 in two pull requests, both merged by the lead: the FCAJ landing page and branding (PR #31), then the role dashboards, a demo phase selector for coordinators and a light theme (PR #33). The team AWS architecture diagram was approved by the admins on 11/27.

**Office location:** Bitexco Financial Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City.

### Week 11 Objectives:

* Clean up the landing page branch and get it merged into `develop`.
* Merge the dashboard refresh together with a way to show every event phase in the demo.
* Check the frontend again after the lead connected AI Assist to the AI job API.
* Understand the frontend part of the approved AWS v3 architecture.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Fixed two layout bugs before opening the PR: a duplicate logo on the desktop login page and a footer cut off on mobile <br> - Ran the tests and the build on the `feature/fe-fcaj-landing-mascot` branch | 11/23/2026 | 11/23/2026 | [LoginPage.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/auth/LoginPage.tsx) |
| 3 | - Pushed the landing page work (new layout, seal mascot, twinkling background, scroll arrows, seal logo and favicon, FCAJ footer, Our Team and About pages) <br> - PR #31 was merged into `develop` | 11/24/2026 | 11/24/2026 | [Landing page commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/e4351f3), [Merge PR #31](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/237d654) |
| 4 | - Worked at the office <br> - Pushed `feature/fe-dashboard-ui` with four commits: refreshed role dashboards and responsive navigation, demo seed data with lifecycle snapshots and contest problems, a **Demo phases** selector for coordinators, and a switchable light theme <br> - PR #33 was merged into `develop` | 11/25/2026 | 11/25/2026 | [Dashboards commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/4aa5774), [Demo seed commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/6d49576), [Demo phase selector commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/16baf71), [Light theme commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/4e77ebc), [Merge PR #33](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3760f17) |
| 5 | - The lead connected the AI Assist screen to the asynchronous AI job API and added demo waves from registration to awards <br> - Pulled `develop` and checked that my dashboards and the demo phase selector still worked with these changes before they reached `main` | 11/26/2026 | 11/26/2026 | [AI Assist through the job API](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/83d19b6), [Demo waves](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/c1eebd8), [Main integration](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/c0f469a) |
| 6 | - Worked at the office <br> - The admins approved the team AWS v3 architecture diagram <br> - Read the frontend path in the diagram: Route 53, CloudFront with AWS WAF and an ACM certificate, the private S3 web bucket, and the separate `origin` path to the ALB for the API | 11/27/2026 | 11/27/2026 | [AWS v3 architecture](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/docs/architecture/seal-aws-architecture-v3.drawio), [Architecture commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/52d4233) |
| 7 | - Read the new README with the product overview and the AWS v3 deployment guide (PR #57), focusing on how the web build is uploaded and served | 11/28/2026 | 11/28/2026 | [README rewrite](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/ad6d71f), [Merge PR #57](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/259bbe8) |

### Week 11 Achievements:

* Two frontend pull requests merged into `develop`: PR #31 (landing page and branding) and PR #33 (dashboards, demo phases, light theme).
* Coordinators can now switch the demo event between Draft, Open, Setup, Contest, Scoring and Results, Completed and Cancelled from the UI, which makes the demo easier to present.
* The frontend changes were tested again after the AI Assist and demo wave changes and went to `main` on 11/26.
* Understood the frontend part of the approved architecture.
* Worked at the office on 11/25 and 11/27.

### Lessons Learned:

* Keeping work on a local branch for two weeks made the final PR large (more than 30 files for the theme alone). Smaller PRs pushed every few days would have been easier to review.
* A demo selector is a frontend feature, but it needed backend seed data and an endpoint too. I had to read and write some Spring Boot code to make it work.

<!-- [TO CONFIRM: check day 2 and day 7, then remove this line.] -->
