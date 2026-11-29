---
title: "Sharing and Feedback"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

These are my personal thoughts on the First Cloud AI Journey program as of 11/29/2026, written from the point of view of a frontend developer who had little cloud experience before joining.

### Overall evaluation

**1. Working environment**

Working on the 26th floor of Bitexco felt different from studying at school. Seeing other interns and AWS staff working nearby made me take my own tasks more seriously. On office days I usually spent the morning reading team reports and the afternoon coding. One thing I noticed is that office days were most useful when my teammates came on the same day, so we could look at the same screen and settle a question in minutes instead of a long chat thread.

**2. Support from mentors and admins**

The admins answered questions quickly and the FCJ lab guides were detailed enough to follow alone. The review of our architecture before it was approved on 11/27 was the moment I felt the support most clearly, because it turned our diagram from a drawing into something the whole team understood the same way. For the frontend side specifically, I mostly learned from AWS documentation and from the infrastructure notes written by my teammates.

**3. Relevance of work to my major**

Very relevant. Software Engineering taught me how to build an application. FCAJ showed me what happens after: where the build goes, how it is cached, who is allowed to read the bucket, and why the API URL has to be known at build time. These are questions I would never meet in a class project that runs on `localhost`.

**4. Learning and skill development**

The labs in Weeks 1 to 4 gave me the vocabulary. The project gave me the reasons. I only really understood CloudFront Origin Access Control when I had to explain why our web bucket stays private. Writing blogs was also a skill I did not expect to practice: explaining one AWS feature in a short post made me check every claim against the documentation.

**5. Culture and team spirit**

Our team worked mainly through GitHub. The lead wrote clear issues with goals, tasks and a "done when" line, which made it easy to know what was expected from me. Backend teammates wrote reports after every handoff, and reading them was how I kept the UI in line with the API. I learned that a written note in the repository is often more helpful than a quick message that disappears.

**6. Internship policies and benefits**

The flexible schedule let me balance office days with my studies at university. Events such as the Buildrathon Kickoff with CMC Global and Community Day were a real benefit that a normal internship would not offer.

### Additional questions

**What did you find most satisfying during your internship?**
Seeing the PRs for the landing page and the dashboards merged in the same week the team architecture was approved. It was the first time my UI work became part of a system that runs on AWS, not only on my laptop.

**How satisfied are you with the internship overall?**
Satisfied. The labs, the events and the chance to put our own project on AWS were worth the time. I am not fully satisfied with my own pace in the middle of the project, but that is about me, not the program.

**What should the program improve for future interns?**
More guidance for roles that are not infrastructure. Most labs focus on networking and compute, which is important, but a frontend or AI member also needs to know how their part is deployed. A short lab that hosts a single page app on S3 + CloudFront with a CI pipeline would help these roles a lot.

**Would you recommend this internship to a friend?**
Yes, to a friend who is comfortable learning on their own and asking questions. The program gives access to good material, real AWS experience and inspiring events, but it does not push you step by step. A student who waits to be told what to do will get much less out of it.

### Suggestions and expectations

* A short mid-program check-in for each team where an admin looks at the project board and asks each member what they have done and what is blocking them. This would have caught my own slow Weeks 7 and 8 earlier.
* A shared list of common project patterns (SPA hosting, presigned uploads, async jobs with SQS) with links to the matching FCJ labs, so teams do not research the same thing separately.
* I would like to keep learning on AWS after the program, and to come back to future FCAJ events as a participant.
