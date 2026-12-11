# Báo cáo cá nhân · Khưu Minh Phú · P3

## Phần việc và đối chiếu

P3 quản lý ngân sách 40 lượt, `audit_log.csv`, `fix_log.csv`, báo cáo model và ba ticket; vòng T4 đọc lo3, sửa lo1–lo2, xác minh lo1–lo2. Log hiện có 16 lượt mở, đúng giới hạn.

| Hạng mục | Kết luận | Dấu hiệu | Việc tiếp theo |
|---|---|---|---|
| T1 | Box ID trong log cần truy vết về frame/vị trí; không suy đoán ID bị thiếu. | Hai quan sát lo3 dùng ID-khong-ghi; giữ nguyên ghi chú giới hạn. | Ghi CVAT ID/pN ngay lúc mở. |
| Vòng 1 · lo3 | Có box ma E6 và Car thật OK trong cùng frame; không đủ bằng chứng lỗi lô đồng nhất từ hai lượt. | lo3 s01f33; `audit_log.csv`. | QC 11 box là cơ sở rộng hơn để kết luận. |
| Vòng 2 · lo1/lo2 | lo1 không sửa hàng loạt; lo2 sửa riêng E1/E7 đã xác minh. | `fix_log.csv`: lo2 Car p1 và Bus p9. | Kiểm lại CVAT sau sửa (trạng thái log ghi pending). |
| Vòng 3 · lo1/lo2 | QC phát hiện mẫu lặp mà lượt mở chưa đại diện. | lo1 E2 8/10; lo2 E3 3/9. | Rework cả hai, root cause model. |

**Cảnh báo dễ nhầm:** tỉ lệ E6 8/16 là tỷ lệ trong mẫu mở có chủ đích, không phải 50% toàn bộ box. **Box giữ rồi cân nhắc sửa:** lo2 Bus p9 chỉ dịch cục bộ theo CVAT; không khái quát dịch cho mọi Bus.

## Exit ticket

1. E6 ở một box là một vật thể cụ thể bị gán nhầm; lỗi cả lô cần tính lặp có tính hệ thống. E6 xuất hiện ở 8/16 lượt mở nhưng mẫu chủ đích không ước lượng được prevalence; quyết định lo1 dựa trên QC E2 8/10, không dựa phần trăm E6 này.
2. Giữ phép sửa cục bộ khi CVAT xác nhận đúng box và kiểm tra sau sửa không làm hỏng box lân cận. Lo2 Bus p9 tăng point support 60→65 sau dx/dy; đây là chỉ dấu hình học, cần CVAT hậu kiểm và QC vẫn báo E3 3/9.
3. Nếu 7 box đủ điều kiện, đánh dấu `qc_shortfall`, quyết định Hold và ghi số mẫu thiếu trong `decision.md`; không tăng mẫu bằng cách tính box trùng hoặc sai ID.

## Phản ánh

Audit trail cần giữ cả trạng thái “chưa xác định” thay vì điền ID ước đoán. Ba ticket tách lỗi nhận diện E6, bỏ sót E5 và vấn đề hướng/tâm/metadata để đội liên quan xử lý.
