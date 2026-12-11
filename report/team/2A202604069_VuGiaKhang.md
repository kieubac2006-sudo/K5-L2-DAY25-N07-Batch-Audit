# Báo cáo cá nhân · Vũ Gia Khang · P4

## Phần việc và đối chiếu

P4 phụ trách rút và chấm QC 60 box, đối chiếu quyết định; vòng T4 đọc/sửa lo3, xác minh lo4. QC dùng ground ring, điểm trong box và dải kích thước, ghi reviewer=P4.

| Hạng mục | Kết luận | Dấu hiệu | Việc tiếp theo |
|---|---|---|---|
| T1 | QC cục bộ kiểm các tiêu chí cụ thể; không đánh giá semantic/yaw đầy đủ. | `qc.csv` ghi điểm, base-ground delta và flag kích thước. | CVAT bổ sung kiểm tra ngữ nghĩa và heading. |
| Vòng 1 · lo3 | Batch L-NONE không loại trừ lỗi; CVAT thấy một Car ma. | lo3 s01f33: một E6, một Car thật OK. | Đối chiếu QC độc lập. |
| Vòng 2 · lo3 | Không có phép sửa đồng nhất đã xác minh. | `fix_log.csv` không có sửa lo3. | Không áp dụng biến đổi chỉ để làm đẹp median. |
| Vòng 3 · lo4 | Car scale đã sửa, nhưng QC vẫn phát hiện lỗi đáy cục bộ. | lo4 4/9 E2; E3 1/9; 4/9 PASS. | Giữ Rework, xử lý L-Z Cyclist/E5/E6. |

**Cảnh báo dễ nhầm:** trong QC, E2/E3/E6 là mã lỗi box; nhiều E2 không đồng nghĩa tự động với nguyên nhân lô cho tới khi xem lặp và ngữ cảnh. **Box đáng giữ nguyên:** lo4 p12 có base delta +0,217 m, dưới ngưỡng 0,30 m; không nên dịch cùng các box sai.

## Exit ticket

1. Lỗi cả lô là mã lặp vượt ngưỡng mẫu, còn lỗi box chỉ gắn với box đó. Lo4 E2 4/9 = 44,4% vượt 30%, nên là lý do Rework dù p12 riêng lẻ chỉ +0,217 m.
2. Giữ sửa scale lo4 khi Car ngoài dải 135/135 trước sửa và median xấp xỉ chuẩn sau scale 1,22; kiểm tra lớp khác và box Car sau sửa để tránh biến đổi quá mức. QC ghi E2 4/9 và L-Z Cyclist còn, nên sửa scale không đủ cho phát hành.
3. Với 7 box đủ điều kiện, ghi `qc_shortfall` ở kết quả QC, chọn Hold và giải thích số lượng trong `decision.md`; cần bổ sung mẫu trước quyết định chắc chắn.

## Phản ánh

QC hữu ích nhất khi đọc cùng giới hạn của phép đo: ground ring phát hiện đáy lệch, nhưng không xác nhận vật thể thật hay đầu xe. CVAT và log vẫn cần cho E5/E6/E1.
