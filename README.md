# Bài 1: Phân Tích và Lựa Chọn Chiến Lược Tài Liệu Hóa

## 1. Lựa chọn phương án tối ưu

Phương án tối ưu nhất là phương án B:

```text
Khởi tạo workspace trong Antigravity version 1.23+, index toàn bộ thư mục Guai-api. Sử dụng prompt:

"Act as a System Analyst. Đọc toàn bộ luồng xử lý từ API endpoint /api/v1/checkout, đi qua các service và filter bảo mật. Hãy tổng hợp logic nghiệp vụ thành một bản đặc tả Use Case (SRS format) bao gồm: Pre-conditions, Main flow, và Exceptions."
```

Lý do chọn phương án B là vì logic thanh toán không nằm trong một file riêng lẻ mà trải dài qua nhiều tầng của hệ thống: Controller, Service, Repository và JWT Security Filter. Khi viết tài liệu SRS cho Checkout Flow, yêu cầu quan trọng nhất không chỉ là hiểu từng đoạn code riêng biệt, mà phải hiểu được toàn bộ luồng nghiệp vụ từ lúc request đi vào API cho đến khi hệ thống xác thực người dùng, kiểm tra dữ liệu, xử lý nghiệp vụ, lưu dữ liệu và trả phản hồi.

Antigravity phát huy đúng sức mạnh của công cụ được học trong Session 10 vì nó có khả năng index toàn bộ workspace, truy xuất ngữ cảnh đa file và phân tích quan hệ giữa các thành phần trong mã nguồn. Với một prompt đặt vai trò rõ ràng là System Analyst, Antigravity có thể lần theo endpoint `/api/v1/checkout`, nhận diện controller tiếp nhận request, service xử lý nghiệp vụ, repository thao tác dữ liệu và filter bảo mật JWT kiểm soát danh tính người dùng.

Nhờ đó, tài liệu SRS sinh ra có khả năng đầy đủ hơn ở các phần:

- Pre-conditions: người dùng đã đăng nhập, JWT hợp lệ, giỏ hàng tồn tại, sản phẩm còn khả dụng, phương thức thanh toán hợp lệ.
- Main flow: gửi yêu cầu checkout, xác thực token, lấy thông tin người dùng, kiểm tra giỏ hàng, tính tổng tiền, tạo đơn hàng, cập nhật trạng thái, trả kết quả.
- Exceptions: token hết hạn, người dùng không đủ quyền, giỏ hàng rỗng, sản phẩm không tồn tại, số lượng không hợp lệ, lỗi thanh toán, lỗi lưu đơn hàng.

Điểm mạnh lớn nhất của phương án B là giảm thất thoát ngữ cảnh. AI không bị giới hạn ở một đoạn code đang được bôi đen hoặc một vài file được dán thủ công, mà có thể chủ động đọc các file liên quan trong toàn bộ dự án đã index.

## 2. Vì sao phương án B phù hợp với đặc thù tài liệu SRS

Tài liệu SRS yêu cầu mô tả nghiệp vụ ở mức hệ thống, không chỉ giải thích mã nguồn ở mức kỹ thuật. Một Checkout Flow thường liên quan đến nhiều quyết định nghiệp vụ như:

- Ai được phép checkout.
- Điều kiện nào làm cho checkout thành công.
- Dữ liệu nào phải được kiểm tra trước khi tạo đơn hàng.
- Trạng thái đơn hàng thay đổi như thế nào.
- Các lỗi nào phải được phản hồi cho người dùng.

Nếu dùng Antigravity để index toàn bộ Guai-api, AI có thể nhận diện được mối liên hệ giữa các lớp và tổng hợp thành đặc tả nghiệp vụ. Đây là cách tiếp cận phù hợp hơn với vai trò System Analyst, vì đầu ra cần là tài liệu SRS có cấu trúc chứ không phải bản giải thích từng đoạn code.

## 3. Rủi ro của phương án A

Phương án A có rủi ro lớn về thất thoát ngữ cảnh vì Github Copilot Chat trong VSCode chỉ được yêu cầu giải thích từng đoạn code được bôi đen. Cách này có thể hữu ích khi cần hiểu nhanh một hàm hoặc một class riêng lẻ, nhưng không tối ưu khi cần viết đặc tả nghiệp vụ cho một luồng phức tạp.

Các vấn đề chính của phương án A:

- Mỗi lần bôi đen chỉ cung cấp một phần nhỏ ngữ cảnh, làm AI khó hiểu được toàn bộ Checkout Flow.
- Người viết phải tự tổng hợp thủ công giữa Controller, Service, Repository và Security Filter, dễ bỏ sót bước nghiệp vụ.
- Copilot có thể giải thích đúng từng đoạn code nhưng không đảm bảo nối được đầy đủ thứ tự xử lý của luồng thanh toán.
- Các ngoại lệ liên tầng như JWT hết hạn, người dùng không đủ quyền hoặc lỗi repository có thể bị tách rời khỏi luồng chính.
- Nếu người dùng chọn thiếu file hoặc chọn nhầm đoạn code, tài liệu SRS sẽ bị sai hoặc thiếu.

Ví dụ, nếu chỉ bôi đen service xử lý checkout mà không đưa vào JWT Security Filter, AI có thể mô tả nghiệp vụ thanh toán nhưng bỏ qua điều kiện người dùng phải có token hợp lệ. Đây là lỗi nghiêm trọng trong phần Pre-conditions của SRS.

## 4. Rủi ro của phương án C

Phương án C cũng có rủi ro cao vì người dùng phải copy thủ công nội dung của 5 file Java và dán vào ChatGPT hoặc Gemini. Về mặt hình thức, phương án này có vẻ cung cấp nhiều code hơn phương án A, nhưng vẫn tồn tại nhiều điểm yếu.

Các vấn đề chính của phương án C:

- Người dùng phải tự quyết định 5 file nào là liên quan, trong khi có thể còn file cấu hình, DTO, entity, exception handler hoặc security config ảnh hưởng đến luồng checkout.
- Thứ tự dán file có thể làm AI hiểu sai quan hệ giữa các thành phần.
- Nếu nội dung code quá dài, mô hình có thể bị giới hạn context hoặc tự rút gọn phần đầu vào.
- AI không thể tự điều hướng repository để kiểm tra thêm các class liên quan.
- Bản code được dán là một snapshot thủ công, có nguy cơ không khớp với phiên bản thực tế trong dự án.
- Việc copy code lên giao diện web bên ngoài có thể gây rủi ro bảo mật nếu mã nguồn chứa thông tin nhạy cảm.

Rủi ro thất thoát ngữ cảnh trong phương án C nằm ở việc AI chỉ biết những gì được dán vào. Nếu thiếu một file như `JwtAuthenticationFilter`, `CheckoutRequest`, `OrderRepository` hoặc `GlobalExceptionHandler`, tài liệu SRS có thể bị thiếu điều kiện bảo mật, thiếu định nghĩa dữ liệu đầu vào hoặc thiếu cách hệ thống phản hồi lỗi.

## 5. Kết luận

Phương án B là lựa chọn tối ưu nhất vì phù hợp với bài toán phân tích nghiệp vụ từ mã nguồn lớn. Antigravity có khả năng index toàn bộ workspace, truy xuất ngữ cảnh đa file và hỗ trợ tạo đầu ra theo vai trò System Analyst. Đối với nhiệm vụ viết Đặc tả Logic Thanh toán cho SRS, đây là cách tiếp cận giúp giảm sai sót, hạn chế context loss và tạo tài liệu có cấu trúc nghiệp vụ rõ ràng hơn so với việc giải thích từng đoạn code hoặc copy thủ công nhiều file vào một chatbot web.
