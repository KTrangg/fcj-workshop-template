---
title: "Worklog Tuần 10"
date: 2026-11-20
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

Trong tuần 10 (16/11/2026 đến 20/11/2026), tôi làm phần dashboard mà mỗi vai trò thấy sau khi đăng nhập (Admin, Coordinator, Judge, Mentor, Participant). AI worker cũng chuyển sang handler AWS Lambda trong tuần này, xác nhận rằng việc chấm điểm bằng AI chạy bất đồng bộ và giao diện phải theo dõi trạng thái job. Tôi đăng blog thứ hai ngày 19/11.

**Địa điểm văn phòng:** Bitexco Financial Tower, 2 Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh.

### Mục tiêu tuần 10:

* Hiểu AI worker chạy trên Lambda ảnh hưởng thế nào đến màn hình chấm điểm AI.
* Cho các dashboard theo vai trò dùng chung một layout và component, thay vì năm kiểu khác nhau.
* Hiển thị giai đoạn hiện tại của event thống nhất trên mọi dashboard.
* Làm thanh điều hướng dashboard dùng được trên điện thoại.
* Đăng Blog 2.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc bản cập nhật AI worker: handler Lambda đọc message định dạng `fcaj.ai.message.v1` từ SQS <br> - Xác nhận giao diện phải tạo job rồi poll trạng thái đến khi thành công hoặc thất bại, vì kết quả không trả về trong cùng một request | 16/11/2026 | 16/11/2026 | [Commit AI worker Lambda](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/c2646a2), [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| 3 | - Làm việc tại văn phòng <br> - Tạo các component dashboard dùng chung (card, khối số liệu, tiêu đề section) và chuyển dashboard Admin, Coordinator sang dùng chúng | 17/11/2026 | 17/11/2026 | [DashboardUI.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/dashboard/components/DashboardUI.tsx) |
| 4 | - Viết helper `eventPhase` hiển thị một banner giai đoạn theo trạng thái của event (Draft, Open, Setup, In progress, Completed, Cancelled), các mốc thời gian chỉ dùng để bổ sung thông tin <br> - Thêm unit test cho các quy tắc này | 18/11/2026 | 18/11/2026 | [eventPhase.ts](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/dashboard/components/eventPhase.ts), [Vitest](https://vitest.dev/guide/) |
| 5 | - Đăng **Blog 2: Multipart upload bỏ dở trên S3** trên AWS Study Group VN <br> - Thêm hook `useMediaQuery` và làm thanh điều hướng dashboard responsive trên màn hình nhỏ | 19/11/2026 | 19/11/2026 | [Blog 2]({{< relref "3-BlogsPosted/3.2-Blog2" >}}), [useMediaQuery.ts](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/shared/hooks/useMediaQuery.ts), [MDN matchMedia](https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia) |
| 6 | - Chuyển dashboard Judge, Mentor và các màn hình participant (chưa có team, đã có team, lời mời, chi tiết event) sang giao diện mới <br> - Chạy test frontend | 20/11/2026 | 20/11/2026 | [JudgeDashboard.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/dashboard/dashboards/JudgeDashboard.tsx) |

### Kết quả đạt được tuần 10:

* Hiểu luồng AI bất đồng bộ trên Lambda và ý nghĩa của nó với màn hình chấm điểm AI.
* Mọi dashboard theo vai trò dùng chung một layout và một bộ component trên nhánh của tôi.
* Giai đoạn event lấy từ trạng thái của event trong một helper có test, nên card không còn hiện "Registration open" khi cuộc thi đang diễn ra.
* Thanh điều hướng dùng được trên điện thoại.
* Đăng Blog 2 ngày 19/11/2026 và lên văn phòng ngày 17/11.

### Bài học rút ra:

* Gom logic giai đoạn vào một helper có test dễ hơn nhiều so với sửa cùng một phép so sánh ngày ở năm component.
* Component dùng chung giúp làm mới giao diện nhanh hơn, nhưng sau mỗi thay đổi phải kiểm tra lại mọi màn hình đang dùng nó.

<!-- [CẦN XÁC NHẬN: phần dashboard được commit ngày 25/11, hãy kiểm tra lại ngày làm, và xác nhận ngày đăng Blog 2 (19/11), rồi xóa dòng này.] -->
