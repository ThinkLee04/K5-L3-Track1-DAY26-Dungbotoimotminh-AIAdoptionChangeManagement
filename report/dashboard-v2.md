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
