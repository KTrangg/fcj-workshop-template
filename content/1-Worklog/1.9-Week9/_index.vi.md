---
title: "Worklog Tuần 9"
date: 2026-11-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

Trong tuần 9 (09/11/2026 đến 13/11/2026), pipeline phát hành của Issue #14 được merge và CI bắt đầu test, build frontend ở mỗi lần push lên `develop`. Về phần mình, tôi bắt đầu làm mới giao diện web app cho FCAJ, trước tiên là trang landing. Phần việc này nằm trên nhánh local của tôi và được push lên ở tuần 11.

### Mục tiêu tuần 9:

* Đồng bộ bản local với `develop` sau khi merge pipeline phát hành và đảm bảo frontend vẫn qua CI.
* Hiểu job CI mới làm gì với bản build frontend.
* Bắt đầu landing page FCAJ: bỏ các phần cũ của SEAL, thêm nhận diện mới và một mascot.
* Cập nhật trang Our Team và About theo dự án FCAJ.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - PR #24 (phát hành AWS của Issue #14) được merge vào `develop` <br> - Pull `develop` và chạy test, build frontend trên máy trước khi làm giao diện mới | 09/11/2026 | 09/11/2026 | [Merge commit PR #24](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3e2a5c2), [Vitest](https://vitest.dev/guide/) |
| 3 | - Xem lại landing page và liệt kê phần cần bỏ: About, Sponsors, lời kêu gọi cuối trang và phần mô tả Events, timeline cũ <br> - Lên hướng cho một landing page gọn hơn với tên FCAJ và mascot hải cẩu | 10/11/2026 | 10/11/2026 | [LandingPage.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/landing/LandingPage.tsx) |
| 4 | - Đọc tài liệu CI mới: mỗi lần push `develop`, job `frontend` chạy test, build app và lưu `dist` thành artifact, sau đó job image chờ cả job backend và frontend thành công | 11/11/2026 | 11/11/2026 | [CI develop image build](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/docs/ci-develop-image-build.md), [Commit CI](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/ff36d57) |
| 5 | - Làm mascot hải cẩu có tương tác (vuốt ve, nhấc lên và ném đi được) và nền lấp lánh cho landing page <br> - Viết một test Vitest nhỏ cho mascot | 12/11/2026 | 12/11/2026 | [SealMascot.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/landing/SealMascot.tsx), [MDN Pointer events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events) |
| 6 | - Cập nhật trang Our Team với thành viên, vai trò và avatar lấy từ GitHub, trang About theo dự án FCAJ <br> - Dùng mặt hải cẩu làm logo và favicon của trang | 13/11/2026 | 13/11/2026 | [TeamPage.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/landing/TeamPage.tsx) |

### Kết quả đạt được tuần 9:

* Nhánh local đã cập nhật theo pipeline phát hành, frontend qua test và build.
* Hiểu rằng CI giờ kiểm tra frontend ở mỗi lần push, nên một test lỗi sẽ chặn bước build image của cả nhóm.
* Hoàn thành bản đầu của landing page mới, mascot, trang Our Team và About trên nhánh của mình.
* Các thay đổi này sau đó được push và merge trong PR #31 (xem [tuần 11]({{< relref "1-Worklog/1.11-Week11" >}})).

### Bài học rút ra:

* Vì CI chạy test frontend cho cả nhóm, tôi nên chạy `npm test` trước khi push chứ không phải sau.
* Một chi tiết vui như mascot vẫn cần có test và không được che nội dung chính của trang.

<!-- [CẦN XÁC NHẬN: phần landing page được commit ngày 24/11, hãy kiểm tra lại những ngày bạn thật sự làm trong tuần này, rồi xóa dòng này.] -->
