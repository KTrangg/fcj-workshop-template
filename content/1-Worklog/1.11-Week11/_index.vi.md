---
title: "Worklog Tuần 11"
date: 2026-11-28
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

Tuần 11 (23/11/2026 đến 28/11/2026) là tuần tích hợp trước hạn chót dự án ngày 29/11. Tôi push phần frontend đã làm ở tuần 9 và 10 thành hai pull request, cả hai đều được lead merge: landing page và nhận diện FCAJ (PR #31), sau đó là dashboard theo vai trò, bộ chọn giai đoạn demo cho coordinator và giao diện sáng (PR #33). Sơ đồ kiến trúc AWS của nhóm được admin duyệt ngày 27/11.

**Địa điểm văn phòng:** Bitexco Financial Tower, 2 Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh.

### Mục tiêu tuần 11:

* Dọn lại nhánh landing page và merge vào `develop`.
* Merge phần làm mới dashboard cùng một cách để trình bày mọi giai đoạn event khi demo.
* Kiểm tra lại frontend sau khi lead nối AI Assist với AI job API.
* Hiểu phần frontend trong kiến trúc AWS v3 đã được duyệt.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Sửa hai lỗi bố cục trước khi mở PR: logo bị lặp ở trang đăng nhập trên desktop và footer bị cắt trên điện thoại <br> - Chạy test và build trên nhánh `feature/fe-fcaj-landing-mascot` | 23/11/2026 | 23/11/2026 | [LoginPage.tsx](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/front-end/src/seal-web/src/features/auth/LoginPage.tsx) |
| 3 | - Push phần landing page (bố cục mới, mascot hải cẩu, nền lấp lánh, nút cuộn, logo và favicon hải cẩu, footer FCAJ, trang Our Team và About) <br> - PR #31 được merge vào `develop` | 24/11/2026 | 24/11/2026 | [Commit landing page](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/e4351f3), [Merge PR #31](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/237d654) |
| 4 | - Làm việc tại văn phòng <br> - Push `feature/fe-dashboard-ui` gồm bốn commit: làm mới dashboard theo vai trò và điều hướng responsive, dữ liệu demo với các mốc vòng đời event và đề thi, bộ chọn **Demo phases** cho coordinator, và giao diện sáng có thể chuyển đổi <br> - PR #33 được merge vào `develop` | 25/11/2026 | 25/11/2026 | [Commit dashboard](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/4aa5774), [Commit dữ liệu demo](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/6d49576), [Commit bộ chọn demo](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/16baf71), [Commit giao diện sáng](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/4e77ebc), [Merge PR #33](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/3760f17) |
| 5 | - Lead nối màn hình AI Assist với AI job API bất đồng bộ và thêm các đợt demo từ đăng ký đến trao giải <br> - Pull `develop` và kiểm tra dashboard cùng bộ chọn giai đoạn demo của tôi vẫn chạy đúng với các thay đổi này trước khi lên `main` | 26/11/2026 | 26/11/2026 | [AI Assist qua job API](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/83d19b6), [Demo waves](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/c1eebd8), [Tích hợp vào main](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/c0f469a) |
| 6 | - Làm việc tại văn phòng <br> - Admin duyệt sơ đồ kiến trúc AWS v3 của nhóm <br> - Đọc đường đi của frontend trong sơ đồ: Route 53, CloudFront với AWS WAF và chứng chỉ ACM, bucket web S3 private, và đường `origin` riêng tới ALB cho API | 27/11/2026 | 27/11/2026 | [Kiến trúc AWS v3](https://github.com/nhatnhm1405/fcaj-hackathon-system/blob/main/docs/architecture/seal-aws-architecture-v3.drawio), [Commit kiến trúc](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/52d4233) |
| 7 | - Đọc README mới với phần tổng quan sản phẩm và hướng dẫn triển khai AWS v3 (PR #57), tập trung vào cách bản build web được upload và phục vụ | 28/11/2026 | 28/11/2026 | [README mới](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/ad6d71f), [Merge PR #57](https://github.com/nhatnhm1405/fcaj-hackathon-system/commit/259bbe8) |

### Kết quả đạt được tuần 11:

* Hai pull request frontend được merge vào `develop`: PR #31 (landing page và nhận diện) và PR #33 (dashboard, giai đoạn demo, giao diện sáng).
* Coordinator có thể chuyển event demo qua các mốc Draft, Open, Setup, Contest, Scoring and Results, Completed và Cancelled ngay trên giao diện, giúp phần trình bày demo dễ hơn.
* Phần frontend được kiểm tra lại sau thay đổi AI Assist và demo waves, và lên `main` ngày 26/11.
* Hiểu phần frontend trong kiến trúc đã được duyệt.
* Lên văn phòng ngày 25/11 và 27/11.

### Bài học rút ra:

* Để code trên nhánh local suốt hai tuần khiến PR cuối rất lớn (riêng phần theme đã hơn 30 file). Nếu push PR nhỏ vài ngày một lần thì review dễ hơn nhiều.
* Bộ chọn demo là tính năng frontend nhưng vẫn cần dữ liệu seed và endpoint ở backend. Tôi phải đọc và viết thêm một ít code Spring Boot để nó chạy được.

<!-- [CẦN XÁC NHẬN: kiểm tra thứ 2 và thứ 7, rồi xóa dòng này.] -->
