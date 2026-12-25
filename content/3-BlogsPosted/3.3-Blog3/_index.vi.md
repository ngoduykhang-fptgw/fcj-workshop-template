---
title: "Blog 3"
date: 2026-12-25
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AMAZON BRAKET: TIẾP CẬN TÍNH TOÁN LƯỢNG TỬ TRÊN NỀN TẢNG ĐIỆN TOÁN ĐÁM MÂY

![Blog 3](/fcj-workshop-template/images/Blog3.jpg)

**Ngày đăng:** 25/12/2026

**Nền tảng đăng tải:** AWS Study Group (Facebook Group)

**Đóng góp của nhóm:** Tôi tham gia nghiên cứu chủ đề và xây dựng nội dung bài viết cùng các thành viên trong nhóm. Hoàng Nguyễn, một thành viên trong nhóm, là người đăng bài viết hoàn chỉnh lên AWS Study Group.

**Bài đăng Facebook:** [Xem bài viết đã đăng](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2382637115834580/?rdid=xX9qRZb0GC2zrAcl&_rdc=1&_rdr#)

## 1. Giới thiệu

Tính toán lượng tử thường được gắn với hình ảnh phòng thí nghiệm chuyên sâu và hạ tầng phần cứng có chi phí rất cao. Trong thực tế, việc làm quen với lĩnh vực này không nhất thiết đòi hỏi phải sở hữu máy tính lượng tử riêng.

Amazon Braket cung cấp khả năng truy cập theo nhu cầu (on-demand) vào các trình mô phỏng (simulators) và bộ xử lý lượng tử (QPUs). Nhờ đó, lập trình viên, sinh viên và nhà nghiên cứu có thể xây dựng thuật toán, thực thi thử nghiệm và đối chiếu kết quả trong một môi trường thống nhất.

## 2. Kiến trúc tổng thể

Luồng vận hành cơ bản:

**Notebook hoặc Braket SDK → Amazon Braket → Simulator hoặc QPU → Kết quả lưu trữ tại Amazon S3**

Các thành phần chính bao gồm:

- **Notebook / Braket SDK:** Nơi người dùng viết mã và khởi tạo yêu cầu tính toán.
- **Amazon Braket:** Tiếp nhận tác vụ (quantum task) và điều phối đến thiết bị đích được lựa chọn.
- **Simulator:** Mô phỏng mạch lượng tử trên hạ tầng tính toán cổ điển, phù hợp cho giai đoạn phát triển ban đầu.
- **QPU:** Phần cứng lượng tử vật lý do các nhà cung cấp bên thứ ba vận hành.
- **Amazon S3:** Lưu trữ đầu ra của tác vụ để phục vụ quá trình phân tích và hậu kiểm.

Kiến trúc này cung cấp một quy trình thống nhất để phát triển mạch lượng tử, thực thi tác vụ và thu thập kết quả.

## 3. Quy trình hoạt động

Quy trình sử dụng Amazon Braket thường bao gồm các bước sau:

1. **Xây dựng mạch lượng tử:** Triển khai thuật toán bằng Python thông qua Braket SDK.
2. **Kiểm thử cục bộ:** Chạy thử trên local simulator để xác minh logic.
3. **Gửi tác vụ:** Chọn thiết bị mục tiêu và nộp quantum task lên Amazon Braket.
4. **Xếp hàng và thực thi:** Chờ tài nguyên sẵn sàng, đặc biệt khi sử dụng QPU.
5. **Thu nhận kết quả:** Đọc dữ liệu đầu ra được lưu trữ tại Amazon S3 để đánh giá và phân tích.

Quy trình này giúp người dùng kiểm chứng thuật toán trước khi chuyển sang sử dụng phần cứng lượng tử có yêu cầu tài nguyên cao hơn.

## 4. Lựa chọn thiết bị: Simulator hay QPU?

**Simulator:**

Simulator phù hợp cho việc học tập, gỡ lỗi (debugging) và kiểm chứng thuật toán nhờ khả năng phản hồi tương đối nhanh. Tuy nhiên, khi số lượng qubit tăng lên, chi phí tính toán và bộ nhớ cần thiết cho quá trình mô phỏng có thể tăng rất nhanh.

**QPU:**

QPU thực thi mạch lượng tử trên phần cứng lượng tử vật lý. Điều này cho phép quan sát tác động của nhiễu lượng tử (noise) và các giới hạn của phần cứng. Kết quả có thể khác biệt so với mô phỏng, trong khi thời gian chờ hàng đợi thường dài hơn. Vì vậy, cần kiểm thử kỹ trên simulator trước khi gửi tác vụ đến QPU.

## 5. Ứng dụng thực tế và lưu ý triển khai

Amazon Braket hữu ích cho các hoạt động giáo dục, nghiên cứu tối ưu hóa, hóa học tính toán và mô phỏng vật liệu. Dù vậy, phần lớn ứng dụng hiện vẫn ở mức thử nghiệm và chưa thể thay thế máy tính cổ điển trong các tác vụ phổ thông.

Khi triển khai thử nghiệm, cần lưu ý các điểm sau:

- Ước tính chi phí trước khi chạy tác vụ trên QPU và thiết lập cảnh báo ngân sách.
- Cân nhắc yếu tố tuân thủ và bảo mật dữ liệu vì tác vụ QPU được xử lý tại hạ tầng do các nhà cung cấp bên thứ ba vận hành.
- Kiểm tra danh mục thiết bị khả dụng và tài liệu hướng dẫn trước mỗi đợt thử nghiệm do khả năng hỗ trợ có thể thay đổi theo thời gian.

## 6. Kết luận

Amazon Braket mang lại lộ trình thực tế để tiếp cận điện toán lượng tử mà không phải gánh chi phí hạ tầng ban đầu. Bắt đầu với các mạch nhỏ trên simulator, tìm hiểu phân bố kết quả rồi mới thử nghiệm trên phần cứng thật sẽ giúp đội ngũ tích lũy nền tảng vững chắc trong khi công nghệ tiếp tục phát triển.

**Nguồn tham khảo:** [How Amazon Braket works - AWS Documentation](https://docs.aws.amazon.com/braket/latest/developerguide/braket-how-it-works.html)
