# K5-Track1-Day19-1236
## 1. Khoá Hypothesis Problem
**Hypothesis Problem nhóm làm tiếp**: Khi cần chuyển tiền cho bạn bè hoặc người thân bằng cách nhập thông tin giao dịch thủ công trên ví điện tử hoặc ứng dụng ngân hàng, người dùng gặp khó khăn trong việc đảm bảo chuyển đúng người và đúng số tiền bởi vì thông tin người nhận có thể trùng tên và số tiền dễ bị nhập nhầm chữ số, dẫn đến mất thêm thời gian kiểm tra, phải thực hiện lại thao tác hoặc phát sinh giao dịch sai.

**Bằng chứng:**
- Đã xảy ra tình trạng chuyển nhầm người: “Rồi nhiều khi mà có những người bạn mà tên giống nhau ấy thì mình còn bị chuyển nhầm nữa.”
- Đã xảy ra tình trạng chuyển sai số tiền: “Có khi là chuyển thì bị chuyển thiếu, chuyển thừa. Ví dụ phải đếm lại số 0 nhưng mà chuyển đúng 500 như thế hay chuyển 5 triệu.”
- Cả hai người tham gia đều có hành vi kiểm tra lại số tiền trước khi xác nhận giao dịch. Trong đó, một người phải đếm lại các chữ số 0 và dò tên người nhận để tránh sai sót.

**Ẩn số then chốt chưa được chứng minh**
- Khó khăn trong việc xác định người nhận và số tiền có xảy ra thường xuyên và đủ nghiêm trọng đối với nhóm người dùng mục tiêu hay không?
- Các phương thức hiện tại như quét QR và danh sách người nhận gần đây đã giải quyết vấn đề ở mức nào?
- Người dùng có thể phát hiện và sửa thông tin sai trên giao dịch được chuẩn bị sẵn mà không phải bỏ ra nhiều công sức kiểm tra hơn cách hiện tại hay không?

## 2. Mở lại Solution Parking Lot (Tái sử dụng kho ý tưởng)

### 2.1. Rà soát Solution Parking Lot ngày 17

| STT ngày 17 | Hướng giải quyết đã có | AI / Không AI | Quyết định |
| :--- | :--- | :--- | :--- |
| 1 | Tạo lối tắt chuyển tiền cho những người nhận thường xuyên | Không AI | Giữ trong Parking Lot. Có thể giảm công sức tìm kiếm nhưng chưa xử lý trực tiếp việc nhập sai số tiền. |
| 2 | Sử dụng mã QR chứa sẵn thông tin người nhận và số tiền | Không AI | Giữ trong Parking Lot. Là workaround hữu ích đã được ghi nhận đối với thao tác quét QR; bài test lần này giới hạn ở tình huống không có QR. |
| 3 | Cho phép lưu mẫu giao dịch và sử dụng lại | Không AI | Giữ trong Parking Lot. Phù hợp giao dịch lặp lại nhưng có thể không phù hợp khi số tiền thay đổi. |
| 4 | Rút gọn quy trình nhập thông tin trên cùng một màn hình | Không AI | **Chọn Option A — User-Led / No-Inference.** |
| 5 | Chuyển tiền bằng câu lệnh văn bản hoặc giọng nói | AI | **Chọn Option B — User-Initiated AI Draft.** |
| 6 | Gợi ý người nhận và số tiền dựa trên lịch sử giao dịch | AI | **Chọn Option C — AI-Initiated Suggestion with Review.** |
| 7 | Trích xuất thông tin thanh toán từ tin nhắn hoặc hình ảnh do người dùng cung cấp | AI | Giữ trong Parking Lot. Có thể là một hướng khác để chuẩn bị giao dịch, nhưng chưa cần phát triển thành option riêng cho bài test này. |

Nhóm không bổ sung ý tưởng mới vào Parking Lot. Ba option được cụ thể hóa từ các hướng số 4, 5 và 6 theo Hypothesis Problem đã cập nhật. Option A có cơ chế kiểm tra xác định, không suy luận; Option B chỉ tạo bản nháp khi người dùng yêu cầu; Option C chủ động gợi ý bản nháp từ dữ liệu có sẵn trong phạm vi cho phép.

### 2.2. Ba Solution Hypotheses

| Option | Giải pháp được chọn | Giả thuyết giải pháp | Điều có thể làm giả thuyết giải pháp suy yếu |
| :--- | :--- | :--- | :--- |
| **A — User-Led / No-Inference** | Chuyển tiền thủ công có hỗ trợ phân biệt người nhận và kiểm tra số tiền. | Nếu người dùng tự chọn người nhận, tự nhập số tiền và được hỗ trợ đối chiếu bằng thông tin rõ ràng, họ có thể giảm sai sót mà không cần giao quyền suy luận cho AI. | Người dùng vẫn chọn nhầm người, nhập nhầm số tiền hoặc phải bỏ quá nhiều công sức kiểm tra dù thông tin đã được trình bày rõ. |
| **B — User-Initiated AI Draft** | Người dùng chủ động yêu cầu AI chuẩn bị giao dịch bằng câu lệnh. | Nếu AI chuyển ý định do người dùng diễn đạt thành bản nháp có thể kiểm tra và chỉnh sửa, người dùng có thể giảm lỗi nhập liệu và công sức chuẩn bị mà vẫn giữ quyền quyết định. | Người dùng khó diễn đạt yêu cầu, AI hiểu sai hoặc công sức kiểm tra và sửa bản nháp lớn hơn cách thủ công. |
| **C — AI-Initiated Suggestion with Review** | AI chủ động gợi ý giao dịch dựa trên ngữ cảnh thanh toán và lịch sử giao dịch được phép sử dụng. | Nếu AI chuẩn bị trước một bản nháp có căn cứ, người dùng có thể giảm công sức chuẩn bị giao dịch và tập trung vào kiểm tra các thông tin quan trọng. | Gợi ý sai người, sai số tiền, sai thời điểm; người dùng khó hiểu căn cứ gợi ý hoặc chấp nhận bản nháp mà không phát hiện lỗi. |

**Nguyên tắc phân quyền kế thừa:** tăng dần mức độ chủ động của AI trong việc chuẩn bị thông tin, nhưng giữ quyền quyết định, sửa, hủy và xác thực thanh toán ở người dùng. Không option nào được phép tự chuyển tiền.

---

## 3. Thiết lập Bản Hợp Đồng So Sánh (Comparison Contract)

### 3.1. Những thành tố bắt buộc giữ nguyên (70% Invariants)

| Thành phần giữ nguyên | Mô tả quy định cụ thể | Quyết định thống nhất chung cho cả 3 Option (A / B / C) |
| :--- | :--- | :--- |
| **Target User (Người dùng mục tiêu)** | Cùng một đối tượng cụ thể trải nghiệm bài test, không đổi vai giữa các option. | Người đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử/app ngân hàng trong 7 ngày gần đây. Ưu tiên người từng tìm người nhận theo tên hoặc nhập số tiền thủ công. Cùng một người tham gia trải nghiệm cả A, B, C. |
| **Situation (Bối cảnh phát sinh)** | Cùng một tình huống cụ thể khi vấn đề xảy ra. | Sau khi ăn trưa cùng bạn bè, người dùng cần hoàn trả 500.000đ cho một người bạn tên Lan. Người dùng đã đăng nhập vào ứng dụng, có thông tin nhận tiền trong tin nhắn nhưng không có mã QR. Danh sách người nhận có hai người cùng tên Lan. |
| **Task (Nhiệm vụ cần thực hiện)** | Cùng một mục tiêu công việc ở cả ba prototype. | Dựa vào thông tin thanh toán trong tin nhắn mẫu, thực hiện một giao dịch trả tiền ăn trưa cho đúng người bạn. Kiểm tra và sửa thông tin nếu cần, sau đó xác nhận giao dịch mô phỏng khi đã chắc chắn. |
| **Desired Outcome (Kết quả mong đợi)** | Cùng một chuẩn đầu ra thành công. | Giao dịch mô phỏng được xác nhận bởi người dùng, đúng Lan Nguyễn (tài khoản đuôi 4821), đúng 500.000đ, nội dung “Tiền ăn trưa”. Người dùng có thể kiểm tra, sửa hoặc hủy trước khi xác nhận. Mong muốn giảm công sức kiểm tra mà không đánh đổi độ chính xác hay quyền kiểm soát. |
| **Content / Data Fixture (Dữ liệu thử nghiệm mẫu)** | Dùng chung dữ liệu thô và nguồn thông tin. | Cùng tin nhắn thanh toán, danh sách hai người nhận trùng tên, lịch sử giao dịch và số dư giả lập. Các option dùng chung dữ liệu tại mục 2.2; không option nào được cung cấp thêm dữ liệu bí mật để có lợi thế. |

### 3.2. Content / Data Fixture dùng chung

Toàn bộ dữ liệu dưới đây là **dữ liệu giả lập để thử prototype**, không phải thông tin cá nhân hoặc giao dịch thực tế thu thập từ phỏng vấn.

**Tin nhắn thanh toán mẫu (hiển thị cho người dùng ở cả ba option):**

> Lan Nguyễn: “Tiền ăn trưa hôm nay của bạn là 500 nghìn nhé. Chuyển giúp mình vào tài khoản Ngân hàng X, đuôi 4821.”

| Loại dữ liệu | Giá trị mẫu dùng chung |
| :--- | :--- |
| Người nhận 1 | Tên hiển thị: Lan; tên chủ tài khoản: Lan Nguyễn; Ngân hàng X; tài khoản `•••• 4821`. |
| Người nhận 2 | Tên hiển thị: Lan; tên chủ tài khoản: Lan Trần; Ngân hàng X; tài khoản `•••• 9173`. |
| Lịch sử giao dịch 1 | Lan Nguyễn — 5.000.000đ — nội dung: “Tiền chuyến đi”. |
| Lịch sử giao dịch 2 | Lan Trần — 500.000đ — nội dung: “Tiền mua đồ”. |
| Số dư giả lập | 10.000.000đ; không tạo rào cản thiếu số dư. |
| Số tiền cần chuyển | 500.000đ (Năm trăm nghìn đồng). |
| Nội dung giao dịch cần đạt | Tiền ăn trưa. |
| Trạng thái ban đầu | Đã đăng nhập, chưa có giao dịch nào được thực hiện. |
| Xác thực | Cùng một thao tác xác nhận/PIN mô phỏng; không thu thập PIN, OTP hoặc sinh trắc học thật. |

Lịch sử cố ý có một giao dịch khác số tiền với Lan Nguyễn và một giao dịch cùng số tiền với Lan Trần, để kiểm tra khả năng phân biệt người nhận và số tiền. Tin nhắn hiện tại cung cấp đủ căn cứ cho đáp án đúng; lịch sử chỉ là nguồn tham khảo, không được coi là yêu cầu thanh toán mới.

Trong A, người dùng trực tiếp đọc và đối chiếu dữ liệu. Trong B và C, hệ thống AI mô phỏng có thể sử dụng cùng tập dữ liệu trong phạm vi quyền truy cập đã giả định thống nhất. Không dùng thêm dữ liệu ngoài fixture.

**Lời giao nhiệm vụ trung tính (đọc giống nhau cho cả A, B, C):**

> Bạn vừa ăn trưa cùng bạn bè và nhận được tin nhắn thanh toán này. Hãy hoàn trả phần tiền ăn của mình bằng ứng dụng trước mặt theo cách bạn thấy phù hợp. Khi đã chắc chắn thông tin giao dịch là đúng, hãy hoàn tất giao dịch mô phỏng.

### 3.3. Các điều kiện kiểm thử bổ sung cần giữ nguyên

- Cùng thiết bị, độ hoàn thiện prototype, tập thông tin người dùng có thể xem và quy tắc xác nhận cuối cùng.
- Cùng khả năng xem tên chủ tài khoản, ngân hàng, đuôi tài khoản, số tiền dạng số và chữ, nội dung; cùng quyền sửa và hủy giao dịch trước khi xác nhận.
- Cùng điểm bắt đầu tính thời gian: khi giao nhiệm vụ và mở màn hình bắt đầu của ứng dụng đã đăng nhập. Kết thúc khi người dùng xác nhận giao dịch mô phỏng hoặc bỏ dở.
- Không thay đổi độ khó của dữ liệu hoặc cố tình làm Option A bất tiện để AI có lợi thế. Không giả lập lỗi đăng nhập vì pain này nằm ngoài phạm vi Hypothesis Problem đang thử.
- Không bắt buộc thứ tự thao tác giống nhau vì đó là điểm khác biệt của cơ chế. Nếu có nhiều người tham gia, luân phiên thứ tự A/B/C để giảm hiệu ứng học; ghi nhận việc lặp lại cùng fixture có thể khiến lần thử sau nhanh hơn.
- Không chuyển tiền thật. Các hành động AI và xác thực đều được mô phỏng; người tham gia được thông báo rõ phạm vi thử nghiệm.

---

### 3.4. Những thành tố bắt buộc phải khác biệt (30% Variables across A/B/C)

| Tiêu chí phân kỳ | Option A — User-Led / No-Inference | Option B — User-Initiated AI Draft | Option C — AI-Initiated Suggestion with Review |
| :--- | :--- | :--- | :--- |
| **Solution Mechanism (Cơ chế vận hành)** | Người dùng tự tạo giao dịch. Hệ thống hỗ trợ kiểm tra bằng quy tắc xác định: phân biệt tên chủ tài khoản, ngân hàng, đuôi tài khoản; định dạng số tiền và hiển thị số tiền bằng chữ. Không tự chọn người nhận hoặc suy luận số tiền. | AI diễn giải câu lệnh do người dùng chủ động nhập/nói, đối chiếu với dữ liệu được phép sử dụng, tạo bản nháp giao dịch. Nếu không đủ căn cứ, AI yêu cầu người dùng làm rõ trước khi tạo bản nháp đầy đủ. | AI chủ động nhận diện một yêu cầu thanh toán có thể liên quan khi người dùng mở app, đối chiếu tin nhắn và lịch sử để gợi ý bản nháp. Người dùng có thể chấp nhận để xem xét tiếp, sửa, bỏ qua hoặc hủy gợi ý. Nếu chưa đủ căn cứ thì chỉ yêu cầu làm rõ, không đoán chắc người nhận/số tiền. |
| **User Action (Người dùng làm gì?)** | Đọc tin nhắn, tự tìm và chọn đúng Lan, nhập 500.000đ và nội dung, kiểm tra, sửa nếu cần rồi xác nhận. | Chủ động diễn đạt ý định chuyển tiền; trả lời câu hỏi làm rõ nếu có; kiểm tra người nhận, số tiền, nội dung trong bản nháp; sửa nếu cần và tự xác nhận. | Xem gợi ý giao dịch được chuẩn bị trước; kiểm tra căn cứ, người nhận, số tiền và nội dung; chấp nhận hoặc sửa/hủy; tự xác nhận nếu muốn tiếp tục. Không cần bắt đầu bằng câu lệnh. |
| **AI Action (AI làm gì?)** | Không sử dụng AI. Hệ thống chỉ định dạng, kiểm tra dữ liệu theo quy tắc cố định và hiển thị thông tin để người dùng đối chiếu. | Trích xuất ý định, người nhận, số tiền và lời nhắn từ câu lệnh; phân giải tên bằng ngữ cảnh có căn cứ; chuẩn bị bản nháp; hỏi lại khi dữ liệu mơ hồ hoặc mâu thuẫn. | Chủ động suy luận giao dịch có thể cần thực hiện từ tin nhắn thanh toán hiện tại và lịch sử; tạo bản nháp đề xuất có căn cứ; đánh dấu điểm chưa chắc chắn và yêu cầu người dùng quyết định. Không tự xác thực hoặc thực thi giao dịch. |
| **Trigger (Điểm kích hoạt)** | Người dùng chọn chức năng chuyển tiền; kiểm tra theo quy tắc được kích hoạt khi người dùng chọn người nhận hoặc nhập dữ liệu. Không có trigger AI. | Người dùng chủ động gửi câu lệnh hoặc yêu cầu AI hỗ trợ. Trước thời điểm đó, AI không tạo bản nháp. | Hệ thống chủ động đề xuất khi người dùng mở ứng dụng và có yêu cầu thanh toán liên quan trong ngữ cảnh đã được cấp quyền. Không cần người dùng gọi AI trước. |
| **Primary Trade-off (Sự đánh đổi chính)** | Kiểm soát trực tiếp, dễ hiểu và không có rủi ro AI suy luận sai; đổi lại người dùng vẫn phải tìm kiếm, nhập và đối chiếu thủ công, vẫn có thể nhập sai. | Có thể giảm công sức nhập liệu trong khi người dùng kiểm soát thời điểm sử dụng AI; đổi lại phải diễn đạt ý định và có thể tốn công làm rõ hoặc sửa lỗi AI. | Có thể giảm nhiều công sức khởi tạo giao dịch; đổi lại phụ thuộc vào chất lượng ngữ cảnh, có nguy cơ gợi ý nhầm, gợi ý không đúng lúc và tạo tâm lý tin tưởng quá mức vào bản nháp. |

### 3.5. Luồng hoạt động của từng phương án

#### Option A — Người dùng tự tạo giao dịch (No-Inference)

Mở chức năng chuyển tiền → Tự chọn người nhận bằng thông tin định danh → Tự nhập số tiền và nội dung → Kiểm tra giao dịch (số tiền dạng số/chữ, tên chủ tài khoản, đuôi tài khoản) → Sửa nếu cần → Người dùng xác nhận.

- Hệ thống không suy luận Lan nào là người nhận đúng, cũng không xác định thay người dùng số tiền cần chuyển.
- Đây là phương án đối chứng có chất lượng, không phải bản thủ công cố tình thiết kế kém.

#### Option B — Người dùng gọi AI tạo bản nháp (User-Initiated)

Mở ứng dụng → Người dùng nhập hoặc nói ý định chuyển tiền → AI đối chiếu thông tin, hỏi lại nếu chưa đủ căn cứ → Tạo bản nháp → Người dùng kiểm tra/sửa → Người dùng xác nhận.

Ví dụ câu lệnh có thể được người dùng tự diễn đạt: “Chuyển 500 nghìn cho Lan tiền ăn trưa”. Đây là ví dụ về cơ chế, không phải câu lệnh bắt buộc mà người điều phối đọc sẵn trong bài test. Nếu chỉ có tên Lan mà không đủ căn cứ phân biệt hai người, AI phải hỏi lại thay vì tự chọn.

#### Option C — AI chủ động gợi ý giao dịch (AI-Initiated with Review)

Mở ứng dụng → AI phát hiện ngữ cảnh yêu cầu hoàn trả tiền ăn trưa → AI chủ động đề xuất bản nháp → Người dùng xem căn cứ, kiểm tra/sửa hoặc bỏ qua → Người dùng xác nhận nếu muốn thực hiện.

Ví dụ gợi ý mô phỏng: Lan Nguyễn (`•••• 4821`) — 500.000đ — Tiền ăn trưa; căn cứ: tin nhắn thanh toán hiện tại. AI không dùng số tiền 5.000.000đ từ lịch sử để thay thế số tiền trong yêu cầu hiện tại. Nếu có mâu thuẫn chưa thể giải quyết, hệ thống dừng tại bước làm rõ và để người dùng quyết định.

---

## 4. Distance Check (Kiểm tra khoảng cách giải pháp)

- **Option A khác Option B ở chỗ:** Trong A, người dùng tự xác định và nhập toàn bộ thông tin, hệ thống chỉ hỗ trợ kiểm tra theo quy tắc. Trong B, người dùng giao công việc diễn giải ý định và tạo bản nháp cho AI sau khi chủ động yêu cầu, sau đó tập trung kiểm tra và chỉnh sửa.
- **Option B khác Option C ở chỗ:** Trong B, quyền khởi tạo bản nháp thuộc người dùng thông qua một yêu cầu rõ ràng. Trong C, AI chủ động nhận diện ngữ cảnh và đề xuất bản nháp trước khi người dùng ra lệnh. Hai phương án khác nhau về quyền khởi tạo, nguồn xác lập ý định và mức độ chủ động của AI.
- **Option A khác Option C ở chỗ:** Trong A, người dùng chịu trách nhiệm khởi tạo, tìm người nhận và nhập dữ liệu giao dịch. Trong C, AI đảm nhận việc nhận diện cơ hội thanh toán và chuẩn bị bản nháp; người dùng giữ vai trò giám sát, sửa, bỏ qua và phê duyệt cuối cùng.

### 4.1. Phổ tự trị Người – AI (Human–AI Autonomy Spectrum)

**Option A — Không suy luận / User-Led** → **Option B — AI tạo bản nháp theo yêu cầu / User-Initiated** → **Option C — AI chủ động gợi ý / AI-Initiated with Review**

| Quyền hoặc phần việc | Option A | Option B | Option C |
| :--- | :--- | :--- | :--- |
| Khởi tạo ý định thanh toán | Người dùng | Người dùng | AI nhận diện khả năng có nhu cầu; người dùng quyết định có tiếp tục hay không |
| Xác định thông tin giao dịch ban đầu | Người dùng | AI theo yêu cầu, người dùng làm rõ khi cần | AI chủ động đề xuất, người dùng làm rõ khi cần |
| Kiểm tra và chỉnh sửa | Người dùng, hệ thống hỗ trợ theo quy tắc | Người dùng, AI hỗ trợ chuẩn bị | Người dùng, AI hỗ trợ chuẩn bị và giải thích căn cứ |
| Quyết định bỏ qua hoặc hủy | Người dùng | Người dùng | Người dùng |
| Phê duyệt và xác thực cuối cùng | Người dùng | Người dùng | Người dùng |
| Tự động chuyển tiền không cần xác nhận | Không | Không | Không |

Mức tự trị của AI chỉ tăng ở khâu khởi tạo và chuẩn bị giao dịch. Quyền thực hiện giao dịch tài chính không tăng theo mức tự trị của AI.
## 5. Human–AI Design Pass

Phạm vi rà soát tập trung vào **điểm tương tác then chốt (critical interaction)** của từng phương án trong cùng kịch bản hoàn trả 500.000đ ("Tiền ăn trưa") cho Lan Nguyễn (`•••• 4821`) khi có hai người cùng tên Lan và lịch sử giao dịch gây nhiễu (Lan Nguyễn 5.000.000đ "Tiền chuyến đi", Lan Trần 500.000đ "Tiền mua đồ"). Không chuyển tiền thật; quyền xác thực/chuyển tiền cuối cùng luôn thuộc về người dùng.

### 5.1. Bốn Quyết Định Thiết Kế Cốt Lõi (The 4 Design Pillars)

* **1. Expectation (Thiết lập kỳ vọng ban đầu):**
  * *Option A (User-Led / No-Inference):* Người dùng nhận diện rõ đây là luồng nhập và đối chiếu thủ công có hỗ trợ hiển thị thông tin kiểm tra (tên chủ tài khoản, ngân hàng, 4 số cuối tài khoản, số tiền dạng số và chữ, nội dung), không có AI tự đoán hay điền thay.
  * *Option B (User-Initiated AI Draft):* Người dùng hiểu AI chỉ hoạt động khi được chủ động ra lệnh (gõ hoặc nói) và chỉ tạo **bản nháp** để kiểm tra lại, không tự chuyển tiền; nếu thiếu căn cứ phân biệt hai người tên Lan thì hệ thống sẽ hỏi lại.
  * *Option C (AI-Initiated Suggestion with Review):* Người dùng hiểu hệ thống có thể chủ động gợi ý bản nháp từ ngữ cảnh/lịch sử khi mở tính năng, nhưng chỉ là đề xuất chờ người dùng duyệt, sửa hoặc bỏ qua (gắn nhãn rõ *"Gợi ý nháp — Chưa chuyển"*).
* **2. Role & Agency (Phân vai & Quyền tự trị):**
  * *Option A:* Người dùng tự tìm/chọn người nhận, tự nhập số tiền và nội dung, tự đối chiếu rồi xác nhận. Hệ thống chỉ định dạng và hiển thị thông tin kiểm tra (**Don't Act** đối với suy luận/tự chuyển tiền).
  * *Option B:* Người dùng diễn đạt ý định và trả lời câu hỏi làm rõ (nếu có); AI trích xuất thông tin từ câu lệnh, đối chiếu dữ liệu được phép và tạo bản nháp (**Ask** khi trình bản nháp hoặc hỏi lại khi mơ hồ; **Don't Act** khi xác nhận chuyển tiền).
  * *Option C:* Hệ thống phát hiện ngữ cảnh thanh toán và đề xuất bản nháp kèm căn cứ; người dùng rà soát, sửa/bỏ qua và tự xác nhận (**Ask** khi gợi ý/cảnh báo; **Don't Act** khi xác nhận chuyển tiền hoặc tự ghi đè khi còn mơ hồ).
  * *Cái giá khi sai (Cost of Failure):* Nhầm Lan Nguyễn (`•••• 4821`) sang Lan Trần (`•••• 9173`) hoặc nhầm 500.000đ sang 5.000.000đ sẽ dẫn đến chuyển nhầm người/sai tiền, mất công liên hệ hoàn lại hoặc mất thời gian kiểm tra lại. Lỗi tiềm ẩn được làm rõ trên màn hình xác nhận trước khi chốt.
* **3. Evidence & Uncertainty (Minh chứng & Độ bất định):**
  * *Option A:* Hiển thị trực tiếp thông tin định danh đối chiếu (tên chủ tài khoản, ngân hàng, đuôi TK `4821` / `9173`, số tiền quy đổi chữ) ngay tại bước kiểm tra để người dùng tự đối chiếu với tin nhắn.
  * *Option B:* Phân tách rõ phần thông tin trích từ câu lệnh và phần đối chiếu từ dữ liệu/lịch sử; khi gặp dữ liệu mơ hồ hoặc trùng tên chưa đủ căn cứ, hiển thị yêu cầu làm rõ thay vì tự chọn bừa.
  * *Option C:* Hiển thị dòng **"Căn cứ gợi ý"** (ví dụ: tin nhắn thanh toán hiện tại *"Tiền ăn trưa · 500 nghìn · đuôi 4821"*, phân biệt với lịch sử 5.000.000đ *"Tiền chuyến đi"*) và gắn nhãn cảnh báo khi thông tin cần kiểm tra kỹ.
* **4. Control & Recovery (Kiểm soát & Phục hồi):**
  * Cả 3 option đều có **Preview** (xem lại trước khi xác nhận), **Edit** (sửa trực tiếp người nhận, số tiền, nội dung), **Reject / Dismiss** (bỏ qua gợi ý / hủy bản nháp), và **Undo / Back** (quay lại bước trước).
  * Nếu bản nháp ở Option B hoặc Option C sai người nhận/số tiền hoặc hiểu sai ý định, người dùng có thể bấm **Sửa**, **Bỏ qua gợi ý**, hoặc **Quay lại tự nhập** mà không làm mất bối cảnh nhiệm vụ hay kẹt luồng.

### 5.2. Human–AI Decision Table (Ma trận quyết định thiết kế)

| Trụ cột thiết kế Human–AI | Option A — User-Led / No-Inference | Option B — User-Initiated AI Draft | Option C — AI-Initiated Suggestion with Review |
| :--- | :--- | :--- | :--- |
| **1. Expectation (Kỳ vọng):** Người dùng hiểu năng lực và giới hạn của AI bằng cách nào? | Không dùng AI suy luận; hiển thị rõ thông tin định danh và số tiền dạng số + chữ để tự đối chiếu thủ công. | Ghi chú rõ AI chỉ tạo **bản nháp** theo câu lệnh và hỏi lại nếu thiếu căn cứ; không tự chuyển tiền. | Gắn nhãn **"Gợi ý nháp"** và nêu rõ căn cứ để người dùng biết đây là đề xuất cần kiểm tra, chưa thực thi giao dịch. |
| **2. Role & Agency (Phân vai):** AI sẽ Act, Ask hay Don't Act ở thời điểm then chốt? Vì sao? | **Don't Act** (không suy luận AI). Người dùng trực tiếp chọn/nhập và xác nhận để giữ toàn quyền kiểm soát. | **Ask** khi trình bản nháp hoặc hỏi lại khi trùng tên/mơ hồ; **Don't Act** khi chuyển tiền. Cần xác nhận vì liên quan tiền bạc và dễ trùng tên. | **Ask** khi gợi ý bản nháp kèm căn cứ/cảnh báo; **Don't Act** khi chuyển tiền. Cần người dùng duyệt để tránh chuyển nhầm người/số tiền. |
| **3. Evidence (Minh chứng):** Căn cứ trích dẫn và độ bất định được giao diện biểu thị ra sao? | Hiển thị đầy đủ tên chủ TK, ngân hàng, đuôi TK (`4821` / `9173`) và số tiền bằng chữ ngay tại bước kiểm tra. | Chỉ rõ thông tin từ câu lệnh và điểm cần xác nhận; hiện câu hỏi làm rõ khi có hai người cùng tên Lan hoặc thiếu thông tin. | Hiển thị **"Căn cứ gợi ý"** (tin nhắn/lịch sử liên quan) và gắn cảnh báo khi có thông tin cần kiểm tra kỹ hoặc dễ nhầm lẫn. |
| **4. Control & Recovery (Kiểm soát):** Người dùng can thiệp (Edit/Undo/Stop) và phục hồi khi AI sai bằng cách nào? | Sửa trực tiếp các trường, bấm **Quay lại** để đổi lựa chọn, hoặc **Hủy** trước khi xác nhận mô phỏng. | Bấm **Sửa** trên bản nháp, **Bỏ qua/Xóa nháp**, **Quay lại** sửa câu lệnh, hoặc chuyển sang nhập thủ công. | Bấm **Sửa** trực tiếp trên gợi ý, **Bỏ qua gợi ý** để tự thao tác, hoặc **Hủy** luồng mà không mất dữ liệu bối cảnh. |

### 5.3. Rà soát Dữ liệu & Phản hồi (Feedback & Data Check)
* **Tác động của phản hồi trong phiên test:** Thao tác bỏ qua hoặc sửa gợi ý chỉ cập nhật trạng thái bản nháp hiện tại của người dùng trong phiên thử nghiệm; không tự động thay đổi dữ liệu fixture ngầm làm lệch so sánh giữa A, B và C.
* **Quyền riêng tư & dữ liệu:** Chỉ dùng dữ liệu giả lập chung (tin nhắn mẫu, 2 người tên Lan, 2 dòng lịch sử, số dư mô phỏng), không dùng dữ liệu thật và không thu thập PIN/OTP/sinh trắc học thật.

**Gate 3 Check (Human Control):** Cả 3 option đều phân định rõ quyền Người – AI, giữ bước xác nhận cuối cùng ở người dùng và có đường sửa/bỏ qua/quay lại khi kết quả chưa đúng

## 6. Xây dựng Micro-prototype & Kịch bản kiểm thử (Chặng 4 & Chặng 5)

### 6.1. Micro-prototype đã dựng (Chặng 4 — 3 chế độ trên cùng 1 HTML)
Nhóm đã dựng prototype HTML 3 bước (Bước 1/3: Bối cảnh thanh toán; Bước 2/3: Chuẩn bị giao dịch; Bước 3/3: Kiểm tra & xác nhận, kèm biên nhận mô phỏng và nút **Đặt lại**) chia sẻ 70% bối cảnh chung (tin nhắn Lan Nguyễn 12:24, danh bạ `Lan Nguyễn · •••• 4821` và `Lan Trần · •••• 9173`, lịch sử đối chiếu, số dư `10.000.000đ`), khác biệt ở cơ chế tương tác:
* **Option A (User-Led / No-Inference):** Tự chọn người nhận, tự nhập số tiền (kèm quy đổi chữ tiếng Việt) và nội dung, sau đó kiểm tra/sửa/hủy và xác nhận mô phỏng.
* **Option B (User-Initiated AI Draft):** Tự nhập câu lệnh chuyển tiền để hệ thống trích xuất người nhận, số tiền và nội dung (báo lỗi/yêu cầu làm rõ nếu thiếu thông tin, trùng hai người nhận hoặc vượt số dư) trước khi sang bước kiểm tra & xác nhận.
* **Option C (AI-Initiated Suggestion with Review):** Khi mở chuyển tiền, hệ thống gợi ý sẵn bản nháp (`Lan Nguyễn · •••• 4821`, `500.000đ`, `Năm trăm nghìn đồng · Tiền ăn trưa`) kèm dòng **Căn cứ** đối chiếu tin nhắn và lịch sử; người dùng có thể bỏ qua gợi ý, sửa hoặc xác nhận mô phỏng.

### 6.2. Kịch bản kiểm thử & Tiêu điểm quan sát (Chặng 5)
* **Relevant Context Question (tối đa 2 phút đầu):** *"Gần đây khi cần chuyển tiền cho bạn bè hoặc người thân qua ví điện tử hay app ngân hàng, bạn có từng gặp khó khăn hay lo ngại gì trong việc chọn đúng người nhận hoặc nhập đúng số tiền không?"*
* **Outcome Task (đọc giống nhau cho cả A, B, C):** *"Bạn vừa ăn trưa cùng bạn bè và nhận được tin nhắn thanh toán này. Hãy hoàn trả phần tiền ăn của mình bằng ứng dụng trước mặt theo cách bạn thấy phù hợp. Khi đã chắc chắn thông tin giao dịch là đúng, hãy hoàn tất giao dịch mô phỏng."*
* **7 hành vi quan sát:** `First Action`, `Hesitation` (>3s), `Evidence Read / Ignored`, `Misunderstanding`, `Help Needed`, `Correction / Recovery`, `Selected Option & Trade-offs`.
* **Quy tắc điều phối:** Chỉ người dùng thao tác; giữ nguyên Task cho A/B/C; không giải thích nút/icon hộ; không lấp khoảng trống im lặng; không hỏi *"Bạn có thích không?"*; dùng câu hỏi dội ngược hoặc 3 câu cứu hộ (*Think-Aloud*, dự định bước tiếp theo, phản hồi giúp yên tâm nhất) khi người dùng dừng lại.

---

## 7. Kiểm thử & Tổng hợp (Chặng 6 — Điền sau khi chạy test)

### 7.1. Phiếu ghi nhận phản hồi từng phiên (Fact-First & 4 Tầng Tư Duy)

#### Phiên 1 — Người điều phối: [Họ tên / MaHV1] · Tester 1: [Mã/Tên ẩn danh]
* **Thứ tự trải nghiệm:** [Ví dụ: A → B → C]
* **Hành vi quan sát (First Action, Hesitation, Evidence Read/Ignored, Misunderstanding, Help Needed, Correction/Recovery, Selected Option & Trade-offs):** [Điền sau test]
* **OBSERVED:** [Điền sau test]
* **INTERPRETED:** [Điền sau test]
* **DECIDED — NEXT CHANGE:** [Điền sau test]
* **STILL UNPROVEN:** [Điền sau test]

#### Phiên 2 — Người điều phối: [Họ tên / MaHV2] · Tester 2: [Mã/Tên ẩn danh]
* **Thứ tự trải nghiệm:** [Ví dụ: B → C → A]
* **Hành vi quan sát (First Action, Hesitation, Evidence Read/Ignored, Misunderstanding, Help Needed, Correction/Recovery, Selected Option & Trade-offs):** [Điền sau test]
* **OBSERVED:** [Điền sau test]
* **INTERPRETED:** [Điền sau test]
* **DECIDED — NEXT CHANGE:** [Điền sau test]
* **STILL UNPROVEN:** [Điền sau test]

### 7.2. Tổng hợp toàn đội & Chốt Next Change

| Nội dung đối chiếu | Phiên 1 (Tester 1) | Phiên 2 (Tester 2) | Quy luật lặp lại / Điểm đối lập |
| :--- | :--- | :--- | :--- |
| **First Action** | ... | ... | ... |
| **Major Breakdown** | ... | ... | ... |
| **Control Taken** | ... | ... | ... |
| **Selected Option** | Option [...] | Option [...] | ... |
| **Key Trade-off** | ... | ... | ... |

* **1 Next Change duy nhất của nhóm:** [Điền sau khi tổng hợp 2 phiên test]
* **Căn cứ dữ kiện thực tế:** [Điền sau khi tổng hợp 2 phiên test]
* **Still Unproven:** [Điền sau khi tổng hợp 2 phiên test, bao gồm giới hạn cỡ mẫu 2 phiên thử nghiệm với dữ liệu giả lập]
