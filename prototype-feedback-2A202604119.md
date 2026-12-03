**Họ tên người phỏng vấn**: Hà Phan Đại Dương
**Tester/ Bối cảnh**: P01 / Chuyển 500,000 tiền ăn trưa cho bạn

| Tiêu điểm quan sát hành vi | Ghi chép chi tiết hành vi thực tế (Fact-First) — **Mô phỏng, chưa quan sát thật** |
| :--- | :--- |
| **First Action — Hành động đầu tiên** | A: Đọc tin nhắn, bấm Mở chuyển tiền, chọn người nhận theo đuôi tài khoản. B: Bấm Mở chuyển tiền, nhập câu lệnh vào ô yêu cầu. C: Bấm Mở chuyển tiền, đọc thẻ đề xuất AI. Không có dữ liệu xác nhận hướng nhìn đầu tiên. |
| **Hesitation — Điểm do dự** | A: Đối chiếu lại đuôi 4821 khi có hai người tên Lan. B: Phân vân có cần ghi đầy đủ tên người nhận trong câu lệnh hay không. Người dùng lúng túng khi AI hỏi nhập nội dung chuyển tiền. |
| **Evidence Checking — Minh chứng được đọc hay bỏ qua** | A: Đối chiếu tên, đuôi tài khoản và số tiền với tin nhắn, xem số tiền bằng chữ. B: Đối chiếu bản nháp với tin nhắn gốc. C: Đọc căn cứ tin nhắn thanh toán, phân biệt số tiền hiện tại với lịch sử, kiểm tra lại tại màn xác nhận. |
| **Control & Recovery — Cách sửa sai hoặc lấy lại quyền kiểm soát** | Trong task chính B, tester giả lập mở Sửa thông tin rồi Bỏ thay đổi vì bản nháp đúng. Không xuất hiện lỗi thực tế ở task chính của A/B/C. Trong bài thử phụ, tester giả lập sửa 5 triệu thành 500 nghìn qua Sửa thông tin → Lưu thay đổi. C có Bỏ qua gợi ý; cả ba có Hủy giao dịch và Đặt lại. |
| **Selected Option — Phương án được lựa chọn** | Option A — User-Led / Không AI |
| **Trade-offs — Lý do chọn và sự đánh đổi chấp nhận** | Tester chấp nhận tự chọn người nhận, nhập tiền và nội dung để trực tiếp kiểm soát thông tin. B/C có thể giảm thao tác chuẩn bị nhưng tester vẫn muốn đối chiếu trước khi xác nhận. Chưa đo chênh lệch thời gian/công sức thực tế. Do lo ngại về bảo mật khi sử dụng AI, tester muốn tự tay nhập liệu để tránh sai sót |
| **Counter-evidence — Dữ kiện đi ngược kỳ vọng ban đầu** | Tester vẫn chọn A dù B/C điền sẵn đúng. Do prototype loại bỏ bước đăng nhập và QR, chưa thể kết luận bất kỳ option nào giải quyết pain đó hoặc tốt hơn QR. |