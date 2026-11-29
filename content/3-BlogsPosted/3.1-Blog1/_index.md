---
title: "Blog 1 - Upload to S3 with presigned URLs"
date: 2026-11-04
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

### Publication details

- **Author:** Nguyen Huynh Khanh Trang (SE200942)
- **Published:** 11/04/2026, 1:37 p.m.
- **Group:** AWS Study Group VN
- **Original post (Vietnamese):** [Read on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2325113631586929)
- **Hashtags:** #AWS #AmazonS3 #PresignedURL #CloudSecurity #AWSStudyGroupVN #FCAJ

The post was written in Vietnamese. Below is the English version of the same content.

### How can a client upload a file to S3 without getting an access key?

Almost every app lets users upload an avatar or a PDF. If the file goes through the backend first and then to S3, the backend carries all of that bandwidth. If the client uploads straight to S3, we still cannot hand an access key to the frontend. Presigned URLs solve this.

#### 1. What is a presigned URL?

It is a URL signed with the credentials of the IAM principal that creates it. The URL allows one operation (GET or PUT) on one object for a limited time. The bucket stays private.

The URL can never do more than its signer can. If the backend role has no `s3:PutObject`, a URL made by that role still returns 403.

#### 2. Upload flow

1. The client calls the API with its JWT to ask for permission to upload.
2. The backend checks the user, builds the key itself, for example `uploads/{userId}/{uuid}.jpg`, and signs a URL that expires after 5 minutes.
3. The client sends the file with a PUT request straight to S3 using that URL.

![Presigned URL upload flow: the client asks the backend for a URL, the backend signs it with its IAM role, then the client uploads the file directly to the private S3 bucket.](/images/3-BlogsPosted/blog1-presigned-url-flow.png)

#### 3. The expiry you set is not always the expiry you get

- A URL created with the SDK or CLI can live up to 7 days. One created in the Console can live from 1 minute to 12 hours.
- The URL expires at the time you set or when the signing credentials expire, whichever comes first. If it is signed with the role of a Lambda function, an ECS task or an EC2 instance, it can expire much earlier than the number you set.

#### 4. Things to watch out for

- Anyone who has the link can use it, as many times as they want until it expires. Keep the lifetime short and never write the URL to logs.
- If the key already exists, the old object is overwritten. Do not use the file name sent by the client as the key.
- A presigned PUT cannot easily limit the file size. If you need to block large files, use a presigned POST with the `content-length-range` condition.
- After the upload, still check the file type and content on the server.

So S3 handles moving the file, while the backend still decides who can upload, which file and for how long.

### Reference

- [Amazon S3 User Guide: Download and upload objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
