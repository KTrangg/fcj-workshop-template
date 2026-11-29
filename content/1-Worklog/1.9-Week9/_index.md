---
title: "Week 9 Worklog"
date: 2026-11-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

In Week 9 (11/09/2026 to 11/13/2026), the release pipeline from Issue #14 was merged and CI started to test and build the frontend on every push to `develop`. On my side, I started the visual refresh of the web app for FCAJ, beginning with the landing page. This work stayed on my local branch and was pushed later in Week 11.

### Week 9 Objectives:

* Keep my local copy in sync with `develop` after the release pipeline merge and make sure the frontend still passes CI.
* Understand what the new CI job does with the frontend build.
* Start the FCAJ landing page: remove old SEAL sections, add new branding and a mascot.
* Update the Our Team and About pages to the FCAJ project.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - PR #24 (Issue #14 AWS release) was merged into `develop` <br> - Pulled `develop` and ran the frontend tests and build locally before starting new UI work | 11/09/2026 | 11/09/2026 | [Merge commit PR #24](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3e2a5c2), [Vitest](https://vitest.dev/guide/) |
| 3 | - Reviewed the landing page and listed what to remove: About, Sponsors, the closing call to action and the old Events and timeline texts <br> - Planned a lighter landing page with the FCAJ name and a seal mascot | 11/10/2026 | 11/10/2026 | [LandingPage.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/landing/LandingPage.tsx) |
| 4 | - Read the new CI documentation: on each push to `develop`, the `frontend` job runs the tests, builds the app and keeps `dist` as an artifact, then the image job waits for both backend and frontend jobs | 11/11/2026 | 11/11/2026 | [CI develop image build](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/docs/ci-develop-image-build.md), [CI commit](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/ff36d57) |
| 5 | - Built the interactive seal mascot (it can be petted, carried and thrown) and a twinkling background for the landing page <br> - Wrote a small Vitest test for the mascot | 11/12/2026 | 11/12/2026 | [SealMascot.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/landing/SealMascot.tsx), [MDN Pointer events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events) |
| 6 | - Updated the Our Team page with members, roles and avatars taken from GitHub, and the About page with the FCAJ project <br> - Used the seal face as the site logo and favicon | 11/13/2026 | 11/13/2026 | [TeamPage.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/landing/TeamPage.tsx) |

### Week 9 Achievements:

* My local branch was up to date with the release pipeline and the frontend passed its tests and build.
* Understood that CI now checks the frontend on every push, which means a broken test blocks the image build for the whole team.
* Finished the first version of the new landing page, the mascot, the Our Team and About pages on my branch.
* The changes were later pushed and merged in PR #31 (see [Week 11]({{< relref "1-Worklog/1.11-Week11" >}})).

### Lessons Learned:

* Because CI now runs the frontend tests for the whole team, I should run `npm test` before pushing, not after.
* A playful element like the mascot still needs a test and should not block the main content of the page.

<!-- [TO CONFIRM: the landing page work was committed on 11/24, so check the days you actually worked on it this week, then remove this line.] -->
