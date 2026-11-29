---
title: "Blogs Posted"
date: 2026-11-19
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

These are the blog posts recorded for my report in [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj). Blog 1 and Blog 2 are my own posts. Both start from a small but real problem around file uploads to Amazon S3, which is close to what the web app of our project does with avatars and files. Blog 3 is a group blog written by my teammate Nguyen Huynh Minh Nhat.

### [Blog 1 - How can a client upload to S3 without an access key?](3.1-Blog1/)

**Author:** Nguyen Huynh Khanh Trang · **Published:** 11/04/2026 · [Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/posts/2325113631586929)

A short explanation of presigned URLs: the backend checks who the user is, chooses the object key and signs a URL that lives for a few minutes, then the client sends the file straight to a private bucket. The post also explains why a URL can expire earlier than its configured time and what to watch out for (reuse, overwriting, file size limits).

### [Blog 2 - Where does the data go when a large upload to S3 fails halfway?](3.2-Blog2/)

**Author:** Nguyen Huynh Khanh Trang · **Published:** 11/19/2026 · [Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611373370488)

About incomplete multipart uploads: the parts that already reached S3 are hidden from the object list but still billed. The post shows how to find them (ListMultipartUploads, S3 Storage Lens) and how one lifecycle rule with `AbortIncompleteMultipartUpload` cleans them up.

### [Blog 3 (Group blog) - Should product browsing and ordering share one backend group?](3.3-Blog3/)

**Author:** Nguyen Huynh Minh Nhat (teammate) · **Published:** 11/19/2026 · [Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611743370451)

A look at ALB path-based routing in a flash sale scenario: `/products/*` and `/orders/*` go to two target groups with their own EC2 instances. The post also explains the limits of this split and the metrics needed to prove it helps.

<!-- [TO CONFIRM: check the publication date of Blog 2, then remove this line.] -->
