---
title: "Blog 1 - Upload file lên S3 bằng Presigned URL"
date: 2026-11-04
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

### Thông tin bài đăng

- **Tác giả:** Nguyễn Huỳnh Khánh Trang (SE200942)
- **Ngày đăng:** 04/11/2026, 13:37
- **Nhóm:** AWS Study Group VN
- **Bài gốc:** [Xem trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2325113631586929)
- **Hashtag:** #AWS #AmazonS3 #PresignedURL #CloudSecurity #AWSStudyGroupVN #FCAJ

### Làm thế nào để upload file lên S3 mà không đưa access key cho client?

Tính năng upload ảnh đại diện hay file PDF gần như app nào cũng có. Nếu cho file đi qua backend rồi mới đẩy lên S3, backend phải gánh toàn bộ băng thông. Còn để client upload thẳng lên S3 thì không thể đưa access key cho frontend, và Presigned URL sẽ giải quyết vấn đề này.

#### 1. Presigned URL là gì?

Đây là một URL được ký bằng credential của IAM principal tạo ra nó. URL cho phép thực hiện một thao tác cụ thể (GET hoặc PUT) trên một object cụ thể, trong thời gian giới hạn. Bucket vẫn giữ private.

Quyền của URL không vượt quá quyền của người ký. Role của backend không có `s3:PutObject` thì URL tạo ra vẫn bị 403.

#### 2. Luồng upload

1. Client gọi API kèm JWT để xin quyền upload.
2. Backend kiểm tra user, tự tạo key như `uploads/{userId}/{uuid}.jpg`, rồi ký URL hết hạn sau 5 phút.
3. Client PUT file thẳng lên S3 bằng URL đó.

![Luồng upload bằng presigned URL: client xin URL từ backend, backend ký bằng IAM role, sau đó client upload file thẳng vào bucket S3 private.](/images/3-BlogsPosted/blog1-presigned-url-flow.png)

#### 3. Thời hạn đặt bao lâu chưa chắc được bấy lâu

- Tạo bằng SDK hoặc CLI thì tối đa 7 ngày. Tạo trên Console thì từ 1 phút đến 12 giờ.
- URL hết hạn theo thời gian đã đặt hoặc khi credential dùng để ký hết hạn, tùy cái nào đến trước. Ký bằng role của Lambda, ECS hay EC2 thì URL có thể hết hạn sớm hơn nhiều so với con số đã đặt.

#### 4. Lưu ý

- Ai có link đều dùng được và dùng được nhiều lần đến khi hết hạn. Nên đặt thời hạn ngắn và không ghi URL vào log.
- Key đã tồn tại thì object cũ bị ghi đè. Không nên dùng tên file client gửi lên làm key.
- Presigned PUT khó giới hạn dung lượng file. Cần chặn file lớn thì dùng presigned POST với điều kiện `content-length-range`.
- Sau khi upload vẫn nên kiểm tra loại file và nội dung phía server.

Vậy S3 lo phần truyền file, còn quyết định ai được upload, upload file nào và trong bao lâu vẫn nằm ở backend.

### Nguồn tham khảo

- [Amazon S3 User Guide: Download and upload objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
