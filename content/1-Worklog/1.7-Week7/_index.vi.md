---
title: "Worklog Tuần 7"
date: 2026-10-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

Tuần thực tập thứ 7 (26/10/2026 đến 31/10/2026) là Tuần 2 của dự án FCAJ Hackathon System. Nhóm chuyển từ proposal sang giai đoạn triển khai, và phần việc frontend của tôi được giao trong [Issue #12](https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/12). Phần lớn thời gian tuần này tôi dành để đọc những gì Backend 1 đã chuẩn bị cho AI job, để giao diện đi theo đúng các trạng thái đó.

**Địa điểm văn phòng:** Bitexco Financial Tower, 2 Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh.

### Mục tiêu tuần 7:

* Chia Issue #12 thành các việc frontend nhỏ hơn: giao diện AI job, tích hợp API bằng mock data, host trên S3 + CloudFront.
* Hiểu API AI job và các trạng thái job mà Backend 1 đã làm trong bản mock local.
* Đọc contract của AI job để biết kết quả thành công và thất bại trông như thế nào.
* Lên văn phòng và tham dự FCAJ Community Day.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nhận [Issue #12](https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/12) từ lead <br> - Chia thành ba phần: giao diện tạo job, hiển thị trạng thái và kết quả, tích hợp với Backend 1 (dùng mock data khi API chưa sẵn sàng), triển khai lên S3 + CloudFront cùng Backend 2 | 26/10/2026 | 26/10/2026 | [Issue #12](https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/12), [Issue #11 (Lead)](https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/11) |
| 3 | - Làm việc tại văn phòng <br> - Đọc báo cáo của Backend 1 về AI job mock local: ba route (tạo job, xem trạng thái, xem kết quả) và luồng trạng thái `PENDING_DISPATCH` → `QUEUED` → `SUCCEEDED` hoặc `FAILED` <br> - Ghép các trạng thái này với bốn trạng thái giao diện đã ghi ở tuần 6 (chờ, đang xử lý, thành công, thất bại) | 27/10/2026 | 27/10/2026 | [Báo cáo local mock job](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/docs/report/local-mock-job-completion-2026-10-27.md) |
| 4 | - Làm việc tại văn phòng <br> - Pull commit bàn giao của Backend 1 (backend chuyển sang `fcaj-api`, có AI job lưu bền và mock worker) và kiểm tra frontend vẫn build và chạy test được <br> - Ghi chú các route job yêu cầu đăng nhập và CSRF token, nên frontend phải gửi kèm cookie phiên và token ở mỗi request | 28/10/2026 | 28/10/2026 | [Commit bàn giao backend](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/bab44e5), [Vitest](https://vitest.dev/guide/) |
| 5 | - Đọc contract `ai-job-v1` và các ví dụ (`job.json`, `success.json`, `failure.json`) <br> - Liệt kê các trường mà màn hình kết quả cần (điểm theo tiêu chí, nhận xét) và các mã lỗi cần thông báo dễ hiểu | 29/10/2026 | 29/10/2026 | [AI job contract v1](https://github.com/nhatnhm1405/fcaj-hackathon-system/tree/main/docs/contracts/ai-job-v1) |
| 6 | - Phác thảo khung chấm điểm AI với mock data cho bốn trạng thái <br> - Ghi lại câu hỏi cho Backend 1: giao diện nên poll trạng thái bao lâu một lần, và hiển thị gì khi worker tắt khiến job nằm chờ mãi | 30/10/2026 | 30/10/2026 | [Issue #12](https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/12), [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 7 | - Tham dự AWS First Cloud AI Journey Community Day 2026 tại Bitexco | 31/10/2026 | 31/10/2026 | [Event 3]({{< relref "4-EventParticipated/4.3-Event3" >}}) |

### Kết quả đạt được tuần 7:

* Chuyển Issue #12 thành danh sách việc frontend có thứ tự rõ ràng: làm giao diện với mock data trước, sau đó nối API thật, cuối cùng là hosting.
* Hiểu các route và luồng trạng thái của AI job, ghép mỗi trạng thái backend với một trạng thái giao diện.
* Biết giao diện cần xử lý những trường kết quả và mã lỗi nào, dựa trên contract chung.
* Xác nhận frontend vẫn build sau bản bàn giao của Backend 1, và ghi chú yêu cầu đăng nhập cùng CSRF cho request job.
* Lên văn phòng ngày 27/10 và 28/10, tham dự Community Day ngày 31/10.

### Bài học rút ra:

* Trạng thái trên giao diện nên lấy từ trạng thái backend chứ không phải từ cảm tính. Đọc luồng trạng thái trước giúp tôi không tự đặt ra những trạng thái mà API không bao giờ trả về.
* Job nằm ở `PENDING_DISPATCH` khi worker tắt là chuyện bình thường, nên giao diện cần một thông báo chờ rõ ràng thay vì vòng xoay loading không dừng.

<!-- [CẦN XÁC NHẬN: kiểm tra thứ 5 và thứ 6 có đúng việc bạn đã làm không, thêm link bản phác thảo hoặc ghi chú nếu có, rồi xóa dòng này.] -->
