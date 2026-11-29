---
title: "Tự đánh giá"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Tôi tham gia Workforce Bootcamp, First Cloud AI Journey tại Amazon Web Services Việt Nam (lớp AWS092026) từ ngày 14/09/2026. Kỳ thực tập kéo dài đến 18/12/2026, nên trang này phản ánh những gì tôi đã làm tính đến 29/11/2026, hạn chót của dự án nhóm.

### Điểm xuất phát và hiện tại

Tôi bắt đầu với tư cách một sinh viên Kỹ thuật Phần mềm chủ yếu làm giao diện web bằng React và gọi các API do người khác triển khai. Tôi biết một trang web được render như thế nào, nhưng không biết nó nằm ở đâu khi rời khỏi máy mình.

Bốn tuần đầu lấp khoảng trống đó bằng các lab thực hành: IAM và MFA, AWS Budgets, VPC và Hybrid DNS, Transit Gateway, EC2, S3, CloudFront và AWS Backup. Khi dự án FCAJ Hackathon System bắt đầu ở tuần 5, tôi nhận vai trò Frontend. Vai trò này hóa ra gắn với cloud nhiều hơn tôi nghĩ. Tôi chọn S3 + CloudFront để host ở tuần 6, hiểu vì sao `VITE_API_URL` bị cố định lúc build, và sau đó xem lại cấu hình CloudFront private do Backend 2 dựng.

Kết quả dễ thấy nhất của tôi nằm ở tuần 11: hai pull request được merge. [PR #31](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/237d654) đem đến landing page, logo và trang Our Team mang tên FCAJ. [PR #33](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3760f17) làm mới dashboard của mọi vai trò, thêm helper giai đoạn event có test, bộ chọn giai đoạn demo cho coordinator và giao diện sáng. Ngoài dự án, tôi đăng hai blog về upload lên S3 và tham dự ba sự kiện. Chi tiết nằm trong [Worklog]({{< relref "1-Worklog" >}}), [Các bài blogs đã đăng]({{< relref "3-BlogsPosted" >}}) và [Các events đã tham gia]({{< relref "4-EventParticipated" >}}).

### Bảng tự đánh giá

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Phần React và TypeScript của tôi chắc chắn và có test. Kiến thức AWS đủ để giải thích frontend được host thế nào, nhưng tôi chưa tự chạy trọn một lần phát hành frontend lên S3 và CloudFront. | ☐ | ✅ | ☐ |
| 2 | **Khả năng học hỏi** | Từ gần như chưa có kinh nghiệm AWS, tôi đã đọc được cấu hình CloudFront, SQS và Lambda trong dự án và viết hai blog về S3. | ✅ | ☐ | ☐ |
| 3 | **Chủ động** | Tôi làm thêm những thứ không ai giao, như bộ chọn giai đoạn demo, vì thấy nó giúp ích cho buổi demo. Nhưng tôi lại chờ cập nhật của bạn cùng nhóm thay vì hỏi sớm về AI job API. | ☐ | ✅ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Các việc frontend của tôi được giao trước hạn chót dự án. Một phần của Issue #12 (nối AI Assist với job API) do lead hoàn thành chứ không phải tôi. | ☐ | ✅ | ☐ |
| 5 | **Kỷ luật** | Tôi đi văn phòng theo lịch và ghi worklog đầy đủ, nhưng nhịp code chưa đều: tuần 7 và 8 ít tiến độ nhìn thấy được, rồi dồn rất nhiều vào tuần 11. | ☐ | ✅ | ☐ |
| 6 | **Tinh thần cầu tiến** | Tôi tiếp nhận góp ý tốt và đổi cách làm khi người review hoặc một buổi chia sẻ chỉ ra cách tốt hơn, ví dụ giữ thay đổi nhỏ sau Community Day. | ✅ | ☐ | ☐ |
| 7 | **Giao tiếp** | Tôi hiếm khi cập nhật tiến độ trong GitHub issue, nên bạn cùng nhóm không thấy tôi đang làm gì cho đến khi PR xuất hiện. | ☐ | ☐ | ✅ |
| 8 | **Hợp tác nhóm** | Tôi đọc và làm theo báo cáo, contract của backend để giao diện khớp, và kiểm tra lại màn hình sau thay đổi của lead. Tôi vẫn có thể tham gia thảo luận nhóm nhiều hơn. | ☐ | ✅ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng admin, diễn giả và bạn cùng nhóm, đúng giờ ở các buổi lên văn phòng và sự kiện. | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Tôi gom logic giai đoạn event vào một helper có test để dashboard không hiển thị sai giai đoạn, và sửa lỗi bố cục trên điện thoại trước khi lên `develop`. | ☐ | ✅ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Landing page, nhận diện, dashboard, bộ chọn demo và giao diện sáng đều có trong sản phẩm nhóm demo. Giao diện AI job và việc phát hành frontend tự động là phần tôi chưa hoàn thành. | ☐ | ✅ | ☐ |
| 12 | **Tổng thể** | Tôi học được nhiều và có kết quả nhìn thấy được, nhưng cần cải thiện thời điểm làm việc và giao tiếp để phần việc của mình hữu ích cho nhóm hơn. | ☐ | ✅ | ☐ |

### Điều tôi làm tốt

* **Test đi cùng tính năng.** Helper giai đoạn event và mascot đều có test Vitest, nên CI bảo vệ chúng khi người khác sửa code.
* **Đọc trước khi làm.** Ở tuần 7 tôi đọc trạng thái job và contract trước, nên không tự đặt ra trạng thái mà API không bao giờ trả về.
* **Blog gắn với dự án.** Cả hai chủ đề blog đều xuất phát từ câu hỏi tôi gặp khi làm phần upload file trong web app.

### Điều tôi cần cải thiện

* **Push nhỏ và thường xuyên.** Tôi giữ landing page và dashboard trên nhánh local khoảng hai tuần, khiến PR #33 chạm tới hơn 50 file. Từ giờ tôi muốn mở pull request hai hoặc ba ngày một lần, kể cả khi tính năng chưa xong, để nhóm review từng phần nhỏ.
* **Nói ra mình đang làm gì.** Một bình luận ngắn trong GitHub issue cuối mỗi ngày làm việc ("đã xong", "tiếp theo", "đang vướng") đã có thể cho thấy tiến độ của tôi ở tuần 7 đến 10, khi chưa có commit nào.
* **Hoàn thành phần cloud của vai trò.** Trước khi kết thúc thực tập, tôi muốn tự làm trọn một lần phát hành frontend: build với `VITE_API_URL` đúng, upload lên S3, invalidate CloudFront và kiểm tra trang trên domain thật.
* **Hỏi sớm hơn.** Khi phụ thuộc vào API của bạn cùng nhóm, tôi nên xin mock response hoặc mốc thời gian ngay từ ngày đầu thay vì chờ đến khi xong.
