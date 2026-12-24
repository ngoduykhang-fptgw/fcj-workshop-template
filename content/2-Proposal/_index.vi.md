---
title: "Đề xuất dự án"
date: 2026-12-24
weight: 2
chapter: false
pre: "<b> 2. </b>"
---

# Đề xuất dự án: FabricAdvisor AI

## Hệ thống AI tư vấn lựa chọn vải và gợi ý mẫu rập may dành cho người dùng Việt Nam

## 1. Tóm tắt dự án (Executive Summary)

FabricAdvisor AI là một ứng dụng web theo kiến trúc serverless, được thiết kế nhằm hỗ trợ người tiêu dùng Việt Nam và các cơ sở may mặc quy mô nhỏ lựa chọn loại vải phù hợp với nhu cầu.

Người dùng có thể mô tả mong muốn bằng ngôn ngữ tự nhiên tiếng Việt, chẳng hạn: "Mình muốn mua vải để may áo đi làm mùa hè, mặc thoáng mát, giá dưới 200 nghìn". Hệ thống sẽ phân tích ý định, trích xuất các điều kiện và sở thích, xếp hạng danh sách vải trong cơ sở dữ liệu, giải thích lý do đề xuất bằng tiếng Việt và hiển thị các hình ảnh mẫu rập phù hợp với loại trang phục được nhận diện như áo hoặc quần.

Dự án sử dụng giao diện web tĩnh và backend Java 21. Kiến trúc AWS dự kiến bao gồm Amazon S3 và Amazon CloudFront để lưu trữ và phân phối website; Amazon API Gateway và AWS Lambda để xử lý API; Amazon DynamoDB để lưu trữ danh mục vải; AWS Secrets Manager để quản lý API key; và Amazon CloudWatch để giám sát hệ thống.

Dự án hướng tới xây dựng một phiên bản MVP với thời gian triển khai dự kiến 10 tuần theo kế hoạch công việc hiện tại. Ngân sách hạ tầng mục tiêu ban đầu khoảng 10 USD/tháng, với ngưỡng cảnh báo ngân sách 20 USD/tháng. Các con số này là ước tính sơ bộ và cần được kiểm tra lại bằng AWS Pricing Calculator trước khi triển khai thực tế.

## 2. Vấn đề và giải pháp (What's the Problem?)

### a. Vấn đề cần giải quyết (What's the Problem?)

Phần lớn người mua vải hoặc đặt may quần áo tại Việt Nam không nắm rõ các thuật ngữ chuyên môn về dệt may. Họ thường mô tả nhu cầu bằng ngôn ngữ đời thường như "vải mát", "không nhăn", "vải may quần đi làm" hoặc "giá dưới 200 nghìn".

Trong khi đó, danh mục vải hiện nay thường được tổ chức theo tên gọi chuyên ngành, bảng giá của nhà cung cấp hoặc thông tin tại từng cửa hàng. Điều này khiến khách hàng phải đến nhiều cửa hàng, hỏi nhân viên và tự so sánh các loại vải.

Các cửa hàng vải và cơ sở may nhỏ cũng gặp khó khăn khi chuyển đổi yêu cầu tự nhiên của khách hàng thành danh sách sản phẩm phù hợp, có giải thích rõ ràng.

Hiện chưa có một công cụ đơn giản có thể hiểu yêu cầu tiếng Việt, áp dụng đồng thời điều kiện về giá và loại trang phục, sau đó giải thích lý do lựa chọn từng loại vải một cách dễ hiểu.

Ngoài lĩnh vực vải vóc, phương pháp này còn có tiềm năng ứng dụng trong các ngành có danh mục sản phẩm hoặc dữ liệu kỹ thuật phức tạp, chẳng hạn dược phẩm và thiết bị kỹ thuật. Hệ thống có thể hỗ trợ nhân viên không chuyên về công nghệ tìm kiếm thông tin nội bộ bằng ngôn ngữ tự nhiên, với điều kiện dữ liệu và quy trình kiểm soát được thiết kế phù hợp với từng ngành.

### b. Giải pháp đề xuất (The Solution)

FabricAdvisor AI cung cấp một giao diện nhập yêu cầu bằng tiếng Việt. Phía sau giao diện là quy trình xử lý gồm ba giai đoạn chính:

**Giai đoạn 1 – Trích xuất ý định (Intent Extraction)**

Hệ thống gửi câu mô tả của người dùng đến mô hình ngôn ngữ lớn (LLM), kết hợp với danh mục từ khóa tiếng Việt đã được xây dựng và kiểm soát.

Mô hình xác định các cụm từ quan trọng trong câu. Backend Java ánh xạ những cụm từ này thành các mã định danh chuẩn (canonical IDs), bao gồm loại vải, loại trang phục, dịp sử dụng, mùa và đặc tính vải.

Hệ thống tiếp tục phân tích giá bằng tiếng Việt, kiểm tra dữ liệu đầu ra theo JSON Schema và áp dụng các quy tắc nghiệp vụ như xử lý phủ định, loại bỏ dữ liệu trùng lặp, phân loại loại tư vấn và kiểm tra giới hạn giá.

**Giai đoạn 2 – Tìm kiếm và xếp hạng vải (Fabric Ranking)**

Hệ thống lọc danh mục vải theo các thẻ đặc tính bắt buộc, các đặc tính bị loại trừ và ngân sách người dùng.

Các loại vải phù hợp được chấm điểm theo cơ chế:

- 10 điểm cho mỗi thẻ đặc tính bắt buộc phù hợp.
- 3 điểm cho mỗi thẻ đặc tính ưu tiên phù hợp.
- Tối đa 5 điểm dựa trên mức độ gần với ngân sách.
- Tối đa 3 điểm dựa trên phân loại mức giá.

Sau đó, hệ thống chọn tối đa 5 kết quả có điểm cao nhất, kèm theo điểm số theo từng tiêu chí và ghi chú giải thích.

**Giai đoạn 3 – Phân tích và giải thích (Analysis)**

Chỉ 5 kết quả đứng đầu cùng thông tin yêu cầu ban đầu được gửi đến LLM để tạo đoạn giải thích ngắn bằng tiếng Việt.

Việc giới hạn dữ liệu đầu vào giúp giảm lượng token sử dụng và thời gian xử lý. Nếu kết quả do mô hình tạo ra không vượt qua bước kiểm tra, backend Java sẽ sử dụng nội dung giải thích dự phòng theo quy tắc xác định trước.

Giao diện hiển thị danh sách tối đa 5 loại vải, giá tính theo VND/mét, điểm xếp hạng, phần giải thích bằng tiếng Việt và hình ảnh mẫu rập phù hợp với loại trang phục được nhận diện.

Ngoài ra, mục "Mua vải ở đây" được thiết kế để hiển thị liên kết đến các cửa hàng hoặc nhà cung cấp phù hợp. Các liên kết này có thể được sử dụng cho hoạt động tiếp thị liên kết (affiliate marketing) khi có đối tác và chương trình phù hợp.

Trong các giai đoạn phát triển tiếp theo, website có thể tích hợp quảng cáo để tạo thêm nguồn doanh thu. Việc hiển thị quảng cáo cần được thiết kế hợp lý, không ảnh hưởng đáng kể đến trải nghiệm người dùng.

### c. Lợi ích và lợi tức đầu tư (Benefits and Return on Investment)

**Đối với khách hàng:**

- Tiết kiệm thời gian tìm hiểu và so sánh các loại vải.
- Có thể mô tả nhu cầu bằng tiếng Việt thông thường thay vì phải biết thuật ngữ chuyên ngành.
- Nhận được danh sách đề xuất có thứ hạng và giải thích rõ ràng.
- Dễ dàng tham khảo mẫu rập và tìm cửa hàng cung cấp sản phẩm phù hợp.

**Đối với cửa hàng và cơ sở may:**

- Giảm thời gian tư vấn các yêu cầu cơ bản.
- Hỗ trợ chuyển đổi yêu cầu của khách hàng thành danh sách sản phẩm phù hợp.
- Tạo thêm kênh giới thiệu sản phẩm và tiếp cận khách hàng tiềm năng.

**Đối với mô hình kinh doanh:**

FabricAdvisor AI có thể phát triển các nguồn doanh thu như quảng cáo, liên kết tiếp thị và hợp tác với nhà cung cấp vải.

Kiến trúc serverless giúp hạn chế chi phí máy chủ hoạt động liên tục. Tuy nhiên, chi phí thực tế vẫn phụ thuộc vào lưu lượng truy cập, thời gian chạy Lambda, lưu trữ, truyền dữ liệu và số lượng yêu cầu đến dịch vụ LLM. Do đó, lợi tức đầu tư (ROI) cần được đánh giá sau khi có dữ liệu vận hành thực tế.

## 3. Kiến trúc giải pháp (Solution Architecture)

### a. Các dịch vụ AWS sử dụng (AWS Services Used)

**Amazon S3**

Lưu trữ giao diện web tĩnh gồm HTML, CSS, JavaScript, hình ảnh vải và mẫu rập. Đồng thời, S3 có thể lưu trữ các tệp build của ứng dụng.

**Amazon CloudFront**

Phân phối nội dung thông qua CDN, hỗ trợ HTTPS và caching cho website lưu trữ trên S3 cũng như API domain.

**Amazon API Gateway – HTTP API**

Cung cấp endpoint công khai `POST /api/extract`, tiếp nhận yêu cầu từ frontend, hỗ trợ giới hạn lưu lượng và ghi log yêu cầu.

**AWS Lambda – Java 21**

Chạy quy trình xử lý ba giai đoạn của FabricAdvisor AI và logic xếp hạng vải. Lambda được lựa chọn thay cho máy chủ chạy liên tục nhằm hạn chế chi phí khi không có yêu cầu.

**Amazon ECR**

Lưu trữ container image dùng để đóng gói backend Java và triển khai lên AWS Lambda.

**Amazon DynamoDB**

Lưu trữ dữ liệu vải và các thẻ đặc tính. DynamoDB dự kiến thay thế cơ sở dữ liệu SQLite cục bộ khi triển khai trên AWS, sử dụng chế độ On-Demand Capacity.

**AWS Secrets Manager / AWS Systems Manager Parameter Store**

Quản lý API key của dịch vụ LLM (DeepSeek) và các thông tin cấu hình. Các khóa bí mật không được đưa xuống trình duyệt hoặc frontend.

**Amazon CloudWatch**

Thu thập log, metrics và thiết lập cảnh báo để theo dõi tỷ lệ lỗi, độ trễ và số lần Lambda bị throttling.

**Các dịch vụ tùy chọn trong giai đoạn 2**

- **Amazon Bedrock:** Có thể được xem xét như một lựa chọn thay thế cho nhà cung cấp LLM bên ngoài, nhằm hỗ trợ xử lý dữ liệu trong hệ sinh thái AWS.
- **AWS WAF:** Bổ sung khả năng bảo vệ ứng dụng, kiểm soát và hạn chế các yêu cầu bất thường.
- **Amazon Cognito:** Quản lý tài khoản người bán hoặc quản trị viên.
- **Amazon Route 53:** Quản lý tên miền tùy chỉnh.

Khả năng áp dụng AWS Free Tier, điều kiện miễn phí và chi phí phát sinh của từng dịch vụ cần được kiểm tra theo khu vực triển khai và chính sách hiện hành trước khi sử dụng.

### b. Thiết kế thành phần (Component Design)

**1. Trình duyệt – S3 và CloudFront**

Người dùng nhập câu yêu cầu bằng tiếng Việt trên giao diện web. Frontend gửi dữ liệu JSON có cấu trúc `{ sentence, analyze }` đến endpoint `POST /api/extract`.

Frontend nhận kết quả và hiển thị danh sách vải được xếp hạng, phần phân tích, hình ảnh mẫu rập và liên kết cửa hàng. API key không được lưu hoặc truyền trực tiếp đến trình duyệt.

**2. API Gateway và Lambda**

API Gateway tiếp nhận yêu cầu và chuyển tiếp đến AWS Lambda. Lambda chạy backend Java được đóng gói dưới dạng container image lưu trên ECR.

Backend xử lý CORS và trả về JSON envelope gồm các thành phần `extraction`, `search` và `analysis`.

**3. Giai đoạn 1 – Trích xuất ý định**

Backend tạo prompt từ tệp `extract-intent.txt` và danh mục từ khóa. Sau đó, hệ thống gọi LLM, ánh xạ các cụm từ ít phổ biến với danh mục chuẩn, kiểm tra JSON Schema và áp dụng các quy tắc về phủ định, dữ liệu trùng lặp, loại tư vấn và phân tích giá.

Kết quả bao gồm ý định, sở thích, điều kiện ràng buộc và `unmapped_terms` để ghi nhận các cụm từ chưa ánh xạ được.

**4. Giai đoạn 2 – Tìm kiếm vải**

Hệ thống tải danh mục vải từ DynamoDB, loại bỏ các sản phẩm có thẻ bị loại trừ hoặc nằm ngoài ngân sách.

Thành phần `FabricRanker` tính điểm các kết quả còn lại và trả về tối đa 5 loại vải phù hợp nhất, kèm điểm theo từng tiêu chí và ghi chú.

**5. Giai đoạn 3 – Phân tích kết quả**

Chỉ thông tin của 5 kết quả đứng đầu và câu yêu cầu ban đầu được gửi đến LLM để tạo đoạn giải thích bằng tiếng Việt.

Nếu kết quả không vượt qua bước kiểm tra, backend Java sử dụng phần giải thích dự phòng theo quy tắc xác định trước.

**6. Nhà cung cấp LLM bên ngoài**

Trong phiên bản hiện tại, hệ thống sử dụng DeepSeek API thông qua kết nối HTTPS từ backend. API key được đọc từ biến môi trường do Secrets Manager cung cấp.

Trong môi trường phát triển, có thể sử dụng `llama-server` chạy cục bộ để thử nghiệm mà không cần gọi dịch vụ LLM bên ngoài.

**7. Lớp dữ liệu (Data Layer)**

DynamoDB dự kiến sử dụng các bảng lưu trữ dữ liệu vải và thẻ đặc tính, bao gồm các trường:

- Bảng vải: `id`, `name`, `price_per_meter`, `fabric_type`.
- Bảng thẻ đặc tính: `fabric_id`, `group`, `tag`.

Dữ liệu khởi tạo từ tệp `fabrics.csv` sẽ được nhập vào DynamoDB thông qua script thiết lập.

## 4. Triển khai kỹ thuật (Technical Implementation)

Backend được phát triển bằng Java 21 và Maven. Các thư viện chính bao gồm:

- **Jackson:** Xử lý dữ liệu JSON.
- **networknt json-schema-validator:** Kiểm tra cấu trúc và tính hợp lệ của kết quả JSON.
- **SQLite JDBC:** Sử dụng trong môi trường phát triển cục bộ.

Mã nguồn được tổ chức thành các package chính:

- `service`: Bao gồm `IntentExtractor`, `PhraseTranslator`, `RankingAnalyzer` và `ResultRules`.
- `search`: Bao gồm `FabricCsv`, `SqliteFabricStore`, `FabricRanker` và `FabricSearch`.
- `catalog`: Quản lý `KeywordCatalog`.
- `ai`: Bao gồm `LlamaCppLanguageModel` và `DeepSeekLanguageModel`.
- `cli`: Xử lý giao tiếp và thực thi chương trình qua command line.

Kết quả đầu ra được tổ chức theo JSON envelope, bao gồm các trạng thái `ok`, `needs_clarification`, `out_of_scope` và `failed`, cùng các trường kết quả, thông báo, ánh xạ từ khóa, tìm kiếm và phân tích.

Chương trình được thiết kế để xuất JSON hợp lệ qua standard output, trong khi các thông tin chẩn đoán được chuyển sang standard error.

Theo tài liệu kỹ thuật của phiên bản dự án được cung cấp, hệ thống hiện có 180 bài kiểm thử JUnit tự động. Các bài kiểm thử sử dụng phản hồi mô hình được thiết lập trước, cho phép chạy offline mà không cần gọi LLM thực tế.

Frontend được phát triển bằng HTML, CSS và JavaScript thuần, sử dụng hình ảnh lưu trữ cục bộ. Trong môi trường phát triển, Node.js server chạy tại `localhost:3000`, phục vụ các tệp giao diện và cung cấp endpoint `/api/extract` thông qua việc gọi Java CLI.

Đối với triển khai AWS, backend dự kiến được đóng gói dưới dạng container image hoặc shaded JAR và triển khai lên Lambda thông qua AWS SAM hoặc AWS CDK.

Các biến môi trường như nhà cung cấp LLM, model và timeout sẽ được cấu hình trong Lambda. Quyền truy cập DynamoDB được cấp thông qua AWS SDK for Java v2 và IAM execution role.

Quy trình CI có thể thực hiện `mvn test` và triển khai bằng SAM sau mỗi lần cập nhật mã nguồn lên Git.

## 5. Tiến độ và các cột mốc (Timeline & Milestones)

Kế hoạch triển khai dự kiến gồm 10 tuần:

| Tuần | Công việc chính | Cột mốc dự kiến |
|---|---|---|
| Tuần 1 | Tìm kiếm và thành lập nhóm dự án. | Thành lập nhóm, hiểu kỹ năng của từng thành viên. |
| Tuần 2 | Lựa chọn chủ đề và viết Proposal. | Hoàn thành Proposal. |
| Tuần 3 | Lập kế hoạch chi tiết và phân chia nhiệm vụ. | Mỗi thành viên nắm được nhiệm vụ và tiến độ dự án. |
| Tuần 4 | Các thành viên nghiên cứu các phần được phân công. | Tiếp tục nghiên cứu và thu thập thông tin. |
| Tuần 5 | Tiếp tục nghiên cứu và chuẩn bị tài liệu. | Hoàn thiện phần nghiên cứu ban đầu. |
| Tuần 6 | Bắt đầu phát triển backend AI và frontend. | Hoàn thành các thành phần cơ bản. |
| Tuần 7 | Sửa lỗi và kiểm thử từng thành phần. | Tiếp tục hoàn thiện các phần đã phát triển. |
| Tuần 8 | Kết nối các thành phần và kiểm thử tích hợp. | Ứng dụng hoạt động trên môi trường local. |
| Tuần 9 | Triển khai ứng dụng. | Hoàn thành triển khai theo phạm vi dự án. |
| Tuần 10 | Chuẩn bị tài liệu và hoàn thiện dự án. | Hoàn thành tài liệu và các hạng mục còn lại. |

**Phân công công việc trong giai đoạn phát triển:**

- **Phat:** Thiết kế frontend ở mức cơ bản bằng Figma và thu thập yêu cầu. Sau đó hoàn thiện giao diện và lấy phản hồi.
- **Ben:** Nghiên cứu các dịch vụ và công cụ AWS; phối hợp hoàn thiện backend và cơ sở dữ liệu.
- **Hoang:** Nghiên cứu script kiểm thử AI; kiểm tra đầu ra của AI trong các tuần phát triển và tích hợp.
- **Khang:** Xây dựng bản nháp đầu tiên của hệ thống prompt AI; hoàn thiện danh sách prompt và các trường dữ liệu đầu ra.
- **Phuc:** Phát triển backend và AI controller; phối hợp hoàn thiện backend, cơ sở dữ liệu và AI.

## 6. Ước tính ngân sách (Budget Estimation)

### a. Chi phí hạ tầng (Infrastructure Costs)

Dự toán ban đầu được xây dựng cho môi trường demo với khoảng 3.000 lượt tìm kiếm mỗi tháng, tại khu vực AWS `ap-southeast-1`.

Các mức giá dưới đây là số liệu ước tính tham khảo từ bản Proposal gốc, không phải báo giá đã được xác nhận. Chi phí thực tế phụ thuộc vào cấu hình, mức sử dụng, chính sách Free Tier và giá dịch vụ tại thời điểm triển khai.

| Dịch vụ | Giả định sử dụng | Chi phí ước tính/tháng |
|---|---|---:|
| Amazon S3 | 1 GB lưu trữ tệp