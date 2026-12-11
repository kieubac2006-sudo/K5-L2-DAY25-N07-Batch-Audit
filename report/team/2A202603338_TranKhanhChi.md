# Báo cáo cá nhân · Trần Khánh Chi · P1

## Phần việc và đối chiếu

P1 phụ trách quy tắc audit, chuẩn hóa mã lỗi/root cause; vòng T4 đọc lo1–lo2, sửa lo6 và xác minh lo5. Bằng chứng được đối chiếu từ `audit_log.csv`, `fix_log.csv`, `qc.csv`, `decision.md` và TK-01..TK-03.

| Hạng mục | Kết luận | Dấu hiệu | Việc tiếp theo |
|---|---|---|---|
| T1 | 1.092 box/36 frame là phạm vi sàng lọc, không phải nhãn đúng tuyệt đối. | `prelabel_report.md`; score thiếu không đồng nghĩa box sai. | Dùng flag chọn mẫu, xác minh trực quan. |
| Vòng 1 · lo1/lo2 | Batch lo1 L-Z đáng kiểm tra; lo2 L-NONE không loại trừ E1/E7. | QC lo1 E2 8/10; CVAT lo2 Car p1 E1, Bus p9 E7. | Không biến L-NONE thành kết luận phát hành. |
| Vòng 2 · lo6 | Dịch z toàn lô có cơ sở vì median ba lớp cùng lệch dương. | `dz=-0,60 m`; median offset trước sửa +0,510/+0,670/+0,608 m. | Giữ sửa median nhưng QC box-level quyết định phần còn lại. |
| Vòng 3 · lo5 | Không có lỗi lặp vượt 30% trong QC. | 6/10 PASS; E2=2, E6=2. | Release, tiếp tục theo dõi ticket E5/E6/E7. |

**Cảnh báo dễ nhầm:** nhiều E2 box-level ở batch không tự chứng minh L-Z toàn lô; cần xem phân bố theo lớp và kiểm tra ground. **Box giữ nguyên rồi sửa:** lo6 các box Cyclist vẫn có E2 sau dịch median; không sửa riêng khi chưa có bằng chứng vị trí từng box.

## Exit ticket

1. E2 lẻ ở một box là sai lệch cục bộ; L-Z là dịch đáy có tính lặp theo lớp. Với lo6, median offset trước sửa là +0,510 đến +0,670 m, sau `dz=-0,60 m` gần mốc, nhưng QC vẫn thấy 4/11 E2 nên không thể coi lô đã sạch.
2. Giữ phép sửa khi hướng/độ lớn nhất quán trên nhiều box và báo cáo sau sửa xác nhận flag batch đã gỡ; lo6 median gần chuẩn là bằng chứng hỗ trợ. QC độc lập vẫn cần kiểm tra từng box: 4/11 E2 cho thấy chưa thể phát hành.
3. Nếu chỉ 7 box đủ điều kiện, ghi `qc_shortfall` và chọn Hold do thiếu mẫu; ghi rõ số đủ điều kiện theo từng lô trong `qc.csv`/`decision.md`, không suy diễn tỷ lệ như thể đạt đủ mẫu.

## Phản ánh

QC buộc đổi cách đọc L-NONE: đó chỉ là giới hạn của heuristic, không phải giấy chứng nhận chất lượng. Phối hợp CVAT vẫn cần thiết cho lỗi ngữ nghĩa và hướng yaw.
