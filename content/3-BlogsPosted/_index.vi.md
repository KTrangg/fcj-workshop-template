---
title: "Các bài blogs đã đăng"
date: 2026-11-19
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Đây là các bài blog được ghi nhận trong báo cáo của tôi trên [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj). Blog 1 và Blog 2 là bài của tôi. Cả hai đều bắt đầu từ một vấn đề nhỏ nhưng có thật quanh việc upload file lên Amazon S3, khá gần với những gì web app trong dự án làm với ảnh đại diện và file. Blog 3 là blog nhóm do bạn cùng nhóm Nguyễn Huỳnh Minh Nhật viết.

### [Blog 1 - Làm thế nào để upload file lên S3 mà không đưa access key cho client?](3.1-Blog1/)

**Tác giả:** Nguyễn Huỳnh Khánh Trang · **Ngày đăng:** 04/11/2026 · [Bài viết trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2325113631586929)

Giải thích ngắn gọn về presigned URL: backend kiểm tra người dùng, tự chọn key cho object và ký một URL chỉ sống vài phút, sau đó client gửi file thẳng vào bucket private. Bài viết cũng nói vì sao URL có thể hết hạn sớm hơn thời gian đã đặt và những điểm cần lưu ý (dùng lại nhiều lần, ghi đè, giới hạn dung lượng).

### [Blog 2 - Upload file lớn lên S3 bị lỗi giữa chừng, phần dữ liệu đã lên đi đâu?](3.2-Blog2/)

**Tác giả:** Nguyễn Huỳnh Khánh Trang · **Ngày đăng:** 19/11/2026 · [Bài viết trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611373370488)

Về multipart upload chưa hoàn tất: các part đã lên S3 không hiện trong danh sách object nhưng vẫn bị tính phí. Bài viết chỉ cách tìm chúng (ListMultipartUploads, S3 Storage Lens) và cách một lifecycle rule với `AbortIncompleteMultipartUpload` dọn sạch chúng.

### [Blog 3 (Blog nhóm) - Người xem sản phẩm và người đặt hàng có nên dùng chung một nhóm backend?](3.3-Blog3/)

**Tác giả:** Nguyễn Huỳnh Minh Nhật (bạn cùng nhóm) · **Ngày đăng:** 19/11/2026 · [Bài viết trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611743370451)

Tìm hiểu path-based routing của ALB trong tình huống săn sale: `/products/*` và `/orders/*` được đưa tới hai target group với EC2 riêng. Bài viết cũng chỉ ra giới hạn của cách tách này và những metric cần theo dõi để chứng minh nó có hiệu quả.

<!-- [CẦN XÁC NHẬN: kiểm tra ngày đăng Blog 2, rồi xóa dòng này.] -->
