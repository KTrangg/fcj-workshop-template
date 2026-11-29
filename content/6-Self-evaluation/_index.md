---
title: "Self-Assessment"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

I joined the Workforce Bootcamp, First Cloud AI Journey at Amazon Web Services Vietnam (class AWS092026) on 09/14/2026. The internship runs until 12/18/2026, so this page reflects what I have done up to 11/29/2026, the deadline of our team project.

### Where I started and where I am now

I came in as a Software Engineering student who had mostly built web interfaces with React and called APIs that someone else deployed. I knew how a page is rendered, but not where it lives once it leaves my laptop.

The first four weeks filled that gap with hands-on labs: IAM and MFA, AWS Budgets, VPC and Hybrid DNS, Transit Gateway, EC2, S3, CloudFront and AWS Backup. When the FCAJ Hackathon System project started in Week 5, I took the Frontend role. That role turned out to be more about the cloud than I expected. I chose S3 + CloudFront for hosting in Week 6, learned why `VITE_API_URL` is fixed at build time, and later reviewed the private CloudFront setup that Backend 2 built.

My most visible output is in Week 11: two merged pull requests. [PR #31](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/237d654) gave the web app its FCAJ landing page, logo and Our Team page. [PR #33](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3760f17) refreshed the dashboards of every role, added an event phase helper with tests, a demo phase selector for coordinators and a light theme. Outside the project I posted two blogs about S3 uploads and attended three events. Details are in the [Worklog]({{< relref "1-Worklog" >}}), [Blogs Posted]({{< relref "3-BlogsPosted" >}}) and [Events Participated]({{< relref "4-EventParticipated" >}}).

### Self-assessment table

| No. | Criteria | Description | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge & skills** | My React and TypeScript work is solid and tested. My AWS knowledge is enough to explain how the frontend is hosted, but I have not yet run a full frontend release to S3 and CloudFront myself. | ☐ | ✅ | ☐ |
| 2 | **Ability to learn** | I went from almost no AWS experience to reading CloudFront, SQS and Lambda setups in the project and writing two blogs about S3. | ✅ | ☐ | ☐ |
| 3 | **Proactiveness** | I added things nobody asked for, like the demo phase selector, because I saw it would help the demo. But I waited for teammates' updates instead of asking early about the AI job API. | ☐ | ✅ | ☐ |
| 4 | **Sense of responsibility** | My frontend tasks were delivered before the project deadline. Part of Issue #12 (connecting AI Assist to the job API) was finished by the lead, not by me. | ☐ | ✅ | ☐ |
| 5 | **Discipline** | I followed the office schedule and kept my worklog, but my coding pace was uneven: little visible progress in Weeks 7 and 8, then a lot at once in Week 11. | ☐ | ✅ | ☐ |
| 6 | **Progressive mindset** | I take feedback well and change my approach when a reviewer or a talk shows me a better way, for example keeping changes small after Community Day. | ✅ | ☐ | ☐ |
| 7 | **Communication** | I rarely posted progress in our GitHub issues, so teammates could not see what I was working on until the PRs appeared. | ☐ | ☐ | ✅ |
| 8 | **Teamwork** | I read and followed the backend reports and contracts so the UI matched them, and I checked my screens again after the lead's changes. I can still be more present in team discussions. | ☐ | ✅ | ☐ |
| 9 | **Professional conduct** | Respectful with admins, speakers and teammates, on time for office days and events. | ✅ | ☐ | ☐ |
| 10 | **Problem-solving skills** | I moved the event phase logic into one tested helper to stop dashboards from showing the wrong phase, and fixed layout bugs on mobile before they reached `develop`. | ☐ | ✅ | ☐ |
| 11 | **Contribution to project/team** | The landing page, branding, dashboards, demo selector and light theme are all in the product we demo. The AI job UI and the automated frontend release are the parts I did not complete. | ☐ | ✅ | ☐ |
| 12 | **Overall** | I learned a lot and delivered visible work, but my timing and communication need to improve for the work to be as useful to the team as it could be. | ☐ | ✅ | ☐ |

### What went well

* **Tests came with the features.** The event phase helper and the mascot both have Vitest tests, so CI protects them when someone else changes the code.
* **Reading before building.** In Week 7 I read the job states and the contract first, so I did not invent states the API never returns.
* **Connecting the blogs to the project.** Both blog topics came from questions I had while working on file uploads in the web app.

### What I need to improve

* **Push small and often.** I kept the landing page and the dashboards on a local branch for about two weeks, which made PR #33 touch more than 50 files. From now on I want to open a pull request every two or three days, even if the feature is not complete, so the team can review it in small pieces.
* **Say what I am doing.** A short comment in the GitHub issue at the end of each working day ("done", "next", "blocked by") would have shown my progress in Weeks 7 to 10, when there were no commits from me.
* **Finish the cloud side of my role.** Before the internship ends I want to do one complete frontend release myself: build with the correct `VITE_API_URL`, upload to S3, invalidate CloudFront and check the site on the real domain.
* **Ask earlier.** When I depend on another teammate's API, I should ask for a mock response or a date on the first day instead of waiting until it is ready.
