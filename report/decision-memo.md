# Memo quyết định · Dungbotoimotminh

> Mã A#/M#, ngưỡng và kết luận khớp [dashboard-v2.md](dashboard-v2.md).

**Quyết định: SỬA** — đề xuất có điều kiện, **chưa có số đo**. Giữ trợ lý tra cứu chính sách (Custom GPT trên ChatGPT Team) cho CSKH tuyến 1, nhưng chưa mở pilot luồng mới cho tới khi hoàn tất chặng 0–30 ngày: chuẩn hóa tài liệu, bắt buộc trích dẫn và đo baseline `M1`–`M4`. Kết luận chỉ đổi khi có dữ liệu theo luật ở §8.

## 1. Triệu chứng và nguyên nhân

Nhân viên CSKH tuyến 1, ở bước soạn phản hồi của **W1** (ticket hỏi chính sách đổi trả/hoàn tiền), vẫn mở PDF hoặc hỏi trưởng ca thay vì dùng trợ lý AI; một số phản hồi bị QA trả lại vì sai điều khoản. Ở **W2** (chuyển cấp khiếu nại), tuyến 2 phải hỏi lại khi tóm tắt thiếu thông tin. Đơn vị quan sát: một ticket.

Hai nguyên nhân đang xử lý:

- **A1 · Tin cậy:** câu trả lời của trợ lý không truy được về điều khoản hiện hành — tài liệu nạp vào không có phiên bản/ngày hiệu lực, đầu ra không bắt buộc trích dẫn và không từ chối khi thiếu căn cứ. Nhân viên không tự kiểm được độ đúng nên quay về hỏi trưởng ca.
- **A2 · Workflow:** dùng AI chưa nhúng thành thao tác chuẩn trong W1/W2 và chưa rõ ranh giới người–AI, nên dùng AI tốn thêm bước mà không nhanh hơn cách cũ.

## 2. Bằng chứng và framework

Bằng chứng hiện có là **định tính**: ghi chú nội bộ "đã hỏi trưởng ca" trên ticket, phản hồi bị QA trả lại vì sai điều khoản, và cấu trúc hiện tại của Custom GPT (PDF tĩnh, không nhãn phiên bản, không quy định trích dẫn). **Chưa có tỷ lệ hay số ca** — cả hai nguyên nhân đang ở mức giả thuyết có căn cứ, kèm kế hoạch kiểm ở Khối A (lấy mẫu ticket 2 tuần, chấm QA câu trả lời AI, quan sát 10–15 ca). Giả thuyết thay thế đã ghi: nhân viên thiếu kỹ năng tra cứu nói chung (A1), ngại đổi thói quen (A2).

- **Chuỗi kiểm soát tin cậy** (cho A1) cho thấy lỗi không bị chặn ở cả ba thời điểm, nên thiết kế thêm: chuẩn hóa nguồn trước khi AI xử lý, quy tắc "không trích dẫn = không gửi" khi có đầu ra, và vòng báo lỗi `ai-policy-error` sau khi dùng.
- **Mollick** (cho A2) dẫn tới quyết định không dùng `Automated` trong pilot: AI chỉ làm nháp và tóm tắt (`Delegated`), người giữ phân loại ca, kiểm trích dẫn và bấm gửi (`Just Me`).

## 3. Can thiệp chính

| A# | Thay đổi | Người phụ trách | Dấu hiệu hoàn thành |
|---|---|---|---|
| A1 | Gỡ PDF cũ, gắn `[Mã tài liệu · Ngày hiệu lực]`, SLA cập nhật ≤ 24 giờ; cấu hình trợ lý bắt buộc trích dẫn và trả "Không đủ căn cứ — chuyển trưởng ca" thay vì suy đoán | Phòng Vận hành, Trưởng nhóm CSKH | Tài liệu trong trợ lý khớp kho chính thức; kiểm thử 20 ca mẫu đạt 100% có trích dẫn đúng và từ chối đúng ca thiếu căn cứ |
| A2 | SOP 1 trang phân rõ `Just Me / Delegated`, 2 mẫu prompt cố định (nháp W1, phiếu tóm tắt 4 trường cho W2), trưởng ca kèm tại ca tuần đầu | Trưởng nhóm CSKH, Trưởng ca | SOP và mẫu prompt ghim tại màn hình tuyến 1; toàn bộ nhân viên nhóm pilot hoàn thành buổi thực hành |

## 4. Quyết định và căn cứ

Chọn **Sửa** vì: (1) chưa có baseline nào cho `M1`–`M4`, nên không có căn cứ để Tiếp tục; (2) chưa có sự cố `S1` được ghi nhận hay `M1` < 80%, nên chưa có căn cứ để Dừng; (3) lỗi sai điều khoản là rủi ro chất lượng, theo thứ tự ưu tiên ở §8 (**S1 > M1 > M2 > M4 > M3**) phải sửa nền trước khi tính tới tốc độ hay mức sử dụng.

Ngưỡng sẽ làm đổi quyết định (chi tiết ở §8):

- **Sang Dừng:** ≥ 2 sự cố `S1` trong một tuần, hoặc 1 `S1` do tài liệu hết hiệu lực, hoặc `M1` < 80% hai kỳ liên tiếp.
- **Sang Tiếp tục (pilot):** `M1` ≥ 90% hai kỳ liên tiếp, không có `S1`, `M2` không tăng so với baseline.
- **Sang Tiếp tục (mở rộng) tại ngày 90:** điều kiện pilot giữ 4 tuần, `M2` giảm ≥ 30%, `M4` giảm ≥ 50%, `M3` không tăng, có owner bộ tài liệu.

Mọi kỳ đo cần ≥ 30 ticket; thiếu thì ghi `Chưa đủ mẫu` và không kết luận.

## 5. Việc tiếp theo

D = ngày bắt đầu chặng 0–30.

| Việc | Người làm | Hạn | Cách kiểm lại |
|---|---|---|---|
| Bật 2 tag `hoi-truong-ca`, `dung-tro-ly` trên helpdesk và bắt đầu đo baseline `M1`–`M4` | Trưởng ca (tag, `M3`, `M4`), Trưởng nhóm QA (`M1`, `M2`) | D+1 bắt đầu, D+14 xong | Bảng baseline có đủ 4 chỉ số, mỗi kỳ ≥ 30 ticket, ghi rõ kỳ đo và số ca loại trừ |
| Rà và gỡ tài liệu hết hiệu lực, gắn nhãn phiên bản trong trợ lý | Phòng Vận hành | D+7 | Biên bản đối chiếu từng tài liệu trong trợ lý với kho chính thức |
| Cấu hình bắt buộc trích dẫn và câu từ chối; kiểm thử 20 ca mẫu (gồm 5 ca thiếu căn cứ) | Phòng Vận hành, Trưởng nhóm CSKH | D+10 | Kết quả chấm 20/20 ca; QA ký xác nhận |
| Ban hành SOP và 2 mẫu prompt W1/W2 | Trưởng nhóm CSKH | D+14 | SOP được ghim; trưởng ca xác nhận nhân viên pilot đã thực hành |
| Chốt mốc ngày 30: mở pilot hay quay lại sửa nền | Trưởng nhóm CSKH | D+30 | Đối chiếu điều kiện qua mốc 0–30 ở §6 và luật §8; ghi quyết định vào dashboard |

## Sử dụng AI

- **Đã dùng:** Claude (Claude Code) để dựng khung dashboard/memo, gợi ý tình huống phạm vi, soạn nháp Khối B (§7), luật quyết định (§8) và memo này, rà chéo §2–§6 với §7–§8 và chỉnh các chỗ lệch (liên kết A#–M#, vai trò, ngưỡng mở rộng).
- **Đã giữ / sửa:** giữ tình huống phạm vi do AI gợi ý sau khi nhóm chốt; giữ cấu trúc §7–§8; sửa theo review chéo: thêm M4 để đo trực tiếp triệu chứng, tách lỗi trước/sau khi gửi khách, thống nhất thẩm quyền và SLA 24 giờ giữa §4–§5 và §7–§8. Phần §2–§6 do ThinkLee04 viết, chỉnh cho khớp qua PR #3.
- **Kiểm lại bằng cách:** review chéo PR #3/#4 trên GitHub; lần từng dòng A1, A2 sang mã M ở §0, §3, §7 và luật §8; đối chiếu ngưỡng, kỳ đo, mẫu số tối thiểu và vai trò giữa §6, §8 và memo; merge thử hai nhánh trước khi gộp để chắc không mất nội dung.
- Không có số liệu nào do AI tạo ra được trình bày như dữ liệu đo thật; mọi baseline đang là `Chưa đo`.
