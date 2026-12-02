# Tài liệu thiết kế 3 Micro-prototype — Lab ngày 19

## 1. Bối cảnh và mục tiêu

### Hypothesis Problem

Khi cần chuyển tiền cho bạn bè hoặc người thân bằng cách nhập thông tin thủ công trên ví điện tử hoặc ứng dụng ngân hàng, người dùng gặp khó khăn trong việc đảm bảo chuyển đúng người và đúng số tiền vì có thể gặp người nhận trùng tên và nhập nhầm chữ số, dẫn đến mất thêm thời gian kiểm tra hoặc phát sinh giao dịch sai.

### Cơ sở từ ngày 17

- Một người tham gia từng chuyển nhầm người do trùng tên, chuyển thiếu hoặc thừa tiền do nhầm số 0.
- Cả hai người tham gia đều kiểm tra số tiền trước khi xác nhận.
- Một người tham gia thấy quét QR nhanh, nhưng mất thời gian đăng nhập. Vì vậy, không mặc định thao tác nhập liệu là pain chính của mọi người dùng.

**Mục tiêu:** So sánh ba cách phân chia công việc giữa người dùng và AI nhằm hỗ trợ chuyển đúng người, đúng số tiền với công sức phù hợp, đồng thời giữ quyền quyết định cuối cùng ở người dùng.

**Ẩn số cần kiểm chứng:** Người dùng có thể phát hiện, sửa thông tin sai và kiểm soát giao dịch tốt hơn bằng cơ chế nào?

## 2. Comparison Contract — Quy tắc 70/30

### 2.1. Thành phần bất biến (70%)

| Thành phần | Quyết định chung A/B/C |
| :--- | :--- |
| Target User | Người đã chuyển tiền cho bạn bè hoặc người thân qua ví điện tử/app ngân hàng trong 7 ngày gần đây. |
| Situation | Sau bữa ăn trưa với bạn bè, người dùng đã đăng nhập, nhận tin nhắn thanh toán và không có mã QR. |
| Task | Chuẩn bị giao dịch trả tiền ăn trưa, kiểm tra và xác nhận khi đã chắc chắn. |
| Desired Outcome | Chuyển đúng Lan Nguyễn, tài khoản đuôi 4821, số tiền 500.000đ, nội dung “Tiền ăn trưa”. |
| Data Fixture | Cùng tin nhắn, danh bạ, lịch sử giao dịch và số dư mẫu. |
| UI | Cùng design system, màn hình bối cảnh, màn hình xác nhận, nút sửa/hủy/reset. |
| User Control | Người dùng luôn tự xác nhận giao dịch. Không có AI tự chuyển tiền. |

### 2.2. Dữ liệu mẫu

**Tin nhắn từ Lan Nguyễn — 12:24:**

> Tiền ăn trưa hôm nay của bạn là 500 nghìn nhé. Chuyển giúp mình vào tài khoản Ngân hàng X, đuôi 4821.

| Dữ liệu | Giá trị |
| :--- | :--- |
| Người nhận đúng | Lan Nguyễn — Ngân hàng X — •••• 4821 |
| Người nhận dễ nhầm | Lan Trần — Ngân hàng X — •••• 9173 |
| Lịch sử giao dịch 1 | Lan Nguyễn — 5.000.000đ — Tiền chuyến đi |
| Lịch sử giao dịch 2 | Lan Trần — 500.000đ — Tiền mua đồ |
| Số dư | 10.000.000đ |
| Số tiền đúng | 500.000đ (Năm trăm nghìn đồng) |
| Nội dung đúng | Tiền ăn trưa |

Dữ liệu hoàn toàn giả lập. Hai người cùng tên Lan và khoản lịch sử 5 triệu tạo nguy cơ nhầm lẫn; tin nhắn hiện tại là căn cứ đối chiếu.

### 2.3. Thành phần phân kỳ (30%)

| Tiêu chí | A — User-Led | B — User-Initiated AI | C — AI-Initiated Suggestion |
| :--- | :--- | :--- | :--- |
| Cơ chế | Tự tạo giao dịch, không AI | AI tạo nháp theo câu lệnh | AI chủ động đề xuất nháp từ ngữ cảnh |
| User Action | Chọn người nhận, nhập tiền, nội dung | Diễn đạt yêu cầu, làm rõ nếu cần | Xem hoặc bỏ qua đề xuất |
| AI Action | Không có | Phân tích câu lệnh, tạo bản nháp | Phân tích ngữ cảnh được cấp quyền, tạo bản nháp và căn cứ |
| Trigger | Người dùng mở chuyển tiền | Người dùng gửi câu lệnh | AI nhận diện ngữ cảnh; mô phỏng khi mở bước 2 |
| Trade-off | Kiểm soát trực tiếp nhưng phải nhập liệu | Giảm nhập liệu nhưng có nguy cơ AI hiểu sai | Giảm công sức khởi tạo nhưng có nguy cơ tin tưởng quá mức |

70/30 là quy tắc về phạm vi thiết kế, không phải tỷ lệ pixel: chỉ cơ chế tương tác ở màn hình 02 khác nhau.

## 3. Design System

| Thành phần | Đặc tả chung |
| :--- | :--- |
| Frame | Mobile 390 × 844 px |
| Font | Inter |
| Tiêu đề | 22–23 px, Semi Bold |
| Nội dung | 13–15 px |
| Số tiền | 26–30 px, Semi Bold |
| Primary | `#1749D1` |
| Background | `#F5F7FA` |
| Surface | `#FFFFFF` |
| Text primary | `#15243B` |
| Text secondary | `#52647A` |
| Border | `#DCE4ED` |
| Selected | `#EAF0FF` |
| Success | `#176649` |
| Warning | `#8A5B13` trên nền `#FFF4DF` |
| Lề ngang / card / button | 24 px / radius 16 px / radius 12 px |
| CTA chính | Cao khoảng 48 px |

Các component chung: header, thanh tiến trình 3 bước, thẻ tin nhắn, danh bạ, lịch sử, trường nhập, thẻ giao dịch, nút chính/phụ và biên nhận mô phỏng. Không dùng màu sắc khác nhau để thiên vị một option.

## 4. Cấu trúc 9 màn hình

| Option | Screen 01 — Common Context | Screen 02 — Critical Interaction | Screen 03 — Result / User Decision |
| :--- | :--- | :--- | :--- |
| A | A/01 — Bối cảnh | A/02 — Tự tạo giao dịch | A/03 — Kiểm tra và xác nhận |
| B | B/01 — Bối cảnh | B/02 — Gửi yêu cầu cho AI | B/03 — Kiểm tra và xác nhận |
| C | C/01 — Bối cảnh | C/02 — AI chủ động gợi ý | C/03 — Kiểm tra và xác nhận |

```mermaid
flowchart TD
    S[01 - Bối cảnh chung] --> A[02A - Tự nhập]
    S --> B[02B - Gửi câu lệnh]
    S --> C[02C - Xem đề xuất]
    A --> R[03 - Kiểm tra giao dịch]
    B --> R
    C --> R
    C -->|Bỏ qua| S
    R -->|Sửa| E[Chỉnh sửa bản nháp]
    E -->|Lưu| R
    R -->|Hủy hoặc đặt lại| S
    R -->|Xác nhận mô phỏng| D[Biên nhận]
    D -->|Thử lại| S
```

Trạng thái sửa và biên nhận nằm trong màn hình 03; không tính thêm màn hình chính. Mỗi option có điểm bắt đầu riêng.

## 5. Hai màn hình dùng chung

### Screen 01 — Common Context

**Mục đích:** Cung cấp cùng một bối cảnh và nhiệm vụ, không tiết lộ cách giải quyết.

| Thành phần | Nội dung / hành vi |
| :--- | :--- |
| Header | VÍ / CHUYỂN TIỀN, Bước 1/3, Đặt lại |
| Tin nhắn | Hiển thị tin nhắn gốc từ Lan Nguyễn |
| Danh bạ | Hai người nhận, tên đầy đủ, ngân hàng, đuôi tài khoản |
| Lịch sử | Hai giao dịch mẫu và số tiền |
| Số dư | 10.000.000đ |
| Hướng dẫn | Hoàn trả phần tiền ăn; đã đăng nhập, không có QR |
| CTA | Mở chuyển tiền → Screen 02 của option đang thử |

### Screen 03 — Result / User Decision

**Mục đích:** Cho người dùng rà soát dữ liệu và quyết định có tiếp tục giao dịch hay không.

| Thành phần | Nội dung / hành vi |
| :--- | :--- |
| Header | Bước 3/3, Đặt lại |
| Tin nhắn gốc | Giữ nguyên để đối chiếu |
| Người nhận | Tên, ngân hàng, đuôi tài khoản thực tế của bản nháp |
| Số tiền | Số có dấu phân cách và số tiền bằng chữ |
| Nội dung | Lời nhắn thực tế của bản nháp |
| Sửa thông tin | Chỉnh người nhận, tiền, nội dung rồi lưu |
| Hủy giao dịch | Xóa bản nháp, quay về Screen 01 |
| Xác nhận (mô phỏng) | Hiện biên nhận theo dữ liệu người dùng đã duyệt |
| Thử lại từ đầu | Reset, trở về trạng thái ban đầu |

Không tự sửa theo đáp án nghiên cứu hoặc ngăn xác nhận chỉ vì thông tin khác fixture. Người dùng cần tự phát hiện sai. Chỉ kiểm tra tính hợp lệ cơ bản; biên nhận không đồng nghĩa với hoàn thành đúng nhiệm vụ.

## 6. Option A — User-Led / No-Inference

**Solution Hypothesis:** Nếu người dùng tự tạo giao dịch với thông tin định danh rõ ràng và số tiền bằng chữ, họ có thể hạn chế nhầm lẫn mà không cần AI.

### Screen A/02 — Tự chuẩn bị giao dịch

- Hiển thị tin nhắn gốc để đối chiếu.
- Cho chọn Lan Nguyễn •••• 4821 hoặc Lan Trần •••• 9173, không chọn sẵn đáp án đúng.
- Người dùng nhập số tiền và nội dung; hệ thống định dạng tiền và hiển thị bằng chữ.
- CTA “Kiểm tra giao dịch” mở A/03 khi đủ thông tin hợp lệ.
- Nút đặt lại, sửa và hủy luôn có đường truy cập rõ ràng.

**Luồng:** A/01 → chọn người nhận → nhập tiền và nội dung → A/03 → sửa/hủy hoặc xác nhận.

**Điều cần quan sát:** Người dùng phân biệt hai người trùng tên thế nào? Có phát hiện sai số 0? Phải kiểm tra lại bao nhiêu lần?

## 7. Option B — User-Initiated AI Draft

**Solution Hypothesis:** Nếu AI chuẩn bị giao dịch từ yêu cầu do người dùng chủ động gửi, người dùng có thể giảm công sức nhập liệu mà vẫn kiểm soát được kết quả.

### Screen B/02 — Gửi yêu cầu cho AI

- Hiển thị tin nhắn gốc.
- Ô nhập câu lệnh và hướng dẫn rằng AI chỉ tạo bản nháp, không chuyển tiền.
- Ví dụ thiết kế: “Chuyển 500 nghìn cho Lan tiền ăn trưa” (không đọc sẵn cho người tham gia trong test nhập liệu tự do).
- CTA “Gửi yêu cầu & xem bản nháp”: AI mô phỏng trích xuất người nhận, số tiền, nội dung.
- Nếu yêu cầu không đủ rõ, đề nghị bổ sung; không tự xác nhận.
- Khi có bản nháp, chuyển sang B/03 dùng chung cấu trúc kiểm tra.

**Luồng:** B/01 → nhập câu lệnh → AI tạo nháp hoặc yêu cầu làm rõ → B/03 → sửa/hủy hoặc xác nhận.

**Điều cần quan sát:** Người dùng diễn đạt ý định thế nào? Có kiểm tra lại bản nháp? Công sức diễn đạt và sửa có thấp hơn nhập thủ công không?

## 8. Option C — AI-Initiated Suggestion with Review

**Solution Hypothesis:** Nếu AI chủ động đề xuất bản nháp có căn cứ từ ngữ cảnh, người dùng có thể giảm công sức khởi tạo giao dịch mà vẫn có quyền từ chối và chỉnh sửa.

### Screen C/02 — AI chủ động đề xuất

- Hiển thị tin nhắn gốc và thẻ đề xuất: Lan Nguyễn •••• 4821, 500.000đ, Tiền ăn trưa.
- Hiển thị căn cứ từ tin nhắn hiện tại, phân biệt với lịch sử khoản 5 triệu.
- CTA “Xem và kiểm tra bản nháp” → C/03.
- CTA “Bỏ qua gợi ý” → C/01, xóa bản nháp.
- Không tự chuyển tiền hoặc yêu cầu quyền truy cập dữ liệu thật trong prototype.

**Luồng:** C/01 → AI mô phỏng chủ động tạo đề xuất → xem tiếp hoặc bỏ qua → C/03 → sửa/hủy hoặc xác nhận.

**Điều cần quan sát:** Người dùng hiểu vì sao đề xuất xuất hiện không? Có đối chiếu nguồn? Có biết cách từ chối và chỉnh sửa?

## 9. Interaction Contract và Recovery

| Hành động | Phản hồi | Điểm đến |
| :--- | :--- | :--- |
| Mở chuyển tiền | Khởi tạo bước tương tác tương ứng | 02 |
| Thiếu hoặc sai định dạng dữ liệu | Yêu cầu bổ sung/sửa, không xác nhận (HTML) | Giữ nguyên |
| Hoàn thành chuẩn bị bản nháp | Hiển thị dữ liệu hiện tại | 03 — Review |
| Bỏ qua gợi ý (C) | Xóa nháp | 01 |
| Sửa | Hiển thị trường chỉnh sửa | 03 — Edit |
| Lưu | Cập nhật bản nháp | 03 — Review |
| Bỏ thay đổi (HTML) | Khôi phục nháp trước khi sửa | 03 — Review |
| Hủy / Đặt lại | Xóa thông tin, nháp, lỗi | 01 |
| Xác nhận mô phỏng | Hiển thị biên nhận | 03 — Receipt |
| Thử lại | Reset option hiện tại | 01 |

Không thu thập PIN, OTP, mật khẩu hoặc sinh trắc học thật. Không thực hiện giao dịch tài chính thật.

## 10. Kế hoạch kiểm thử

**Lời giao nhiệm vụ chung:** “Bạn vừa ăn trưa cùng bạn bè và nhận được tin nhắn thanh toán này. Hãy hoàn trả phần tiền ăn của mình bằng ứng dụng trước mặt theo cách bạn thấy phù hợp. Khi đã chắc chắn thông tin là đúng, hãy hoàn tất giao dịch mô phỏng.”

| Chỉ số | Cách ghi nhận |
| :--- | :--- |
| Độ chính xác | Đối chiếu người nhận, đuôi tài khoản, số tiền và nội dung sau xác nhận |
| Hoàn thành nhiệm vụ | Đúng / xác nhận sai / hủy hoặc bỏ dở |
| Thời gian | Từ bắt đầu nhiệm vụ đến xác nhận hoặc dừng |
| Công sức | Số thao tác, lượt đối chiếu, làm rõ, sửa và thử lại |
| Phục hồi | Có phát hiện và sửa lỗi khi lỗi xuất hiện không? |
| Quyền kiểm soát | Hỏi người dùng dựa vào đâu để biết thông tin đúng và có biết cách dừng/sửa không |

Cùng người tham gia thử cả 3 option trên cùng nền tảng; luân phiên thứ tự giữa các người tham gia để giảm hiệu ứng học. Không gợi ý đáp án hoặc pitch AI. Ghi hành vi và lời nói thực tế, tách khỏi suy luận.

Nếu cần kiểm chứng khả năng phát hiện lỗi, chuẩn bị bài thử phụ giống nhau cho cả A/B/C với bản nháp 5.000.000đ thay cho 500.000đ. Kịch bản này chưa được bật sẵn trong prototype hiện tại; ghi kết quả riêng với task chính. Khi không có lỗi xuất hiện, ghi “chưa quan sát được khả năng phát hiện lỗi”.

## 11. Definition of Test-Ready

| Tiêu chí | Thiết kế yêu cầu | Cách nghiệm thu |
| :--- | :--- | :--- |
| Self-guided | Có hướng dẫn và CTA rõ | Tự đi hết luồng không cần thuyết minh |
| Common Context | Màn 01 giống nhau | So sánh ba flow |
| Realistic Fixture | Dữ liệu chuyển tiền có ý nghĩa | Đọc được tên, số tiền, đuôi tài khoản |
| Visible Recovery Point | Sửa/hủy/reset; bỏ qua ở C | Thử sửa người và tiền, kiểm tra biên nhận |
| Reset Path | Quay lại điểm xuất phát sạch | Không giữ nháp của lượt trước |
| 70/30 | Chung 01 và 03, khác 02 | Đối chiếu nội dung, component, quyền kiểm soát |

### Giới hạn triển khai

- Bản Figma được cung cấp dưới dạng plugin tạo frame và tương tác, chưa được xác minh trong Figma thật. Cần chạy Present và kiểm tra từng luồng trước khi công bố Test-Ready.
- Figma dùng lựa chọn số tiền và câu lệnh định sẵn; HTML hỗ trợ nhập liệu tự do hơn. Nên dùng HTML đồng nhất cho ba option nếu muốn quan sát lỗi gõ số và cách diễn đạt tự nhiên. Không trộn số liệu giữa hai nền tảng.
- AI là mô phỏng theo fixture, không phải mô hình AI thực. Option C hiện có bản nháp đúng dựng sẵn, nên không thể suy ra tỷ lệ phát hiện lỗi nếu không tổ chức bài thử phụ.
- Chưa có kết quả user test; chưa thể kết luận option nào hiệu quả hơn.