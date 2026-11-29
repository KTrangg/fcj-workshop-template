---
title: "Week 1 Worklog"
date: 2026-09-18
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* Get familiar with the FCAJ program, the internship rules and the 12-week learning path.
* Explain the core ideas of cloud computing and how AWS global infrastructure is organized.
* Secure my AWS account with MFA and IAM instead of working with the root user.
* Set up cost alerts with AWS Budgets before starting any hands-on lab.
* Know how to open an AWS Support case and what the Well-Architected pillars are used for.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Read the FCAJ internship rules (attendance, working hours, office check-in) <br> - Studied what cloud computing is, its benefits and the pay-as-you-go model | 09/14/2026 | 09/14/2026 | [FCAJ Rules](https://hcm-rules.awsfcaj.com/), [Module 01-01](https://www.youtube.com/watch?v=HxYZAK1coOI), [01-02](https://www.youtube.com/watch?v=IK59Zdd1poE), [01-03](https://www.youtube.com/watch?v=HSzrWGqo3ME), [First Cloud Journey](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Learned about Regions, Availability Zones and Edge Locations <br> - Compared the three ways to work with AWS: Console, CLI, SDK <br> - Overview of cost optimization and the Well-Architected Framework | 09/15/2026 | 09/15/2026 | [Module 01-04](https://www.youtube.com/watch?v=pjr5a-HYAjI), [01-05](https://www.youtube.com/watch?v=2PQYqH_HkXw), [01-06](https://www.youtube.com/watch?v=IY61YlmXQe8), [01-07](https://www.youtube.com/watch?v=Hku7exDBURo), [AWS Global Infrastructure](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/global-infrastructure.html) |
| 4 | - **Lab 01:** create an AWS account, enable MFA, create an admin group and IAM user, learn account support options | 09/16/2026 | 09/16/2026 | [FCJ Lab01](https://000001.awsstudygroup.com/), [Lab01-01](https://www.youtube.com/watch?v=waR5S_lljrk), [01-02](https://www.youtube.com/watch?v=1dG5xutGbr4), [01-03](https://www.youtube.com/watch?v=b9pK1oG534Q), [01-04](https://www.youtube.com/watch?v=69iKhwI7k2Y), [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 5 | - **Lab 07:** create Cost budget, Usage budget, RI and Savings Plans budgets <br> - Cleaned up the sample budgets | 09/17/2026 | 09/17/2026 | [FCJ Lab07](https://000007.awsstudygroup.com/), [Lab07-01](https://www.youtube.com/watch?v=_a09nLVw6Sg), [07-02](https://www.youtube.com/watch?v=sd_KCcZOou0), [07-03](https://www.youtube.com/watch?v=kkcdRBRnxl4), [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| 6 | - **Lab 09:** compare AWS Support plans and case types, practice creating a support case <br> - Reviewed the six Well-Architected pillars and summarized the week | 09/18/2026 | 09/18/2026 | [FCJ Lab09](https://000009.awsstudygroup.com/), [Lab09-01](https://www.youtube.com/watch?v=4FDcK0_kbfY), [09-02](https://www.youtube.com/watch?v=BAEh-_RzmNg), [AWS Support plans](https://aws.amazon.com/premiumsupport/plans/), [Well-Architected pillars](https://docs.aws.amazon.com/wellarchitected/latest/framework/the-pillars-of-the-framework.html) |

### Week 1 Achievements:

* Completed Module 01 (lectures and Lab 01, 07, 09) and kept one note file per topic.
* My AWS account is ready for the next labs: root user with MFA, an IAM user for daily work and a cost alert.
* Understood the basic building blocks of AWS (Region, AZ, Edge Location) and the role of the Console, CLI and SDK.
* Know where to get help (AWS Support, FCJ documentation, the AWS Study Group) when a lab fails.

### Lessons Learned:

* The root user should only be used for a few account tasks. Daily work in the labs is safer with an IAM user that has MFA.
* A budget only sends an alert, it does not stop charges. I still have to clean up every resource after a lab.
