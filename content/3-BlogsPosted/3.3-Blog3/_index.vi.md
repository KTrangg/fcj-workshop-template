---
title: "Blog 3 (Blog nhóm) - Path-based routing với ALB"
date: 2026-11-19
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

### Thông tin bài đăng

- **Tác giả:** Nguyễn Huỳnh Minh Nhật (SE200024), bạn cùng nhóm trong dự án FCAJ Hackathon System
- **Tóm tắt và nhận xét cá nhân:** Nguyễn Huỳnh Khánh Trang (SE200942)
- **Ngày đăng:** 19/11/2026
- **Nhóm:** AWS Study Group VN
- **Ghi nhận:** Đưa vào báo cáo dưới dạng blog nhóm
- **Bài gốc:** [Xem trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2340611743370451)
- **Hashtag:** #AWS #LoadBalancing #ApplicationLoadBalancer #EC2 #AutoScaling #CloudWatch #AWSStudyGroupVN

### Người xem sản phẩm và người đặt hàng vào giờ cao điểm như săn sale có nên dùng chung một nhóm backend?

Ở bài trước, tác giả bàn về chuyện website đã có Load Balancer và thêm EC2 nhưng vẫn chậm vì nghẽn ở database. Lần này, bài viết nhìn từ một góc khác: khi nhiều người cùng săn sale, có người chỉ xem sản phẩm, có người đang đặt hàng, liệu hai loại request này có nên được xử lý chung trên một nhóm backend?

**Bài toán:** Một website bán hàng mở chương trình giảm giá, người dùng cùng vào xem sản phẩm, tải lại trang, rồi bấm đặt hàng. Lượng truy cập tăng nhưng không phải request nào cũng làm cùng một việc: có người chỉ xem giá, có người đang tạo đơn. Nếu cả hai đều được xử lý trên cùng một nhóm backend đang bận, người đã chọn được món hàng cũng có thể phải chờ lâu ở bước đặt mua. Vậy ngoài việc thêm máy, liệu có thể tách hai luồng này ra để cấp tài nguyên theo từng nhu cầu không?

Thử xét một mô hình giả định: phía trước vẫn là một Application Load Balancer (ALB), nhưng phía sau có hai nhóm EC2 riêng. Nhóm **Danh mục** xử lý việc xem sản phẩm, nhóm **Đơn hàng** xử lý việc tạo và xem đơn. Mỗi nhóm trong hình có hai EC2 để minh họa, chưa phải số máy được tính toán từ tải thực tế.

![Người dùng gửi request HTTPS tới ALB. Listener rule đưa /products/* tới target group Catalog và /orders/* tới target group Orders, mặc định trả 404.](/images/3-BlogsPosted/blog3-alb-path-routing.png)

#### Một ALB thì làm sao biết request cần vào nhóm nào?

ALB có thể định tuyến dựa trên đường dẫn URL, gọi là path-based routing. Chẳng hạn request `/products/123` được chuyển đến nhóm Danh mục, còn `/orders/create` được chuyển đến nhóm Đơn hàng. Cùng một website, người dùng vẫn truy cập qua một ALB, nhưng request được đưa đến nhóm backend xử lý chức năng tương ứng.

Trên AWS Console, ta cấu hình bằng listener rules. Listener HTTPS ở cổng 443 nhận request, rule có điều kiện `/products/*` thì forward tới target group Danh mục, rule `/orders/*` thì forward tới target group Đơn hàng. Target group hiểu đơn giản là nhóm các backend nhận request. ALB chọn nhóm theo rule, rồi phân phối request tới target trong nhóm đó.

Có một chi tiết dễ nhầm: priority của rule là thứ tự kiểm tra điều kiện, số nhỏ được xét trước. Nó không có nghĩa request đặt hàng sẽ được xử lý nhanh hơn request xem sản phẩm. Với ví dụ này, nếu không khớp rule nào thì có thể cấu hình default action trả 404. Ứng dụng thật cần chọn cách xử lý mặc định phù hợp với các đường dẫn còn lại.

#### Vậy tách ra thì được gì?

Giả sử nhóm Danh mục bận vì nhiều người liên tục xem sản phẩm, ta có thể bổ sung EC2 cho riêng nhóm đó, thay vì tăng cả các máy xử lý đơn hàng. Nếu sau này cấu hình Auto Scaling, mỗi nhóm chức năng có thể dùng Auto Scaling group và chính sách riêng. Đây là phần cần thiết kế thêm, không phải cứ tạo hai target group là ALB tự tăng số máy.

#### Giới hạn của việc tách

- Việc tách phải có ở cả phía ứng dụng. Nếu cùng đăng ký các EC2 đang chạy toàn bộ backend vào hai target group, tài nguyên xử lý vẫn là những máy đó. Chỉ đổi rule không tự chia một backend thành hai phần độc lập.
- Tách nhóm cũng chưa bảo đảm lúc săn sale ai đặt hàng cũng thành công. Nếu hai nhóm vẫn phụ thuộc vào cùng một database hoặc một dịch vụ đang quá tải, chúng vẫn có thể ảnh hưởng lẫn nhau. Những việc như kiểm tra tồn kho, tránh tạo đơn trùng khi người dùng bấm lại cũng cần được xử lý ở phía ứng dụng và dữ liệu.
- Nhiều nhóm backend hơn đồng nghĩa phải quản lý thêm deployment, cấu hình và tài nguyên. Với website nhỏ, chưa có vấn đề tải rõ ràng, việc tách sớm có thể khiến vận hành phức tạp hơn mà chưa mang lại lợi ích tương xứng.

#### Cách kiểm chứng

Tác giả đề xuất thử hai kịch bản: chỉ tăng request xem sản phẩm, rồi giữ luồng đó và gửi thêm request tạo đơn. Quan sát `TargetResponseTime`, `HTTPCode_Target_5XX_Count` theo từng target group, kết hợp log ứng dụng và số request tạo đơn thành công. Bài viết mới phân tích mô hình, chưa có kết quả load test.

Câu hỏi tác giả để lại cho người đọc: nếu website bắt đầu chậm trong giờ cao điểm, bạn sẽ ưu tiên thêm máy cho cả backend hay tìm xem chức năng nào đang tạo ra phần lớn tải trước?

### Điều tôi rút ra từ bài viết

Ở vai trò frontend trong nhóm, tôi thấy ý về default action rất hữu ích. Trong dự án, web app là single-page app trên CloudFront, chỉ có API đi qua ALB. Bài viết nhắc tôi rằng mọi đường dẫn trình duyệt gọi đều phải khớp với một rule nào đó, và frontend nên hiển thị thông báo rõ ràng khi request rơi vào default action thay vì tới được backend.

### Nguồn tham khảo

- [Listener rules for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-rules.html)
- [Condition types for listener rules: Path conditions](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html#path-conditions)
- [CloudWatch metrics for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [Use Elastic Load Balancing with EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html)
