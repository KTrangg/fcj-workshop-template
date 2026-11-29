---
title: "Chia sẻ, đóng góp ý kiến"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Đây là cảm nhận cá nhân của tôi về chương trình First Cloud AI Journey tính đến ngày 29/11/2026, viết từ góc nhìn của một bạn làm frontend vốn có rất ít kinh nghiệm cloud trước khi tham gia.

### Đánh giá chung

**1. Môi trường làm việc**

Làm việc ở tầng 26 tòa Bitexco cho tôi cảm giác khác hẳn khi học ở trường. Thấy các bạn thực tập khác và nhân viên AWS làm việc xung quanh khiến tôi nghiêm túc hơn với phần việc của mình. Những ngày lên văn phòng, tôi thường dành buổi sáng đọc báo cáo của nhóm và buổi chiều để code. Tôi nhận ra ngày lên văn phòng hiệu quả nhất là khi bạn cùng nhóm cũng có mặt, vì cả nhóm nhìn chung một màn hình và giải quyết câu hỏi trong vài phút thay vì một chuỗi tin nhắn dài.

**2. Sự hỗ trợ của mentor và admin**

Admin trả lời câu hỏi nhanh và tài liệu lab FCJ đủ chi tiết để tự làm theo. Buổi góp ý kiến trúc trước khi được duyệt ngày 27/11 là lúc tôi thấy rõ sự hỗ trợ nhất, vì nó biến sơ đồ của nhóm từ một bản vẽ thành thứ cả nhóm hiểu giống nhau. Riêng phần frontend, tôi chủ yếu học từ tài liệu AWS và các ghi chú hạ tầng do bạn cùng nhóm viết.

**3. Sự phù hợp giữa công việc và chuyên ngành học**

Rất phù hợp. Kỹ thuật Phần mềm dạy tôi cách xây một ứng dụng. FCAJ cho tôi thấy chuyện xảy ra sau đó: bản build đi đâu, được cache thế nào, ai được đọc bucket, và vì sao URL của API phải biết trước lúc build. Đây là những câu hỏi tôi sẽ không bao giờ gặp trong một đồ án chạy trên `localhost`.

**4. Cơ hội học hỏi và phát triển kỹ năng**

Các lab ở tuần 1 đến 4 cho tôi vốn từ. Dự án cho tôi lý do. Tôi chỉ thật sự hiểu Origin Access Control của CloudFront khi phải giải thích vì sao bucket web của nhóm vẫn để private. Viết blog cũng là một kỹ năng tôi không ngờ được luyện: giải thích một tính năng AWS trong một bài ngắn buộc tôi đối chiếu từng ý với tài liệu.

**5. Văn hóa và tinh thần đồng đội**

Nhóm tôi làm việc chủ yếu qua GitHub. Lead viết issue rõ ràng với mục tiêu, việc cần làm và dòng "hoàn thành khi", nên tôi dễ biết mình được kỳ vọng gì. Các bạn backend viết báo cáo sau mỗi lần bàn giao, và đọc chúng là cách tôi giữ giao diện khớp với API. Tôi học được rằng một ghi chú nằm trong repository thường hữu ích hơn một tin nhắn nhanh rồi trôi mất.

**6. Chính sách và quyền lợi thực tập**

Lịch linh hoạt giúp tôi cân bằng giữa ngày lên văn phòng và việc học ở trường. Các sự kiện như Buildrathon Kickoff cùng CMC Global và Community Day là quyền lợi thật sự mà một kỳ thực tập thông thường khó có.

### Một số câu hỏi khác

**Điều bạn hài lòng nhất trong thời gian thực tập?**
Thấy PR landing page và dashboard được merge cùng tuần với lúc kiến trúc của nhóm được duyệt. Đó là lần đầu phần giao diện tôi làm trở thành một phần của hệ thống chạy trên AWS, không chỉ trên laptop của mình.

**Mức độ hài lòng chung của bạn về kỳ thực tập?**
Hài lòng. Các bài lab, các sự kiện và cơ hội đưa dự án của nhóm lên AWS đều xứng đáng với thời gian bỏ ra. Điều tôi chưa hài lòng là tốc độ làm việc của chính mình ở giữa dự án, nhưng đó là vấn đề của tôi chứ không phải của chương trình.

**Chương trình nên cải thiện điều gì cho các bạn thực tập sau?**
Thêm hướng dẫn cho các vai trò không phải hạ tầng. Phần lớn lab tập trung vào mạng và compute, điều đó quan trọng, nhưng thành viên frontend hay AI cũng cần biết phần của mình được triển khai ra sao. Một lab ngắn host single page app trên S3 + CloudFront kèm pipeline CI sẽ giúp các vai trò này rất nhiều.

**Bạn có giới thiệu chương trình cho bạn bè không?**
Có, với những bạn quen tự học và dám hỏi. Chương trình cho tài liệu tốt, trải nghiệm AWS thật và các sự kiện truyền cảm hứng, nhưng không cầm tay chỉ việc. Bạn nào chờ được giao từng bước sẽ nhận được ít hơn nhiều.

### Đề xuất và mong muốn

* Một buổi kiểm tra giữa kỳ ngắn cho mỗi nhóm, admin xem bảng công việc và hỏi từng thành viên đã làm gì, đang vướng gì. Việc này có thể phát hiện sớm hai tuần 7 và 8 chậm của chính tôi.
* Một danh sách các mẫu thường gặp trong dự án (host SPA, upload bằng presigned URL, job bất đồng bộ với SQS) kèm link tới lab FCJ tương ứng, để các nhóm không phải tự tìm hiểu lại cùng một vấn đề.
* Tôi muốn tiếp tục học AWS sau chương trình và quay lại các sự kiện FCAJ sau này với tư cách người tham dự.
