---
title: "Blog 3 (Group blog) - ALB path-based routing"
date: 2026-11-19
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

### Publication details

- **Author:** Nguyen Huynh Minh Nhat (SE200024), my teammate in the FCAJ Hackathon System project
- **English version and personal note:** Nguyen Huynh Khanh Trang (SE200942)
- **Published:** 11/19/2026
- **Group:** AWS Study Group VN
- **Recognition:** Included in this report as a group blog of our team
- **Original post (Vietnamese):** [Read on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611743370451)
- **Hashtags:** #AWS #LoadBalancing #ApplicationLoadBalancer #EC2 #AutoScaling #CloudWatch #AWSStudyGroupVN

The post was written in Vietnamese. Below is an English version of its content.

### During a flash sale, should people browsing products and people placing orders share one backend group?

The author's previous post showed a website that stays slow behind a Load Balancer because the database is the bottleneck. This post looks from another angle. During a sale, some users only browse while others are checking out. If both kinds of request are handled by the same busy backend group, a user who has already picked an item may wait a long time at the order step. Besides adding more machines, can the two flows be split so each one gets its own resources?

#### A hypothetical model

There is still one Application Load Balancer (ALB) in front, but two EC2 groups behind it: a **Catalog** group for browsing products and an **Orders** group for creating and viewing orders. Each group has two EC2 instances in the diagram only as an example, not a number calculated from real traffic.

![Users send HTTPS requests to an ALB. Listener rules send /products/* to the Catalog target group and /orders/* to the Orders target group, with a default 404.](/images/3-BlogsPosted/blog3-alb-path-routing.png)

#### How does one ALB know where a request should go?

The ALB can route by URL path, called path-based routing. A request to `/products/123` goes to the Catalog group, and `/orders/create` goes to the Orders group. Users still reach one ALB, but each request lands on the backend group for that feature.

In the console this is done with **listener rules**. The HTTPS listener on port 443 receives the request. A rule with the condition `/products/*` forwards to the Catalog target group, and a rule with `/orders/*` forwards to the Orders target group. A target group is simply the set of backends that receive the request. The ALB picks the group by rule, then spreads requests across the targets in that group.

One detail is easy to misread: rule **priority** is the order in which conditions are checked, smaller numbers first. It does not make order requests faster than product requests. When no rule matches, the default action in this example returns 404. A real application has to choose a sensible default for the remaining paths.

#### What does the split give us?

If the Catalog group is busy because many people keep browsing, EC2 can be added to that group only, without scaling the order machines. With Auto Scaling, each group can later have its own Auto Scaling group and policy. That is extra design work. Two target groups alone do not make the ALB add machines.

#### Limits of the split

- The split has to exist in the application too. If the same EC2 instances running the whole backend are registered in both target groups, the compute is still shared. Changing rules does not divide one backend into two.
- Splitting does not guarantee every order succeeds. If both groups depend on the same overloaded database or service, they can still affect each other. Stock checks and protection against duplicate orders when a user clicks twice still belong to the application and data layer.
- More backend groups mean more deployments, configuration and resources to manage. For a small website without a clear load problem, splitting early can add complexity without real benefit.

#### How to check it

To test this idea, the author proposes two scenarios: first increase only product browsing, then keep that load and add order requests. Watch `TargetResponseTime` and `HTTPCode_Target_5XX_Count` per target group, together with application logs and the number of successful orders. The post only analyzes the model and has no load test results yet.

### What I took from this post

As the frontend developer of the team, I found the default action point useful. In our project the web app is a single-page app on CloudFront, and only the API goes through the ALB. The post reminded me that every path the browser calls has to be matched by a rule somewhere, and the frontend should show a clear message when a request falls into the default action instead of reaching the backend.

### References

- [Listener rules for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-rules.html)
- [Condition types for listener rules: Path conditions](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html#path-conditions)
- [CloudWatch metrics for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [Use Elastic Load Balancing with EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html)
