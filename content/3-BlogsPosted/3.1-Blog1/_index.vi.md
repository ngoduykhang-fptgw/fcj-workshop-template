---
title: "Blog 1"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS FAULT INJECTION SERVICE: NÂNG CAO KHẢ NĂNG CHỊU LỖI THÔNG QUA CHAOS ENGINEERING CÓ KIỂM SOÁT

![Blog 1](/fcj-workshop-template/images/Blog1.jpg)

**Ngày đăng:** 25/12/2026

**Nền tảng đăng tải:** AWS Study Group (Facebook Group)

**Đóng góp của nhóm:** Tôi tham gia nghiên cứu chủ đề và xây dựng nội dung bài viết cùng các thành viên trong nhóm. Hoàng Nguyễn, một thành viên trong nhóm, là người đăng bài viết hoàn chỉnh lên AWS Study Group.

## 1. Giới thiệu

Trong các hệ thống phân tán, những sự cố bất ngờ như instance bị lỗi, băng thông mạng suy giảm hoặc độ trễ cơ sở dữ liệu tăng cao có thể ảnh hưởng trực tiếp đến trải nghiệm người dùng và khả năng cung cấp dịch vụ.

Các phương pháp kiểm thử chức năng truyền thống giúp xác minh ứng dụng có thực hiện đúng logic nghiệp vụ hay không. Tuy nhiên, chúng không phải lúc nào cũng đánh giá được cách hạ tầng và ứng dụng phản ứng khi xảy ra sự cố.

AWS Fault Injection Service (AWS FIS) là một dịch vụ được AWS quản lý, cho phép thực hiện các thử nghiệm mô phỏng lỗi trên những workload chạy trên AWS. Đây là một công cụ cốt lõi để triển khai Chaos Engineering – phương pháp chủ động tạo ra các sự cố có kiểm soát nhằm phát hiện điểm yếu trong kiến trúc trước khi chúng ảnh hưởng đến người dùng.

## 2. Kiến trúc tổng thể

Một thử nghiệm AWS FIS thường bao gồm các thành phần sau:

- **Experiment Template:** Xác định các hành động thử nghiệm, tài nguyên mục tiêu và điều kiện dừng.
- **AWS Fault Injection Service:** Điều phối và thực thi các kịch bản mô phỏng sự cố đã lựa chọn.
- **Tài nguyên mục tiêu:** Các tài nguyên AWS được chọn để thử nghiệm, chẳng hạn như Amazon EC2 instances.
- **AWS Identity and Access Management (IAM) Role:** Cung cấp cho AWS FIS những quyền cần thiết để thực hiện thử nghiệm. Các quyền cần tuân theo nguyên tắc least privilege.
- **Amazon CloudWatch:** Thu thập metrics và theo dõi hoạt động của hệ thống trong quá trình thử nghiệm. CloudWatch Alarm cũng có thể được cấu hình làm điều kiện dừng.

Luồng hoạt động tổng quát:

**Experiment Template → AWS FIS → Tài nguyên mục tiêu → Amazon CloudWatch Monitoring**

Kiến trúc này cho phép nhóm kỹ thuật chủ động tạo ra các sự cố có kiểm soát, đồng thời quan sát cách hệ thống phản ứng.

## 3. Quy trình thực hiện

Một thử nghiệm AWS FIS cơ bản có thể được triển khai theo các bước sau:

1. **Xác định trạng thái hoạt động bình thường (Steady State):** Xác định trạng thái vận hành thông thường của hệ thống và lựa chọn các metrics cần theo dõi, chẳng hạn như latency và error rate.
2. **Đặt giả thuyết (Hypothesis):** Xác định hành vi mà hệ thống được kỳ vọng sẽ duy trì. Ví dụ: ứng dụng vẫn có thể truy cập được sau khi một EC2 instance bị dừng.
3. **Cấu hình Experiment Template:** Lựa chọn các actions, tài nguyên mục tiêu và điều kiện dừng cho thử nghiệm.
4. **Thực thi và giám sát:** Chạy thử nghiệm và quan sát các metrics của hệ thống thông qua những công cụ giám sát như Amazon CloudWatch.
5. **Đánh giá kết quả:** So sánh hành vi thực tế với giả thuyết ban đầu, xác định điểm yếu và thực hiện cải thiện trước khi lặp lại thử nghiệm.

Quy trình này giúp nhóm kỹ thuật đánh giá liệu hệ thống có duy trì được mức dịch vụ kỳ vọng khi xảy ra sự cố hay không.

## 4. Lựa chọn môi trường: Test hay Production?

Việc lựa chọn môi trường phù hợp đóng vai trò quan trọng khi thực hiện các thử nghiệm mô phỏng lỗi.

### Môi trường Test, Staging hoặc QA

Môi trường không phải production thường là lựa chọn phù hợp để bắt đầu vì giảm nguy cơ ảnh hưởng đến người dùng thực tế.

Môi trường này có thể được sử dụng để:

- Làm quen với AWS FIS và cách cấu hình thử nghiệm.
- Kiểm tra Experiment Template và CloudWatch Alarm.
- Phát hiện các vấn đề tiềm ẩn trước khi thực hiện thử nghiệm trên production.

Tuy nhiên, môi trường kiểm thử có thể khác production về quy mô, workload và lưu lượng truy cập. Vì vậy, kết quả thử nghiệm có thể chưa phản ánh đầy đủ hành vi thực tế của hệ thống production.

### Môi trường Production

Thử nghiệm trên production cung cấp góc nhìn thực tế hơn về cách hệ thống hoạt động dưới workload và lưu lượng người dùng thật.

Tuy nhiên, chỉ nên triển khai khi đã chuẩn bị đầy đủ các biện pháp bảo vệ cần thiết, bao gồm:

- Hệ thống giám sát và cảnh báo đáng tin cậy.
- Quy trình rollback và khôi phục phù hợp.
- Sự phê duyệt và phối hợp với các bên liên quan.
- Khung thời gian thử nghiệm có lưu lượng thấp và đội ngũ trực sẵn sàng xử lý sự cố.

Môi trường cần được lựa chọn dựa trên mục tiêu thử nghiệm và khả năng kiểm soát rủi ro của nhóm.

## 5. Ứng dụng thực tế và lưu ý triển khai

AWS FIS có thể hỗ trợ nhiều tình huống kiểm thử khả năng chịu lỗi trong thực tế, chẳng hạn như:

- Xác minh Auto Scaling có phản ứng phù hợp khi một instance không còn khả dụng hay không.
- Đo lường thời gian failover của cơ sở dữ liệu.
- Kiểm tra mức độ kịp thời của các cảnh báo giám sát khi hệ thống xuất hiện trạng thái bất thường.
- Thực hành quy trình ứng phó sự cố thông qua các kịch bản mô phỏng lỗi có kiểm soát.

Trong quá trình triển khai, cần chú ý đến các yếu tố an toàn:

- Cấu hình CloudWatch Alarm làm điều kiện dừng (Stop Condition) khi phù hợp.
- Giới hạn phạm vi ảnh hưởng (Blast Radius) bằng cách chỉ chọn những tài nguyên thực sự cần thiết.
- Sử dụng resource tags để xác định và lựa chọn chính xác các tài nguyên mục tiêu.
- Lưu lại báo cáo và kết quả thử nghiệm để phục vụ việc phân tích sau này.
- Chuẩn bị trước quy trình khôi phục. Việc dừng một thử nghiệm AWS FIS không đồng nghĩa với việc mọi tài nguyên bị ảnh hưởng đều tự động trở về trạng thái ban đầu; do đó, vẫn có thể cần khôi phục thủ công hoặc bằng cơ chế tự động.

Những lưu ý này giúp nhóm thực hiện thử nghiệm có kiểm soát và giảm nguy cơ gây ra các tác động ngoài dự kiến.

## 6. Kết luận

AWS Fault Injection Service cung cấp một phương pháp thiết thực để chủ động kiểm tra khả năng chịu lỗi của hệ thống thông qua các thử nghiệm mô phỏng sự cố có kiểm soát. Thay vì chờ đến khi sự cố xảy ra mới phát hiện điểm yếu, nhóm kỹ thuật có thể áp dụng Chaos Engineering để đánh giá cách hệ thống phản ứng trong những tình huống lỗi khác nhau.

Một cách tiếp cận hợp lý là bắt đầu với những thử nghiệm đơn giản, tìm hiểu dịch vụ và các biện pháp bảo vệ, sau đó mở rộng phạm vi khi kinh nghiệm của nhóm tăng lên. Việc sử dụng kết quả thử nghiệm làm cơ sở giúp nhóm đưa ra những cải tiến có căn cứ, thay vì chỉ dựa vào các giả định trên thiết kế lý thuyết.

## Bài viết đã đăng

Bài viết được đăng tải trên AWS Study Group bởi Hoàng Nguyễn, một thành viên trong nhóm.

[Xem bài viết trên Facebook](https://web.facebook.com/groups/awsstudygroupfcj/permalink/2382576232507335/?rdid=AJsGSGAEqwwkr5JE)

<!-- Thêm hình ảnh bài viết hoặc sơ đồ kiến trúc tại đây. -->

## Tài liệu tham khảo

- [AWS Fault Injection Service - What is AWS FIS?](https://docs.aws.amazon.com/fis/latest/userguide/what-is.html#AWS)
