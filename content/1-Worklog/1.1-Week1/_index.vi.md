---
title: "Worklog Tuần 1"
date: 2026-09-18
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Làm quen với chương trình FCAJ, nội quy thực tập và lộ trình học 12 tuần.
* Giải thích được các khái niệm cốt lõi của cloud và cách tổ chức hạ tầng toàn cầu của AWS.
* Bảo vệ tài khoản AWS bằng MFA và IAM thay vì làm việc bằng root user.
* Thiết lập cảnh báo chi phí với AWS Budgets trước khi bắt đầu làm lab.
* Biết cách mở một support case và hiểu các trụ cột Well-Architected dùng để làm gì.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc nội quy thực tập FCAJ (chuyên cần, giờ làm, check-in văn phòng) <br> - Tìm hiểu điện toán đám mây, lợi ích và mô hình trả theo mức dùng | 14/09/2026 | 14/09/2026 | [Nội quy FCAJ](https://hcm-rules.awsfcaj.com/), [Module 01-01](https://www.youtube.com/watch?v=HxYZAK1coOI), [01-02](https://www.youtube.com/watch?v=IK59Zdd1poE), [01-03](https://www.youtube.com/watch?v=HSzrWGqo3ME), [First Cloud Journey](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Tìm hiểu Region, Availability Zone, Edge Location <br> - So sánh ba cách làm việc với AWS: Console, CLI, SDK <br> - Tổng quan về tối ưu chi phí và Well-Architected Framework | 15/09/2026 | 15/09/2026 | [Module 01-04](https://www.youtube.com/watch?v=pjr5a-HYAjI), [01-05](https://www.youtube.com/watch?v=2PQYqH_HkXw), [01-06](https://www.youtube.com/watch?v=IY61YlmXQe8), [01-07](https://www.youtube.com/watch?v=Hku7exDBURo), [AWS Global Infrastructure](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/global-infrastructure.html) |
| 4 | - **Lab 01:** tạo tài khoản AWS, bật MFA, tạo admin group và IAM user, tìm hiểu các kênh hỗ trợ tài khoản | 16/09/2026 | 16/09/2026 | [FCJ Lab01](https://000001.awsstudygroup.com/), [Lab01-01](https://www.youtube.com/watch?v=waR5S_lljrk), [01-02](https://www.youtube.com/watch?v=1dG5xutGbr4), [01-03](https://www.youtube.com/watch?v=b9pK1oG534Q), [01-04](https://www.youtube.com/watch?v=69iKhwI7k2Y), [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 5 | - **Lab 07:** tạo Cost budget, Usage budget, RI và Savings Plans budget <br> - Dọn dẹp các budget mẫu | 17/09/2026 | 17/09/2026 | [FCJ Lab07](https://000007.awsstudygroup.com/), [Lab07-01](https://www.youtube.com/watch?v=_a09nLVw6Sg), [07-02](https://www.youtube.com/watch?v=sd_KCcZOou0), [07-03](https://www.youtube.com/watch?v=kkcdRBRnxl4), [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| 6 | - **Lab 09:** so sánh các gói AWS Support và loại case, thực hành tạo support case <br> - Ôn lại sáu trụ cột Well-Architected và tổng kết tuần | 18/09/2026 | 18/09/2026 | [FCJ Lab09](https://000009.awsstudygroup.com/), [Lab09-01](https://www.youtube.com/watch?v=4FDcK0_kbfY), [09-02](https://www.youtube.com/watch?v=BAEh-_RzmNg), [AWS Support plans](https://aws.amazon.com/premiumsupport/plans/), [Well-Architected pillars](https://docs.aws.amazon.com/wellarchitected/latest/framework/the-pillars-of-the-framework.html) |

### Kết quả đạt được tuần 1:

* Hoàn thành Module 01 (bài giảng và Lab 01, 07, 09), mỗi chủ đề có một file ghi chú riêng.
* Tài khoản AWS sẵn sàng cho các lab tiếp theo: root user có MFA, IAM user cho công việc hằng ngày và cảnh báo chi phí.
* Nắm các khối nền tảng của AWS (Region, AZ, Edge Location) và vai trò của Console, CLI, SDK.
* Biết nơi tìm trợ giúp (AWS Support, tài liệu FCJ, nhóm AWS Study Group) khi lab gặp lỗi.

### Bài học rút ra:

* Root user chỉ nên dùng cho một vài việc quản lý tài khoản. Làm lab hằng ngày bằng IAM user có MFA an toàn hơn.
* Budget chỉ gửi cảnh báo, không tự dừng chi phí. Sau mỗi lab tôi vẫn phải tự dọn tài nguyên.
