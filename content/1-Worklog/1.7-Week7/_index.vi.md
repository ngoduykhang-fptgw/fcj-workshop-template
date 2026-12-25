---
title: "Worklog Tuần 7"
date: 2026-11-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

## Mục tiêu tuần 7
Nghiên cứu thành phần trích xuất ý định, hoàn thiện danh sách prompt và trường dữ liệu đầu ra, đồng thời rà soát kết quả kiểm tra cục bộ.

## Công việc cần thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Thứ Năm, 26/11/2026 | Phân tích repository fabric-intent-extractor và cấu trúc dự án Java 21, Maven. | 26/11/2026 | 26/11/2026 | fabric-intent-extractor repository |
| Thứ Sáu, 27/11/2026 | Tìm hiểu quy trình chạy cục bộ Llama 3.2 Instruct 3B Q4_K_M và cơ chế giao tiếp với llama.cpp. | 27/11/2026 | 27/11/2026 | [llama.cpp repository](https://github.com/ggml-org/llama.cpp) |
| Thứ Hai, 30/11/2026 | Tìm hiểu cách sử dụng Jackson để xử lý dữ liệu JSON trong Java. | 30/11/2026 | 30/11/2026 | [Jackson documentation](https://github.com/FasterXML/jackson) |
| Thứ Ba, 01/12/2026 | Nghiên cứu các khái niệm JSON Schema để mô tả và xác thực dữ liệu đầu ra có cấu trúc. | 01/12/2026 | 01/12/2026 | [JSON Schema documentation](https://json-schema.org/learn) |
| Thứ Tư, 02/12/2026 | Hoàn thiện danh sách prompt và định nghĩa trường dữ liệu đầu ra theo yêu cầu tư vấn vải. | 02/12/2026 | 02/12/2026 | Prompt list and output-field notes |
| Thứ Năm, 03/12/2026 | Thực hiện quy trình biên dịch và chạy thử cục bộ, ghi nhận phản hồi HTTP 200 từ chat-completion endpoint. | 03/12/2026 | 03/12/2026 | Local test notes and fabric-intent-extractor |
| Thứ Sáu, 04/12/2026 | Kiểm tra một yêu cầu tiếng Việt liên quan đến vải và ghi nhận lỗi diễn giải cụm “trên 200000”. | 04/12/2026 | 04/12/2026 | Local test notes |

## Kết quả đạt được trong tuần 7
Hoàn thiện danh sách prompt và định nghĩa dữ liệu đầu ra có cấu trúc, đồng thời có trải nghiệm chạy thử Java/Maven và kiểm tra API cục bộ. Một trường hợp kiểm tra cho thấy cụm “trên 200000” bị hiểu thành giá mục tiêu thay vì điều kiện giá tối thiểu. Phản hồi HTTP 200 không chứng minh ý nghĩa được trích xuất chính xác hoặc toàn bộ quy trình AI đã hoàn thành.
