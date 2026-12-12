# Dashboard Hành Động v2 · Dungbotoimotminh

> **Phân công section (không sửa section của người khác, không đổi tên heading):**
> - §0–§1: cả nhóm chốt chung trong PR scaffold.
> - §2–§6: **ThinkLee04** (Chẩn đoán & Thiết kế) — branch `feat/diagnosis-design`.
> - §7–§8: **zannngyn** (Đo lường & Quyết định) — branch `feat/metrics-decision`.

## 0. Bảng mã dùng chung

Đổi hoặc thêm mã phải báo người kia trước và sửa trong commit riêng.

| Mã | Ý nghĩa | Nối tới |
|---|---|---|
| W1 | Trả lời ticket hỏi chính sách đổi trả/hoàn tiền | M2, M3 |
| W2 | Chuyển cấp ticket khiếu nại lên tuyến 2 | M2 |
| A1 | Nguyên nhân gốc 1 _(ThinkLee04 chốt ở §3)_ | M1, M2 |
| A2 | Nguyên nhân gốc 2 _(tuỳ chọn, ThinkLee04 chốt ở §3)_ | M3 |
| M1 | Sản phẩm · tỷ lệ câu trả lời AI đúng chính sách hiện hành khi QA lấy mẫu | A1 |
| M2 | Workflow · tỷ lệ ticket W1/W2 bị QA trả lại hoặc phải gửi phản hồi lần 2 | A1 |
| M3 | Workflow · thời gian trung vị từ lúc nhận ticket W1 đến lúc gửi phản hồi đầu tiên | A2 |

## 1. Phạm vi

- **Công cụ AI:** Trợ lý tra cứu chính sách nội bộ dựng trên ChatGPT Team (Custom GPT nạp bộ tài liệu chính sách đổi trả, hoàn tiền, bảo hành). Chức năng liên quan: hỏi đáp chính sách và soạn nháp câu trả lời cho khách.
- **Nhóm người dùng chính:** Nhân viên CSKH tuyến 1 xử lý ticket qua email/chat của một công ty thương mại điện tử. Không phải người dùng chính: trưởng ca (nhận câu hỏi khó), QA (chấm mẫu ticket), tuyến 2 (nhận ca chuyển cấp), phòng Vận hành (chủ sở hữu tài liệu chính sách).
- **Mục tiêu công việc:** Khách nhận câu trả lời đúng chính sách hiện hành ngay lần đầu; ticket được tính là xong khi khách đã nhận phản hồi đúng và không mở lại trong 72 giờ, hoặc đã chuyển đúng tuyến 2 kèm đủ thông tin.
- **Triệu chứng quan sát được:** Ở bước soạn phản hồi của W1, nhân viên tuyến 1 vẫn mở PDF chính sách hoặc nhắn hỏi trưởng ca thay vì dùng trợ lý AI; dấu hiệu nhận biết là ghi chú nội bộ trên ticket kiểu "đã hỏi trưởng ca" và phản hồi bị QA trả lại vì sai điều khoản. **Chưa đo** — cách kiểm: lấy mẫu ticket W1 trong 2 tuần, đếm ticket có ghi chú hỏi trưởng ca và ticket bị QA trả lại.
- **Đơn vị quan sát:** một ticket. Ticket trùng (khách gửi lại cùng yêu cầu) tính một lần; ticket mở lại trong 72 giờ gộp vào ticket gốc. Loại ra: ticket bảo hành kỹ thuật, khách VIP, ticket có yếu tố pháp lý — theo dõi riêng.

| Mã | Tên | Điểm bắt đầu | Đầu vào | Bước chính hiện tại | Đầu ra / kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|---|
| W1 | Trả lời ticket hỏi chính sách đổi trả/hoàn tiền | Ticket mới vào hàng đợi tuyến 1 | Nội dung ticket, thông tin đơn hàng, tài liệu chính sách hiện hành | Nhân viên đọc ticket → tra PDF hoặc hỏi trưởng ca (đôi khi hỏi trợ lý AI) → soạn phản hồi → gửi khách | Khách nhận phản hồi đúng chính sách; xong khi không mở lại trong 72 giờ | Bảo hành kỹ thuật, khách VIP, yêu cầu ngoại lệ vượt chính sách |
| W2 | Chuyển cấp ticket khiếu nại lên tuyến 2 | Nhân viên tuyến 1 xác định ticket vượt thẩm quyền | Ticket gốc, lịch sử trao đổi, lý do chuyển cấp | Nhân viên tóm tắt ca → gắn nhãn chuyển cấp → tuyến 2 nhận và hỏi lại nếu thiếu thông tin | Tuyến 2 nhận đủ thông tin, không phải hỏi lại tuyến 1; xong khi tuyến 2 xác nhận nhận ca | Ticket có yếu tố pháp lý (chuyển thẳng pháp chế) |

<!-- ===== ThinkLee04: §2–§6 ===== -->

## 2. Quét năm vùng

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Đánh dấu |
|---|---|---|---|
| Sẵn sàng | Custom GPT đã nạp bộ PDF chính sách đổi trả/hoàn tiền/bảo hành nhưng tài liệu thuộc phòng Vận hành, chưa có quy trình đồng bộ phiên bản tự động hay hiển thị ngày hiệu lực trong Custom GPT. | Lần cập nhật gần nhất của kho tài liệu trong Custom GPT, tỷ lệ điều khoản đã hết hiệu lực, và nhân viên tuyến 1 có đủ tài khoản ChatGPT Team ổn định hay không. | Có tín hiệu |
| Workflow | Trợ lý AI tách khỏi màn hình hệ thống ticket (phải chuyển tab, copy ngữ cảnh qua lại); ở bước soạn phản hồi W1 nhân viên vẫn mở PDF hoặc nhắn trưởng ca; ở W2 chưa có mẫu tóm tắt chuẩn nên tuyến 2 phải hỏi lại nếu thiếu thông tin. | Số thao tác và thời gian chuyển đổi công cụ trung bình trên mỗi ticket W1; tỷ lệ ca W2 bị tuyến 2 hỏi lại vì thiếu thông tin. | Có tín hiệu |
| Con người | Quan sát hành vi nhân viên tuyến 1 vẫn chọn mở PDF hoặc nhắn trưởng ca ở bước soạn phản hồi W1 thay vì dùng Custom GPT. | Nhân viên né dùng vì thiếu niềm tin vào độ đúng của AI, vì chưa biết cách viết prompt/kiểm chứng, hay vì lo bị phạt KPI khi QA trả lại ticket (chưa có khảo sát/phỏng vấn ngắn theo vai trò). | Chưa đủ dữ liệu |
| Tin cậy | Có phản hồi bị QA trả lại vì sai điều khoản; hiện chưa có bước bắt buộc AI trích dẫn tên tài liệu/ngày hiệu lực, chưa có đường lui chuẩn khi AI thiếu căn cứ và chưa có vòng khép kín báo lỗi AI về phòng Vận hành. | Tỷ lệ câu trả lời thô của AI sai chính sách (`M1` chưa đo) và tỷ lệ lỗi QA bắt nguồn từ dùng nháp AI so với tra PDF cũ. | Có tín hiệu |
| Đo lường | Hiện chưa đo baseline cho cả mức chất lượng đầu ra AI (`M1`), tỷ lệ trả lại/gửi lần 2 (`M2`), thời gian phản hồi đầu tiên (`M3`) và tỷ lệ ticket phải hỏi trưởng ca (`M4`); mới có dấu hiệu định tính từ ghi chú "đã hỏi trưởng ca" và phản hồi QA. | Baseline 2 tuần của `M1`–`M4` và phân bổ số ca ngoại lệ bị loại trừ (bảo hành kỹ thuật, khách VIP, pháp lý). | Có tín hiệu |

## 3. Khối A · Chẩn đoán và can thiệp

| A# | Triệu chứng · vùng · W# | Bằng chứng | Nguyên nhân gốc | Framework & lý do | Can thiệp · owner · dấu hiệu xong | Chỉ số liên kết |
|---|---|---|---|---|---|---|
| A1 | Ở bước soạn phản hồi W1, nhân viên vẫn mở PDF hoặc hỏi trưởng ca thay vì dùng Custom GPT; một số ticket W1 bị QA trả lại vì sai điều khoản · Vùng: Tin cậy (điều kiện nền thuộc Sẵn sàng) · W1 | (1) Quan sát cấu trúc hiện tại: Custom GPT nạp PDF tĩnh, chưa gắn nhãn phiên bản/ngày hiệu lực và không có quy định bắt buộc trích dẫn điều khoản hay câu từ chối khi thiếu căn cứ.<br>(2) Dấu hiệu trên ticket: tồn tại ghi chú nội bộ "đã hỏi trưởng ca" và ticket bị QA trả lại vì sai điều khoản.<br>**Số lượng/tỷ lệ: Chưa đo (giả thuyết cần kiểm chứng).** Kế hoạch kiểm: lấy mẫu ticket W1/W2 trong 2 tuần (đơn vị: 1 ticket, áp dụng quy tắc loại trừ ở §1) và chấm QA 30–50 câu trả lời mẫu của AI. *Hạn chế:* chưa tách được lỗi do AI tự suy đoán với lỗi do PDF nạp vào đã cũ. *Giả thuyết thay thế:* nhân viên thiếu kỹ năng tra cứu chính sách nói chung (kiểm bằng cách so sánh tỷ lệ lỗi giữa ca có dùng AI và ca tra PDF). | Câu trả lời của Custom GPT **không truy được về điều khoản hiện hành**: tài liệu nạp vào không có phiên bản/ngày hiệu lực, đầu ra không bắt buộc trích dẫn và không từ chối khi thiếu căn cứ. Vì không tự kiểm được độ đúng, nhân viên quay về hỏi trưởng ca/mở PDF; khi vẫn dùng nháp AI mà không kiểm nguồn thì dễ sai điều khoản. | **Chuỗi kiểm soát tin cậy** (kết hợp kiểm tra điều kiện nền của **Readiness Check**).<br>*Lý do chọn:* Vấn đề cốt lõi là rủi ro sai chính sách không được chặn trước khi gửi khách.<br>*Tác động thiết kế:* Buộc bổ sung 3 lớp kiểm soát: (1) chuẩn hóa nguồn + SLA cập nhật tài liệu trước khi AI xử lý, (2) cấu hình bắt buộc trích dẫn điều khoản + câu từ chối chuẩn khi thiếu căn cứ, (3) luồng QA báo lỗi quay về chủ sở hữu tài liệu. | (1) Phòng Vận hành rà soát, gỡ PDF cũ trong Custom GPT, gắn nhãn `[Mã tài liệu · Ngày hiệu lực]` và thiết lập SLA cập nhật ≤ 24 giờ khi chính sách đổi.<br>(2) Trưởng nhóm CSKH + Phòng Vận hành cấu hình Custom GPT bắt buộc trả về trích dẫn điều khoản + ngày hiệu lực, xuất nháp W1/tóm tắt W2 theo mẫu và tự động cảnh báo "Không đủ căn cứ — chuyển trưởng ca" thay vì suy đoán.<br>*Dấu hiệu xong:* 100% tài liệu trong Custom GPT khớp kho chính thức; kiểm thử 20 ca mẫu (gồm 5 ca ngoài phạm vi/thiếu căn cứ) đạt 100% có trích dẫn đúng và không tự bịa điều khoản. | M1, M2, M4 |
| A2 | Nhân viên tuyến 1 mất thêm bước mở PDF hoặc chờ trưởng ca trả lời ở bước soạn phản hồi W1 thay vì dùng trợ lý AI ngay trong luồng xử lý · Vùng: Workflow · W1, W2 (W2: tóm tắt chuyển cấp không theo mẫu nên tuyến 2 phải hỏi lại) | Giả thuyết dựa trên mô tả luồng hiện tại, **chưa quan sát có hệ thống**: trợ lý AI nằm trên tab ChatGPT Team tách rời hệ thống ticket, nhân viên tự đọc ticket → tự nhập câu hỏi rời rạc → tự kiểm chứng không có checklist, và chưa có quy ước rõ bước nào giao AI soạn nháp, bước nào người quyết định hay khi nào hỏi trưởng ca.<br>**Thời gian phản hồi & tỷ lệ bỏ qua AI: Chưa đo (giả thuyết cần kiểm chứng).** Kế hoạch kiểm: đo thời gian trung vị nhận ticket → phản hồi đầu tiên trên mẫu ticket W1 trong 2 tuần (`M3`) kèm quan sát trực tiếp 10–15 ca xử lý thật (đơn vị: 1 ticket) để đếm số lần chuyển tab/hỏi trưởng ca; với W2, đếm số ca tuyến 2 phải hỏi lại tuyến 1 trên toàn bộ ticket W2 trong 2 tuần (phần W2 của `M2`). *Hạn chế:* thời gian xử lý có thể bị ảnh hưởng bởi độ phức tạp đơn hàng theo mùa vụ. *Giả thuyết thay thế:* nhân viên ngại thay đổi thói quen (ADKAR — Desire/Ability), sẽ kiểm thêm qua hỏi ngắn 5 nhân viên trong tuần đo baseline. | Quy trình sử dụng AI chưa được nhúng thành thao tác chuẩn trong W1/W2 và chưa phân định rõ ranh giới trách nhiệm người–AI, khiến dùng AI tốn thêm thao tác chuyển đổi/kiểm chứng và không nhanh hơn cách làm cũ (mở PDF hoặc nhắn trưởng ca). | **Mollick (Just Me / Delegated / Automated)**.<br>*Lý do chọn:* Cần làm rõ việc nào người giữ, việc nào giao AI làm nháp để giảm ma sát thao tác mà vẫn giữ trách nhiệm phê duyệt.<br>*Tác động thiết kế:* Loại bỏ hoàn toàn `Automated` (không cho AI tự gửi khách) trong pilot; chuyển bước tra cứu trích dẫn + dựng nháp W1 và tóm tắt chuẩn W2 sang `Delegated` bằng 2 mẫu prompt cố định; giữ `Just Me` cho phân loại ca ngoại lệ, đối chiếu đơn hàng, kiểm trích dẫn và bấm gửi/chuyển cấp. | (1) Trưởng nhóm CSKH ban hành SOP 1 trang phân rõ `Just Me / Delegated` kèm 2 mẫu prompt cố định (nháp W1, tóm tắt chuyển cấp W2) và quy tắc lọc ca ngoài phạm vi ngay từ bước 1.<br>(2) Trưởng ca hướng dẫn tại chỗ (shadowing) trên 5–10 ticket thật/nhân viên trong tuần đầu pilot.<br>*Dấu hiệu xong:* SOP + 2 mẫu prompt được ghim tại màn hình làm việc của tuyến 1; 100% nhân viên nhóm pilot hoàn thành buổi thực hành và phân loại đúng ca chuẩn vs ca ngoài phạm vi. | M2, M3 |

## 4. Workflow AS-IS / TO-BE

| Mục so sánh | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu, kết thúc | **W1:** Từ lúc ticket mới vào hàng đợi tuyến 1 → khách nhận phản hồi đúng chính sách, xong khi không mở lại trong 72 giờ.<br>**W2:** Từ lúc tuyến 1 xác định vượt thẩm quyền → tuyến 2 xác nhận nhận ca. | Giữ nguyên điểm bắt đầu và tiêu chuẩn kết thúc như §1 để so sánh trước–sau công bằng (**W1:** khách nhận phản hồi đúng chính sách và không mở lại trong 72 giờ; **W2:** tuyến 2 nhận đủ thông tin, không phải hỏi lại tuyến 1 và xác nhận nhận ca). |
| Từng bước | **W1:** Tuyến 1 đọc ticket → mở PDF hoặc nhắn hỏi trưởng ca (đôi khi hỏi AI tự do) → tự soạn phản hồi → gửi khách.<br>**W2:** Tuyến 1 tự tóm tắt tự do → gắn nhãn chuyển cấp → tuyến 2 đọc và hỏi lại nếu thiếu thông tin. | **W1:** (1) Tuyến 1 đọc ticket & lọc ca ngoài phạm vi [`Just Me`] → (2) Dán bối cảnh đã ẩn danh PII vào mẫu prompt W1 trên Custom GPT để lấy trích dẫn `[Tên chính sách · Ngày hiệu lực]` + bản nháp [`Delegated`] → (3) Tuyến 1 đối chiếu đơn hàng, xác minh trích dẫn, chỉnh sửa và duyệt gửi khách [`Just Me`]. Không dùng `Automated`.<br>**W2:** (1) Tuyến 1 xác định vượt thẩm quyền [`Just Me`] → (2) Dùng mẫu prompt W2 để AI tổng hợp phiếu tóm tắt đủ 4 trường (mã đơn/vấn đề đã ẩn danh, tóm tắt trao đổi, điều khoản liên quan, lý do vượt thẩm quyền) [`Delegated`] → (3) Tuyến 1 kiểm tra đủ trường và chuyển tuyến 2 [`Just Me`]. |
| Bàn giao | **W1:** Nhắn chat tự do cho trưởng ca khi vướng, không có mẫu thông tin tối thiểu hay SLA phản hồi.<br>**W2:** Gắn nhãn chuyển tuyến 2 không có trường thông tin bắt buộc. | **W1 (Tuyến 1 → Trưởng ca):** Kích hoạt khi AI báo "Không đủ căn cứ", câu trả lời không có trích dẫn hợp lệ, hoặc ca ngoại lệ vượt chính sách. Thông tin tối thiểu: mã ticket, câu hỏi khách, nội dung trích dẫn AI trả về (nếu có). SLA trưởng ca phản hồi: 30 phút trong ca; quá hạn 30 phút → gắn tag `escalate-supervisor` báo Trưởng nhóm CSKH.<br>**W2 (Tuyến 1 → Tuyến 2):** Kích hoạt khi ticket vượt thẩm quyền tuyến 1 (trừ pháp lý chuyển thẳng pháp chế). Thông tin tối thiểu: phiếu tóm tắt đủ 4 trường chuẩn. SLA tuyến 2 xác nhận nhận ca: 2 giờ làm việc; quá hạn hoặc thiếu trường → tuyến 2 trả lại kèm mã lý do cụ thể trong 1 giờ để tuyến 1 bổ sung. |
| Đường lui | Xử lý thủ công tự phát (hỏi trưởng ca, mở PDF cũ/mới không đồng nhất), không có quy trình khi AI trả sai. | (1) AI trả "Không đủ căn cứ" hoặc thiếu trích dẫn → chặn không dùng nháp, tra kho PDF chính thức có ngày hiệu lực hoặc bàn giao trưởng ca theo SLA 30 phút.<br>(2) AI trả sai nghe hợp lý (phát hiện khi đối chiếu đơn hàng hoặc khi QA chấm) → không gửi hoặc gửi đính chính cho khách, gắn tag báo lỗi AI cho Trưởng nhóm CSKH & Phòng Vận hành.<br>(3) ChatGPT Team lỗi/không truy cập được → kích hoạt chế độ dự phòng tra thẳng kho PDF chính thức (bản đã chuẩn hóa) để đảm bảo SLA phản hồi khách.<br>(4) Lỗi sai chính sách lặp lại ≥ 2 lần/tuần trên cùng điều khoản → tạm tắt bước dùng AI cho nhóm câu hỏi đó cho tới khi Phòng Vận hành cập nhật lại tài liệu. Lỗi đã gửi tới khách tính là sự cố `S1` và theo luật Dừng ở §8. |

## 5. Kiểm soát và bàn giao

| Thời điểm | Thiết kế | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| Trước khi AI xử lý | (1) Lọc phạm vi ngay bước 1: loại bảo hành kỹ thuật, khách VIP, yêu cầu pháp lý ra khỏi luồng AI.<br>(2) Quy tắc ẩn danh đầu vào: không nhập SĐT, địa chỉ, thông tin thanh toán của khách vào ChatGPT Team.<br>(3) Quản trị phiên bản tài liệu: chỉ nạp file chính thức có `[Mã tài liệu · Ngày hiệu lực]`, gỡ bản cũ trong vòng 24 giờ khi chính sách đổi.<br>(4) Chặn trước nếu ticket thiếu thông tin đơn hàng (yêu cầu khách bổ sung trước khi tra cứu). | Phòng Vận hành (kho tài liệu) & Nhân viên tuyến 1 (lọc phạm vi, ẩn danh đầu vào) | Ngày cập nhật kho Custom GPT khớp ngày ban hành chính sách (độ trễ ≤ 24h); 0 sự cố rò rỉ PII khi QA rà mẫu. |
| Khi có đầu ra AI | (1) Nguyên tắc "Không trích dẫn = Không gửi": đầu ra AI bắt buộc kèm `[Tên tài liệu · Điều khoản · Ngày hiệu lực]`.<br>(2) Nếu câu trả lời nghe hợp lý nhưng thiếu trích dẫn hoặc mâu thuẫn với thông tin đơn hàng → chặn nháp, chuyển sang đường lui (tra PDF chính thức hoặc bàn giao trưởng ca).<br>(3) Tách biệt rõ AI tạo nháp (`Delegated`) với nhân viên tuyến 1 phê duyệt gửi khách (`Just Me`). | Nhân viên tuyến 1 (kiểm trước khi gửi) & Trưởng ca (xử lý ca bị chặn/chuyển hỏi) | Tỷ lệ nháp AI bị chặn vì thiếu trích dẫn/không đủ căn cứ; tỷ lệ ca chuyển trưởng ca đúng tiêu chí và đúng SLA 30 phút. |
| Sau khi dùng đầu ra | (1) QA lấy mẫu hàng tuần trên ticket W1/W2, tách riêng kết quả đầu ra AI thô (`M1`) với kết quả đã qua người duyệt (`M2`).<br>(2) Kênh báo lỗi nội bộ: gắn tag `ai-policy-error` trên ticket để chuyển Trưởng nhóm CSKH & Phòng Vận hành xử lý trong 24 giờ.<br>(3) Nếu đã gửi sai cho khách → tuyến 1/trưởng ca gửi email đính chính trong 4 giờ.<br>(4) Nếu cùng một lỗi điều khoản lặp lại ≥ 2 lần/tuần → tạm tắt dùng AI cho nhóm câu hỏi đó và quay về tra PDF thủ công.<br>(5) Phân tầng: lỗi bị chặn **trước khi gửi khách** xử lý theo (4), tắt cục bộ, mức Sửa. Lỗi **đã gửi khách** là sự cố `S1` (§7): tag `ai-policy-error` trên ticket đã gửi là nguồn ghi nhận S1 và áp dụng luật Dừng ở §8. | QA (lấy mẫu, mở lỗi), Trưởng nhóm CSKH (đóng vòng phản hồi, quyết định tạm tắt bước AI), Phòng Vận hành (sửa tài liệu/prompt) | Số ticket gắn tag `ai-policy-error`; thời gian đóng lỗi (SLA ≤ 24h); số lần lỗi lặp lại và xu hướng `M1`, `M2`. |

## 6. Lộ trình 30–60–90

> Lưu ý: Đây là lộ trình triển khai đề xuất sau khi chốt bài toán, không phải hạn nộp lab.

| Chặng | Việc phải xong | Phụ trách | Dữ liệu xem | Điều kiện qua | Nếu không qua |
|---|---|---|---|---|---|
| 0–30 ngày | Chuẩn hóa nền & đo baseline: đo baseline 2 tuần cho `M1`–`M4` (đúng định nghĩa ca ở §1), bật 2 tag helpdesk `hoi-truong-ca` và `dung-tro-ly`; rà soát gỡ PDF cũ và gắn ngày hiệu lực trong Custom GPT; cấu hình prompt bắt buộc trích dẫn & đường lui; ban hành SOP 1 trang + 2 mẫu prompt W1/W2; kiểm thử 20 ca mẫu. | Phòng Vận hành (tài liệu/prompt), Trưởng nhóm CSKH (SOP, baseline workflow), QA (baseline `M1`, `M2`), Trưởng ca (gắn tag, baseline `M3`, `M4`) | Số liệu baseline `M1`–`M4` trên mẫu 2 tuần; biên bản rà phiên bản tài liệu; kết quả test 20 ca mẫu | Có đủ baseline `M1`–`M4` (mỗi kỳ ≥ 30 ticket theo giao thức §7); 100% tài liệu trong Custom GPT đúng phiên bản hiện hành; 20/20 ca mẫu đạt yêu cầu trích dẫn và từ chối đúng ca thiếu căn cứ. | Không mở pilot; giữ quy trình tra PDF thủ công, khắc phục kho tài liệu/prompt và kiểm thử lại trong 7 ngày; nếu chính sách đổi liên tục không thể duy trì SLA cập nhật 24h thì đề xuất Dừng. |
| 31–60 ngày | Pilot có kiểm soát: chạy pilot trên 1 nhóm nhỏ tuyến 1 cho W1 và W2; trưởng ca shadowing tuần đầu; vận hành đầy đủ 3 lớp kiểm soát & tag báo lỗi `ai-policy-error`; họp rà soát lỗi hàng tuần giữa CSKH–QA–Vận hành để tinh chỉnh prompt/SOP. | Trưởng nhóm CSKH (điều phối pilot), Trưởng ca (shadowing, xử lý chuyển cấp), QA (chấm mẫu hàng tuần), Phòng Vận hành (sửa lỗi tài liệu trong 24h) | Kết quả đo định kỳ `M1`–`M4` so với baseline; danh sách ticket `ai-policy-error`; tỷ lệ tuân thủ mẫu bàn giao W2 và SLA phản hồi trưởng ca | Đạt điều kiện dòng 3 (Tiếp tục trong pilot) của §8, không chạm điều kiện Dừng, và tại ngày 60 không rơi vào nhánh Sửa (M2 giảm ≥ 15%, M4 giảm ≥ 25% so với baseline); 0 sự cố rò rỉ PII; không còn lỗi sai chính sách lặp lại chưa được đóng. | Nếu chạm điều kiện rủi ro/sai chính sách nghiêm trọng → tạm dừng dùng AI cho nhóm câu hỏi lỗi, quay về đường lui tra PDF; nếu chất lượng hoặc tốc độ chưa đạt ngưỡng nhưng không có rủi ro nghiêm trọng → giữ nguyên quy mô pilot (không mở rộng), sửa prompt/SOP và đo lại thêm 2 tuần. |
| 61–90 ngày | Đánh giá giá trị & chốt mở rộng: so sánh toàn diện `M1`–`M4` của nhóm pilot với baseline trước can thiệp; đánh giá tải vận hành thực tế của Phòng Vận hành (duy trì cập nhật 24h) và QA; chốt quyết định Tiếp tục mở rộng toàn tuyến 1, giữ để Sửa, hay Dừng hẳn. | Trưởng nhóm CSKH (đề xuất quyết định), Phòng Vận hành & QA (xác nhận năng lực duy trì kiểm soát) | Báo cáo tổng hợp 60 ngày của `M1`–`M4` (tách riêng ca ngoại lệ); báo cáo tuân thủ SLA cập nhật tài liệu & đóng lỗi QA; phản hồi tổng hợp từ nhân viên tuyến 1 và tuyến 2 | Đạt điều kiện dòng 4 (Tiếp tục – mở rộng) của §8: điều kiện pilot giữ suốt 4 tuần gần nhất, M2 giảm ≥ 30%, M4 giảm ≥ 50%, M3 không tăng; có owner chính thức cam kết vận hành cập nhật tài liệu và QA định kỳ khi mở rộng toàn tuyến 1. | Không mở rộng toàn đội; chuyển về trạng thái Sửa có phạm vi hẹp (chỉ giữ AI cho nhóm câu hỏi ổn định nhất) hoặc kích hoạt phương án Dừng có bàn giao, thu hồi Custom GPT và quay về kho PDF chính thức đã chuẩn hóa. |

<!-- ===== zannngyn: §7–§8 ===== -->

## 7. Khối B · Đo lường và quyết định

| M# | Cấp | Định nghĩa | Công thức · đơn vị | Baseline | Target · ngưỡng | Dữ liệu đo · tần suất | Owner | Hành động khi xấu |
|---|---|---|---|---|---|---|---|---|
| M1 | Sản phẩm | | | Chưa đo | | | | |
| M2 | Workflow | | | Chưa đo | | | | |
| M3 | Workflow | | | Chưa đo | | | | |

## 8. Mốc quyết định Tiếp tục / Sửa / Dừng

| Ưu tiên | Quyết định | Điều kiện kích hoạt (M# / sự cố) | Kỳ đo | Hành động | Người thực hiện | Kiểm lại |
|---|---|---|---|---|---|---|
| 1 | Dừng | | | | | |
| 2 | Sửa | | | | | |
| 3 | Tiếp tục | | | | | |

**Khi chỉ số trái chiều:** _TODO_
