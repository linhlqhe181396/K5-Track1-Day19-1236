# Tổng Hợp Phản Hồi Toàn Đội — K5-Track1-Day19-1236

> **Ghi chú quy mô nhóm & tính chất dữ liệu:** Nhóm gồm 2 thành viên (`Lê Quang Linh — 2A202603583` và `Hà Phan Đại Dương — 2A202604119`). Các ghi chép quan sát thực địa đầy đủ từ phỏng vấn người dùng thực tế

## 1. Bảng đối chiếu các phiên kiểm thử

| Nội dung đối chiếu | Feedback 1 (Hà Phan Đại Dương — 2A202604119) | Feedback 2 (Lê Quang Linh — 2A202603583 · Giả lập) | Quy luật lặp lại (Pattern) hoặc Điểm đối lập |
| :--- | :--- | :--- | :--- |
| **First Action** | A: Đọc tin nhắn, mở chuyển tiền, chọn theo đuôi TK; B: Mở chuyển tiền, nhập câu lệnh; C: Mở chuyển tiền, đọc thẻ đề xuất AI. | B: Đọc bối cảnh, mở chuyển tiền, gõ câu lệnh; C: Mở chuyển tiền, đọc thẻ gợi ý và căn cứ; A: Chọn người nhận, nhập tiền và nội dung. | Đều mở chuyển tiền từ bối cảnh chung; khác nhau ở chỗ tự nhập (A), ra lệnh tạo nháp (B), hay đọc gợi ý có sẵn (C). |
| **Major Breakdown** | A: Đối chiếu đuôi 4821 khi có 2 người tên Lan; B: Phân vân tên đầy đủ và lúng túng khi AI hỏi nhập nội dung. | B: Cần viết đủ ý để không bị báo thiếu thông tin; C/A: Cần dò kỹ tên, đuôi TK và lịch sử gây nhiễu 5.000.000đ. | Điểm dễ vấp nằm ở việc phân biệt người trùng tên/số tiền lịch sử và làm rõ thông tin còn thiếu trước khi xác nhận. |
| **Control Taken** | Dùng "Sửa thông tin" → "Lưu thay đổi" hoặc "Bỏ thay đổi"; C có "Bỏ qua gợi ý"; cả 3 có "Hủy giao dịch" và "Đặt lại". | Dùng "Sửa thông tin" để chỉnh lại dữ liệu nháp, hoặc dùng "Bỏ qua gợi ý" / "Hủy giao dịch" / "Đặt lại". | Cả 3 option đều giữ quyền sửa, bỏ qua/hủy và đặt lại cho người dùng trước khi xác nhận mô phỏng. |
| **Selected Option** | Option A — User-Led / Không AI | Option C — AI-Initiated Suggestion with Review (giả lập) | **Điểm đối lập:** Một bên ưu tiên tự tay kiểm soát/nhập liệu (A), một bên ưu tiên gợi ý có sẵn kèm căn cứ khi mô phỏng (C). |
| **Key Trade-off** | Tự nhập/chọn ở A giúp kiểm soát trực tiếp và yên tâm hơn; B/C có thể giảm thao tác chuẩn bị nhưng đặt ra câu hỏi về độ tin cậy/kiểm soát. | Gợi ý sẵn ở C giảm bước khởi tạo nhưng đòi hỏi người dùng phải đọc kỹ căn cứ để không bị đánh lừa nếu gợi ý sai. | Cốt lõi là sự đánh đổi giữa **tốc độ/giảm công khởi tạo** và **mức độ tự kiểm soát/đối chiếu thông tin**. |

## 2. Quyết định hành động tiếp theo của cả nhóm

* **Đúng MỘT Next Change duy nhất nhóm thống nhất chốt cho vòng tiếp theo:**
  Hiển thị rõ ràng các điểm đối chiếu then chốt (tên chủ tài khoản, đuôi tài khoản, số tiền dạng số + chữ và nội dung) ngay trên màn hình Kiểm tra & xác nhận (Bước 3/3) kèm trạng thái nguồn dữ liệu (nhập tay / từ câu lệnh / gợi ý từ tin nhắn) để người dùng dễ phát hiện sai lệch trước khi bấm xác nhận.
* **Căn cứ dữ kiện thực tế dẫn dắt nhóm đến quyết định này:**
  Cả hai phiếu ghi nhận đều cho thấy người dùng cần dò lại tên trùng (`Lan Nguyễn · •••• 4821` vs. `Lan Trần · •••• 9173`), phân biệt khoản lịch sử `5.000.000đ` với `500.000đ` và chỉnh sửa thông tin qua bước kiểm tra trước khi hoàn tất giao dịch mô phỏng.