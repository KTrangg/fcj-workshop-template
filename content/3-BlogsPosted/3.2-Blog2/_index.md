---
title: "Blog 2 - Incomplete multipart uploads on S3"
date: 2026-11-19
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

### Publication details

- **Author:** Nguyen Huynh Khanh Trang
- **Published:** 11/19/2026
- **Group:** AWS Study Group VN
- **Original post (Vietnamese):** [Read on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611373370488)
- **Hashtags:** #AWS #AmazonS3 #CostOptimization #S3Lifecycle #AWSStudyGroup #FCAJ

The post was written in Vietnamese. Below is the English version of the same content.

### A large upload to S3 fails halfway. Where does the uploaded data go?

For large files, S3 supports multipart upload. The file is split into parts and each part is uploaded on its own. At the end, the client calls `CompleteMultipartUpload` so S3 joins the parts into one object. The problem appears when the upload never reaches that last step, for example the network drops, the app is closed or a script crashes. The parts that already arrived stay in the bucket.

![An incomplete multipart upload: two parts are stored in the bucket, the third failed. The parts are not listed as objects but are still billed until a lifecycle rule aborts the upload.](/images/3-BlogsPosted/blog2-incomplete-multipart.png)

#### 1. Why is it hard to notice?

These parts do not show up in the object list. The bucket can look clean, but S3 still charges storage for those parts until the upload is completed or aborted.

Two ways to check:

- The `ListMultipartUploads` API
- S3 Storage Lens, with the metric **Incomplete Multipart Upload Storage Bytes**

#### 2. The fix: a lifecycle rule

Add a lifecycle rule with the `AbortIncompleteMultipartUpload` action:

```json
"AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
```

Any upload that is still not complete 7 days after it started is aborted, and S3 deletes all of its parts.

- The rule does not delete any object. It only cleans up uploads that never finished.
- If an upload completes before the deadline, the rule does nothing.
- There is no early deletion fee when lifecycle cleans up these parts.

#### 3. How many days should you set?

It depends on the longest reasonable upload time in your system. Images and documents usually finish in a few minutes, so 1 day is enough. A backup system with very large files or with resume support needs a longer value, so that an upload that is still running is not aborted by mistake.

One more note: when you upload to S3 Glacier or Glacier Deep Archive, the pending parts are billed at the S3 Standard price until the upload completes.

Key point: a bucket that looks clean is not always a bucket that costs nothing. One small lifecycle rule can stop this cost from the start.

### References

- [Amazon S3 User Guide: Configuring a bucket lifecycle configuration to delete incomplete multipart uploads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-abort-incomplete-mpu-lifecycle-config.html)
- [AWS Cloud Financial Management Blog: Discovering and deleting incomplete multipart uploads to lower Amazon S3 costs](https://aws.amazon.com/blogs/aws-cost-management/discovering-and-deleting-incomplete-multipart-uploads-to-lower-amazon-s3-costs/)

<!-- [TO CONFIRM: check the publication date, then remove this line.] -->
