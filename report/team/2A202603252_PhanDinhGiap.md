# Báo cáo cá nhân · Phan Đình Giáp · P5

## Phần việc và đối chiếu

P5 điều phối mốc, rà tên tệp/tag và tổng hợp trình bày; vòng T4 đọc lo6, sửa lo5, xác minh lo3. Báo cáo này tổng hợp trạng thái theo hồ sơ đang có, không gán lượt mở không được ghi log.

| Hạng mục | Kết luận | Dấu hiệu | Việc tiếp theo |
|---|---|---|---|
| T1 | Dữ liệu có 6 lô/1.092 box; cần phân vai rõ để không vượt 40 lượt. | `prelabel_report.md`, `TEAM.md`. | Lập bảng trạng thái và đối chiếu log. |
| Vòng 1 · lo6 | L-Z là tín hiệu mạnh nhưng không giải thích box ma E6. | Trước sửa median đáy lệch +0,510 đến +0,670 m; CVAT cũng ghi box ma. | Tách sửa hình học khỏi lỗi nhận diện. |
| Vòng 2 · lo5 | Không có sửa lô đồng nhất cho Pedestrian dù batch có cờ kích thước. | 8/10 Pedestrian ngoài dải nhưng tỉ lệ d/r/c không đồng nhất; QC 6/10 PASS. | Giữ cảnh báo/ticket, dùng quy tắc QC. |
| Vòng 3 · lo3 | Không sửa lô; QC thấy lỗi E3 lặp. | E3 4/11 (36,4%), E2 3/11. | Rework; ghi lý do và root cause model. |

**Cảnh báo dễ nhầm:** PDF/trình bày cần phân biệt cờ batch với lỗi QC đã xác nhận. **Box giữ nguyên:** lo5 Pedestrian kích thước biến thiên, không có scale chung được chứng minh; sửa đồng loạt có thể làm box tốt xấu đi.

## Exit ticket

1. Lỗi cả lô là lỗi lặp vượt ngưỡng trong lớp/mẫu; một box lỗi không đủ để kết luận cả lô. Lo3 QC có E3 4/11 = 36,4%, vượt 30%, nên Rework; dữ liệu ghi trong `qc.csv` và `decision.md`.
2. Giữ phép sửa chỉ khi metric mục tiêu được cải thiện và các box độc lập không bị hỏng. Lo4 Car median sau scale 1,22 khoảng 4,32×1,82×1,55 m, nhưng L-Z Cyclist và E5/E6 còn, nên không được mô tả là “lô đã sạch”.
3. 7 box đủ điều kiện là thiếu mẫu so với mức QC tối thiểu; ghi `qc_shortfall`, chọn Hold và ghi cụ thể số đã chấm/thiếu trong `decision.md`.

## Phản ánh

Thông điệp chính cho T7–T8 là quyết định dựa trên ba lớp bằng chứng nối tiếp. CVAT xử lý ngữ nghĩa và yaw; QC hậu sửa có quyền thay đổi phán đoán T4; các file quyết định, log và ticket giúp người khác tái kiểm tra.
