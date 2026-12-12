# TEAM — Danh sách thành viên nhóm

**Bắt buộc:** giữ tệp `TEAM.md` ở thư mục gốc của fork nộp bài. Liệt kê đầy đủ mọi thành viên, **bao gồm nhóm trưởng**. Thêm hoặc bớt dòng cho đúng số người thực tế; không để dòng điền mẫu trong bản nộp.

- **Tên nhóm:** Dungbotoimotminh
- **Nhóm trưởng:** ThinkLee04

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Đinh Lê Thịnh (ThinkLee04) | 2A202603953 | Nhóm trưởng · Chẩn đoán & Thiết kế | Dashboard §2–§6: quét năm vùng, Khối A, AS-IS/TO-BE, kiểm soát & bàn giao, lộ trình 30–60–90; review PR Đo lường |
| 2 | Nguyen The Van (zannngyn) | 2A202603474 | Đo lường & Quyết định | Dashboard §7–§8: Khối B, mốc quyết định; decision memo; README; review PR Chẩn đoán |

Phạm vi (§0–§1) cả nhóm chốt chung.

## INDIVIDUAL — Đóng góp của từng thành viên

### DinhLeThinh-2A202603953 (ThinkLee04)

- **Công việc đã làm:** Nhóm trưởng quản lý fork và luồng PR nhóm; cùng chốt phạm vi §0–§1; hoàn thiện §2–§6 trong `report/dashboard-v2.md` gồm quét năm vùng, Khối A (chẩn đoán nguyên nhân gốc `A1`, `A2` và thiết kế can thiệp bằng Chuỗi kiểm soát tin cậy + Readiness Check và Mollick), bảng workflow AS-IS/TO-BE cho `W1`/`W2`, kiểm soát & bàn giao ở 3 thời điểm, và lộ trình triển khai 30–60–90 ngày; review phần Đo lường & Memo của thành viên còn lại.
- **Minh chứng:** `report/dashboard-v2.md` (§2–§6 trên nhánh `feat/diagnosis-design`, PR #3), review và merge PR #1, #2, và review PR #4 (`feat/metrics-decision`) trên fork nhóm `Dungbotoimotminh`.
- **Điều đã học:** Cách phân biệt triệu chứng quan sát được với nguyên nhân gốc có căn cứ (và đánh dấu rõ phần chưa đo thay vì điền số giả), cách chọn đúng framework để thay đổi thiết kế thực tế (Chuỗi kiểm soát tin cậy, Mollick `Just Me / Delegated`) thay vì áp dụng dàn trải, và tầm quan trọng của cơ chế bàn giao/đường lui khi AI thiếu căn cứ hoặc trả sai.

### NguyenTheVan-2A202603474 (zannngyn)

- **Công việc đã làm:** Chia việc song song và dựng luồng PR cho nhóm; dựng khung dashboard/memo và đề xuất phạm vi §0–§1; soạn Khối B (§7: M1–M4, giao thức đo, sự cố S1) và luật quyết định (§8); viết decision memo; review PR #3 và chỉnh §2–§6 cho khớp §7–§8 khi nhóm trưởng vắng. Có dùng AI hỗ trợ, ghi ở cuối memo.
- **Minh chứng:** PR #1 (scaffold), PR #2 (phạm vi), PR #4 (`report/dashboard-v2.md` §0, §7–§8 và `report/decision-memo.md`), review và commit chỉnh sửa trên PR #3.
- **Điều đã học:** Cách tách riêng chỉ số chất lượng đầu ra AI thô (`M1`) khỏi chỉ số ở cấp workflow (`M2`–`M4`) và sự cố đã gửi khách (`S1`), đặt thứ tự ưu tiên `S1 > M1 > M2 > M4 > M3` cùng ngưỡng mẫu tối thiểu (≥ 30 ticket) để không bị đánh lừa bởi tốc độ hay tag sử dụng khi dữ liệu trái chiều hoặc chưa có baseline; đồng thời rút ra kinh nghiệm dựng bảng mã dùng chung và rà chéo PR để phần chẩn đoán, kiểm soát và luật quyết định khớp nhau trước khi chốt memo.
