# Dashboard Hành Động v2 · Dungbotoimotminh

> **Phân công section (không sửa section của người khác, không đổi tên heading):**
> - §0–§1: cả nhóm chốt chung trong PR scaffold.
> - §2–§6: **ThinkLee04** (Chẩn đoán & Thiết kế) — branch `feat/diagnosis-design`.
> - §7–§8: **zannngyn** (Đo lường & Quyết định) — branch `feat/metrics-decision`.

## 0. Bảng mã dùng chung

Đổi hoặc thêm mã phải báo người kia trước và sửa trong commit riêng.

| Mã | Ý nghĩa | Nối tới |
|---|---|---|
| W1 | Trả lời ticket hỏi chính sách đổi trả/hoàn tiền | M1, M2, M3, M4 |
| W2 | Chuyển cấp ticket khiếu nại lên tuyến 2 | M2 |
| A1 | Câu trả lời AI không truy được về điều khoản hiện hành (Tin cậy) | M1, M2, M4 |
| A2 | Dùng AI chưa nhúng vào thao tác chuẩn W1/W2, chưa rõ ranh giới người–AI (Workflow) | M2, M3 |
| M1 | Sản phẩm · tỷ lệ câu trả lời AI đúng chính sách hiện hành khi QA lấy mẫu | A1 |
| M2 | Workflow · tỷ lệ ticket W1/W2 bị QA trả lại hoặc phải gửi phản hồi lần 2 | A1, A2 |
| M3 | Workflow · thời gian trung vị từ lúc nhận ticket W1 đến lúc gửi phản hồi đầu tiên | A2 |
| M4 | Workflow · tỷ lệ ticket W1 phải hỏi trưởng ca khi soạn phản hồi | A1 |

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
| Sẵn sàng | | | |
| Workflow | | | |
| Con người | | | |
| Tin cậy | | | |
| Đo lường | | | |

## 3. Khối A · Chẩn đoán và can thiệp

| A# | Triệu chứng · vùng · W# | Bằng chứng | Nguyên nhân gốc | Framework & lý do | Can thiệp · owner · dấu hiệu xong | Chỉ số liên kết |
|---|---|---|---|---|---|---|
| A1 | | | | | | M1, M2 |
| A2 | | | | | | M3 |

## 4. Workflow AS-IS / TO-BE

| Mục so sánh | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu, kết thúc | | |
| Từng bước | | |
| Bàn giao | | |
| Đường lui | | |

## 5. Kiểm soát và bàn giao

| Thời điểm | Thiết kế | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| Trước khi AI xử lý | | | |
| Khi có đầu ra AI | | | |
| Sau khi dùng đầu ra | | | |

## 6. Lộ trình 30–60–90

| Chặng | Việc phải xong | Phụ trách | Dữ liệu xem | Điều kiện qua | Nếu không qua |
|---|---|---|---|---|---|
| 0–30 ngày | | | | | |
| 31–60 ngày | | | | | |
| 61–90 ngày | | | | | |

<!-- ===== zannngyn: §7–§8 ===== -->

## 7. Khối B · Đo lường và quyết định

**Trạng thái:** chưa có số đo nào. Mọi target dưới đây là **ngưỡng đề xuất** để ra quyết định, không phải kết quả. Baseline đo trong 14 ngày đầu (chặng 0–30), trước khi bật luồng TO-BE; target tương đối (M2, M3, M4) tính theo baseline đó.

### Giao thức đo chung

- **Đơn vị:** một ticket, theo quy tắc ở §1 (trùng tính một lần, mở lại trong 72 giờ gộp vào ticket gốc, loại ticket bảo hành kỹ thuật, VIP, pháp lý).
- **Cùng định nghĩa trước/sau:** giữ nguyên điểm bắt đầu/kết thúc của W1, W2 và quy tắc loại trừ giữa kỳ baseline và kỳ pilot. Nếu cơ cấu ticket đổi (ví dụ đợt khuyến mãi làm tăng ticket hoàn tiền), báo cáo tách theo loại ticket thay vì gộp.
- **Lấy mẫu QA:** QA chọn ngẫu nhiên theo ngày, tối thiểu 30 ticket W1 và toàn bộ ticket W2 mỗi tuần. Chọn mẫu trước khi xem kết quả, không chọn lại.
- **Cỡ mẫu tối thiểu:** dưới 30 đơn vị trong kỳ thì ghi `Chưa đủ mẫu`, gộp sang kỳ sau; không kết luận và không ghi 0%.
- **Hai lớp đầu ra:** M1 chấm **câu trả lời thô của trợ lý AI** (trước khi nhân viên sửa). M2 chấm **phản hồi đã gửi khách** (sau khi người kiểm). Hai số khác nhau là bình thường: M1 thấp mà M2 tốt nghĩa là người đang chặn lỗi, vẫn phải sửa công cụ.
- **Ghi nhận trên helpdesk:** thêm hai tag ticket — `hoi-truong-ca` (trưởng ca gắn khi được nhân viên hỏi về ticket đó) và `dung-tro-ly` (nhân viên gắn khi có dùng trợ lý AI). Tag `dung-tro-ly` chỉ là tín hiệu tiếp cận, không dùng làm căn cứ quyết định.
- **Dữ liệu chia sẻ:** chỉ đưa số tổng hợp vào dashboard; không đưa nội dung ticket, tên hay mã khách hàng.

| M# | Cấp | Định nghĩa | Công thức · đơn vị | Baseline | Target · ngưỡng | Dữ liệu đo · tần suất | Owner | Hành động khi xấu |
|---|---|---|---|---|---|---|---|---|
| M1 | Sản phẩm | Câu trả lời thô của trợ lý đúng điều khoản chính sách **hiện hành** và trích đúng mục tài liệu | Số câu trả lời QA chấm "Đạt" (đúng điều khoản **và** trích đúng mục **và** không viện dẫn điều khoản đã hết hiệu lực) / số câu trả lời được chấm · % | Chưa đo. QA chạy bộ 30 câu hỏi chính sách thường gặp (rút từ ticket W1 đã ẩn danh) vào trợ lý trong 14 ngày đầu; chấm theo phiếu 3 tiêu chí | **≥ 90%**. Cảnh báo 80–<90%. Dừng < 80% hai kỳ liên tiếp | Phiếu chấm QA trên bộ câu hỏi cố định + 30 câu trả lời thực tế lấy từ ticket có tag `dung-tro-ly` · hằng tuần | Trưởng nhóm QA | Phân loại lỗi theo nguyên nhân (tài liệu cũ / thiếu tài liệu / trợ lý suy diễn). Tài liệu cũ hoặc thiếu → Phòng Vận hành cập nhật bộ tài liệu trong 24 giờ (cùng SLA ở §5). Suy diễn → thu hẹp phạm vi câu hỏi được dùng trợ lý, bắt buộc trích mục, chấm lại bộ 30 câu trước khi mở lại |
| M2 | Workflow | Ticket phải làm lại sau khi đã xử lý | W1: số ticket bị QA trả lại hoặc phải gửi phản hồi lần 2 do sai/thiếu / số ticket W1 trong mẫu QA. W2: số ticket tuyến 2 phải hỏi lại tuyến 1 / số ticket W2 chuyển cấp · % · báo cáo **riêng** W1 và W2 | Chưa đo. QA lấy từ mẫu tuần của 14 ngày đầu, cùng quy tắc chọn mẫu với kỳ pilot | Giảm **≥ 30%** tương đối so với baseline tại mốc 60 ngày. Cảnh báo nếu giảm < 15%. Xấu nếu **tăng** so với baseline | Kết quả QA + trạng thái mở lại/hỏi lại trên helpdesk · hằng tuần | Trưởng nhóm QA | Xem 10 ticket làm lại gần nhất, tách lỗi do câu trả lời AI hay do bước kiểm của người. Lỗi AI → xử lý như M1. Lỗi kiểm → trưởng ca kèm cặp tại ca và bổ sung checklist duyệt. W2 tăng → bắt buộc mẫu tóm tắt chuyển cấp |
| M3 | Workflow | Tốc độ phản hồi đầu tiên cho ticket W1 | **Trung vị** thời gian từ lúc ticket vào hàng đợi tuyến 1 đến lúc gửi phản hồi đầu tiên cho khách, chỉ tính giờ làm việc · phút. Theo dõi thêm P90 để không bỏ sót ca kéo dài | Chưa đo. Xuất từ helpdesk cho toàn bộ ticket W1 hợp lệ trong 14 ngày đầu | Giảm **≥ 20%** so với baseline tại mốc 90 ngày. Xấu nếu tăng > 10% | Mốc thời gian trên helpdesk (tạo ticket, phản hồi đầu tiên) · 2 tuần/lần | Trưởng ca CSKH | Kiểm tra bước nào kéo dài (tra cứu, chờ trưởng ca, chờ duyệt). Nếu tăng do bước kiểm mới thì giữ bước kiểm, rút gọn checklist; **không** bỏ kiểm để lấy tốc độ |
| M4 | Workflow | Mức phụ thuộc vào trưởng ca khi soạn phản hồi W1 (đo trực tiếp triệu chứng) | Số ticket W1 có tag `hoi-truong-ca` / số ticket W1 hợp lệ trong kỳ · % | Chưa đo. Trưởng ca gắn tag trong 14 ngày đầu; đối chiếu thêm ghi chú nội bộ chứa "đã hỏi trưởng ca" để kiểm độ đầy đủ của tag | Giảm **≥ 50%** tương đối tại mốc 60 ngày. Cảnh báo nếu giảm < 25% | Tag và ghi chú nội bộ trên helpdesk · 2 tuần/lần | Trưởng ca CSKH | Phỏng vấn ngắn 3–5 nhân viên còn hỏi nhiều nhất: không tin câu trả lời, không biết cách hỏi, hay trợ lý thiếu nội dung. Không tin → xem M1 và hiển thị trích mục; không biết cách → hướng dẫn tại ca; thiếu nội dung → Vận hành bổ sung tài liệu |

**Sự cố rủi ro S1** (theo dõi riêng, không gộp vào M#): một phản hồi **đã gửi khách** cam kết đổi trả/hoàn tiền trái chính sách hiện hành do làm theo câu trả lời của trợ lý. Ai phát hiện (QA, trưởng ca, tuyến 2) gắn tag `ai-policy-error` trên ticket và ghi vào sổ sự cố kèm mã ticket nội bộ; Trưởng nhóm QA xác nhận trong 1 ngày làm việc.

## 8. Mốc quyết định Tiếp tục / Sửa / Dừng

Xét theo **thứ tự ưu tiên từ trên xuống**: gặp điều kiện của dòng nào trước thì áp dụng dòng đó. Mốc quyết định chính tại ngày 30, 60, 90 của lộ trình (§6); riêng dòng Dừng kích hoạt **bất cứ lúc nào**.

**Phân tầng lỗi:** lỗi bị chặn *trước khi gửi khách* xử lý cục bộ theo §5 (tắt AI cho nhóm câu hỏi bị lỗi, mức Sửa). Chỉ lỗi *đã gửi khách* (S1) mới tính vào dòng Dừng.

**Thẩm quyền:** Trưởng nhóm CSKH quyết định tắt, giữ hay mở rộng; Trưởng ca vận hành luồng hằng ngày; Trưởng nhóm QA giữ số đo M1, M2 và sổ sự cố; Phòng Vận hành giữ bộ tài liệu chính sách.

| Ưu tiên | Quyết định | Điều kiện kích hoạt (M# / sự cố) | Kỳ đo | Hành động | Người thực hiện | Kiểm lại |
|---|---|---|---|---|---|---|
| 1 | Dừng | Có ≥ 2 sự cố S1 trong cùng một tuần, **hoặc** 1 sự cố S1 do tài liệu hết hiệu lực vẫn còn trong trợ lý, **hoặc** M1 < 80% hai kỳ liên tiếp | Theo sự cố (ngay khi xác nhận); M1 hằng tuần | Tắt trợ lý cho W1 và W2; quay về tra tài liệu chính sách, câu hỏi khó do trưởng ca duyệt. Rà các ticket đã gửi trong 7 ngày gần nhất có tag `dung-tro-ly` để sửa phản hồi sai. Vận hành rà toàn bộ bộ tài liệu đã nạp | Trưởng nhóm CSKH quyết định tắt, Trưởng ca thực hiện; Trưởng nhóm QA rà ticket; Phòng Vận hành rà tài liệu | Chỉ thử lại khi bộ 30 câu chấm lại đạt M1 ≥ 90% và nguyên nhân sự cố đã được đóng; thử lại ở phạm vi W1 trước |
| 2 | Sửa | M1 < 90% nhưng chưa tới điều kiện Dừng; **hoặc** tại mốc 60 ngày M2 giảm < 15% hoặc M4 giảm < 25%; **hoặc** M3 tăng > 10% trong khi M1 đạt; **hoặc** kỳ đo `Chưa đủ mẫu` | M1, M2 hằng tuần; M3, M4 2 tuần/lần; chốt tại mốc 30/60 | Giữ pilot ở phạm vi hiện tại, không mở rộng. Làm hành động "khi xấu" của chỉ số bị kích hoạt (cột cuối §7). Chưa đủ mẫu → kéo dài kỳ đo thêm 2 tuần | Owner của chỉ số bị kích hoạt | Đo lại sau 2 tuần. Sau 2 lần Sửa liên tiếp cùng một chỉ số mà không cải thiện → chuyển xét Dừng ở phạm vi workflow đó |
| 3 | Tiếp tục (trong pilot) | M1 ≥ 90% hai kỳ liên tiếp, **và** không có S1 trong kỳ, **và** M2 không tăng so với baseline | Hằng tuần; chốt tại mốc 30/60 | Giữ luồng TO-BE, tiếp tục đo đủ M1–M4 | Trưởng ca vận hành; Trưởng nhóm CSKH chốt tại mốc | Xét lại tại mốc kế tiếp |
| 4 | Tiếp tục (mở rộng) | Tại mốc 90 ngày: điều kiện dòng 3 giữ suốt 4 tuần gần nhất, **và** M2 giảm ≥ 30%, M4 giảm ≥ 50%, M3 không tăng; **và** có người được giao vận hành bộ tài liệu chính sách | Chốt tại mốc 90 | Đề xuất mở rộng sang nhóm ticket/ca khác, giữ nguyên giao thức đo và sổ sự cố | Trưởng nhóm CSKH quyết định, sau khi Phòng Vận hành và QA xác nhận đủ năng lực duy trì | Đo lại M1–M4 sau 30 ngày mở rộng |

**Khi chỉ số trái chiều:** thứ tự ưu tiên là **S1 > M1 > M2 > M4 > M3**. Chất lượng và rủi ro luôn thắng tốc độ và mức sử dụng:

- **Nhanh hơn nhưng làm lại nhiều hơn** (M3 giảm, M2 tăng): xếp vào **Sửa**, không tính là cải thiện. Thời gian tiết kiệm ở phản hồi đầu bị trả lại bởi lần làm lại.
- **Ít hỏi trưởng ca hơn nhưng M1 giảm** (M4 giảm, M1 < 90%): nhân viên đang tin một công cụ chưa đủ tin cậy, xếp vào **Sửa** theo M1 và tăng mẫu QA.
- **M1 đạt nhưng M4 không giảm:** công cụ đủ tốt nhưng hành vi chưa đổi, xử lý theo hành động của M4. Không kết luận công cụ hỏng.
- **Tag `dung-tro-ly` tăng** không bù được cho bất kỳ chỉ số chất lượng nào.
