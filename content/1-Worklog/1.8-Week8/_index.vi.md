---
title: "Worklog Tuần 8"
date: 2026-11-25
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

## Trọng tâm trong tuần
Nghiên cứu thành phần trích xuất ý định, hoàn thiện prompt và xem xét đầu ra có cấu trúc thông qua kiểm tra cục bộ.

## Công việc thực hiện
- Phân tích repository `fabric-intent-extractor` và cấu trúc dự án Java 21 / Maven.
- Tìm hiểu quy trình chạy mô hình Llama 3.2 Instruct 3B Q4_K_M cục bộ và cơ chế giao tiếp với llama.cpp.
- Nghiên cứu cách sử dụng Jackson và các khái niệm JSON Schema để xử lý, kiểm tra đầu ra có cấu trúc.
- Hoàn thiện danh sách prompt và định nghĩa các trường dữ liệu đầu ra theo yêu cầu tư vấn vải của dự án.
- Thực hiện quy trình biên dịch/chạy thử cục bộ và ghi nhận phản hồi HTTP 200 từ chat-completion endpoint.
- Kiểm tra một yêu cầu tiếng Việt liên quan đến loại vải, mùa sử dụng, chất liệu và điều kiện giá.
- Phát hiện lỗi diễn giải: cụm “trên 200000” được biểu diễn thành giá mục tiêu thay vì điều kiện giá tối thiểu.

## Kiến thức và tiến độ
- Có trải nghiệm thực tế với quy trình chạy Java/Maven và kiểm tra API cục bộ.
- Cải thiện hiểu biết về hoàn thiện prompt và trích xuất ý định tiếng Việt.
- Nhận thấy sự cần thiết phải đồng bộ chỉ dẫn prompt, trường dữ liệu JSON và điều kiện số học.
- Hiểu rằng phản hồi HTTP thành công không đồng nghĩa với việc ý nghĩa được trích xuất chính xác.

## Tự đánh giá
Kết quả chạy thử cục bộ cung cấp một trường hợp cụ thể để tiếp tục hoàn thiện prompt và xác thực đầu ra. Điều này chưa chứng minh toàn bộ quy trình AI đã hoàn thành.
