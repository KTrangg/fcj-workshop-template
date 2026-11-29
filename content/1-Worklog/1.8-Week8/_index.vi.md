---
title: "Worklog Tuần 8"
date: 2026-11-06
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

Trong tuần 8 (02/11/2026 đến 06/11/2026), Backend 1 sửa lỗi phiên đăng nhập và Backend 2 chuẩn bị hosting private cho frontend trên CloudFront. Tôi theo dõi cả hai thay đổi vì chúng quyết định cách web app đăng nhập và cách giao diện được phục vụ. Tôi cũng đăng blog đầu tiên trên AWS Study Group VN.

**Địa điểm văn phòng:** Bitexco Financial Tower, 2 Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh.

### Mục tiêu tuần 8:

* Hiểu bản sửa phiên JWT và những gì nó thay đổi với frontend.
* Xem lại cấu hình CloudFront và S3 do Backend 2 chuẩn bị, so với ghi chú ở tuần 6.
* Biết những bước triển khai frontend nào còn thiếu.
* Đăng Blog 1.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 3 | - Làm việc tại văn phòng <br> - Đọc báo cáo của Backend 1 về lỗi phiên JWT và phần test mới bổ sung <br> - Kiểm tra cách frontend phản ứng khi phiên hết hạn: API trả 401 và người dùng cần được đưa về trang đăng nhập | 03/11/2026 | 03/11/2026 | [Báo cáo sửa phiên JWT](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/docs/report/seal-be1-jwt-session-regression-fix-2026-11-03.md), [Commit backend](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3eda1fb) |
| 4 | - Đăng **Blog 1: Upload file lên S3 bằng Presigned URL** trên AWS Study Group VN <br> - Chủ đề lấy từ chính dự án, vì web app có upload ảnh đại diện và file | 04/11/2026 | 04/11/2026 | [Blog 1]({{< relref "3-BlogsPosted/3.1-Blog1" >}}), [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| 5 | - Xem cấu hình hosting frontend của Backend 2: bucket private với OAC, fallback 403 và 404 về `index.html` cho SPA, `index.html` upload với no-cache, file asset có hash được cache immutable, invalidate `/` và `/index.html` sau mỗi lần phát hành <br> - Đối chiếu với phần tôi tìm hiểu ở tuần 6 | 05/11/2026 | 05/11/2026 | [Commit hosting CloudFront](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/0d2f53b), [README infra/cloudfront](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/infra/cloudfront/README.md), [Restrict access to an S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| 6 | - Đọc báo cáo tình trạng Issue #14: HTTPS cho frontend và API, CORS và CSRF đã được operator kiểm tra <br> - Ghi chú phần còn thiếu của frontend: workflow mới chỉ lưu bản build thành artifact, chưa tự upload lên S3 và invalidate CloudFront | 06/11/2026 | 06/11/2026 | [Tình trạng Issue #14](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/docs/report/issue-14-execution-status-2026-11-05.md), [Invalidating files](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html) |

### Kết quả đạt được tuần 8:

* Hiểu bản sửa phiên đăng nhập và cách frontend nên xử lý khi phiên hết hạn.
* Xác nhận cấu hình CloudFront đi theo đúng các lựa chọn trong phần tìm hiểu tuần 6 (OAC, fallback SPA, quy tắc cache), nên bản build frontend không cần sửa gì đặc biệt để host ở đó.
* Tìm ra bước còn thiếu khi phát hành frontend: upload bản build lên S3 và invalidate cache.
* Đăng Blog 1 ngày 04/11/2026.
* Lên văn phòng ngày 03/11.

### Bài học rút ra:

* `index.html` và các file asset có hash cần quy tắc cache khác nhau. Nếu `index.html` bị cache lâu, người dùng vẫn tải bản cũ dù đã có bản phát hành mới.
* CI chạy xanh khi chỉ build frontend chưa có nghĩa bản mới đã lên. Upload và invalidate là hai bước riêng.

<!-- [CẦN XÁC NHẬN: kiểm tra thứ 3, 5 và 6, rồi xóa dòng này.] -->
