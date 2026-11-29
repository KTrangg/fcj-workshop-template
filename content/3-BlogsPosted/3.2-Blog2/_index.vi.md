---
title: "Blog 2 - Multipart upload bỏ dở trên S3"
date: 2026-11-19
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

### Thông tin bài đăng

- **Tác giả:** Nguyễn Huỳnh Khánh Trang
- **Ngày đăng:** 19/11/2026
- **Nhóm:** AWS Study Group VN
- **Bài gốc:** [Xem trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611373370488)
- **Hashtag:** #AWS #AmazonS3 #CostOptimization #S3Lifecycle #AWSStudyGroup #FCAJ

### Upload file lớn lên S3 bị lỗi giữa chừng, phần dữ liệu đã lên đi đâu?

Với file lớn, S3 hỗ trợ multipart upload. File được chia thành nhiều part và upload riêng từng part. Cuối cùng, client gọi `CompleteMultipartUpload` để S3 ghép các part lại thành một object. Vấn đề xảy ra khi upload không đi đến bước cuối, chẳng hạn mất mạng, app bị tắt hoặc script lỗi. Các part đã lên vẫn nằm lại trong bucket.

![Multipart upload bỏ dở: hai part đã lên bucket, part thứ ba bị lỗi. Các part không hiện trong danh sách object nhưng vẫn bị tính phí đến khi lifecycle rule hủy upload.](/images/3-BlogsPosted/blog2-incomplete-multipart.png)

#### 1. Vì sao khó phát hiện?

Các part này không hiện trong danh sách object. Bucket có thể trông rất gọn, nhưng S3 vẫn tính phí lưu trữ cho các part đó cho đến khi upload hoàn tất hoặc bị hủy.

Có hai cách kiểm tra:

- API `ListMultipartUploads`
- S3 Storage Lens, với metric **Incomplete Multipart Upload Storage Bytes**

#### 2. Cách xử lý: Lifecycle rule

Thêm lifecycle rule với action `AbortIncompleteMultipartUpload`:

```json
"AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
```

Upload nào sau 7 ngày kể từ lúc bắt đầu mà chưa hoàn tất sẽ bị hủy, và S3 xóa toàn bộ part của upload đó.

- Rule không xóa object nào, chỉ dọn upload chưa hoàn tất.
- Upload hoàn tất trước thời hạn thì rule không làm gì.
- Không phát sinh phí xóa sớm khi lifecycle dọn các part này.

#### 3. Nên đặt bao nhiêu ngày?

Tùy vào thời gian upload dài nhất hợp lý của hệ thống. Upload ảnh hay tài liệu thường xong trong vài phút, nên có thể đặt 1 ngày. Hệ thống backup file rất lớn hoặc có cơ chế resume thì nên để lâu hơn, tránh hủy nhầm upload vẫn đang chạy.

Lưu ý thêm: khi upload vào S3 Glacier hoặc Glacier Deep Archive, các part đang chờ được tính phí theo giá S3 Standard cho đến khi upload hoàn tất.

Điều cần nhớ: bucket trông gọn chưa chắc đã không tốn tiền. Một lifecycle rule nhỏ có thể chặn khoản phí này ngay từ đầu.

### Nguồn tham khảo

- [Amazon S3 User Guide: Configuring a bucket lifecycle configuration to delete incomplete multipart uploads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-abort-incomplete-mpu-lifecycle-config.html)
- [AWS Cloud Financial Management Blog: Discovering and deleting incomplete multipart uploads to lower Amazon S3 costs](https://aws.amazon.com/blogs/aws-cost-management/discovering-and-deleting-incomplete-multipart-uploads-to-lower-amazon-s3-costs/)

<!-- [CẦN XÁC NHẬN: kiểm tra ngày đăng, rồi xóa dòng này.] -->
