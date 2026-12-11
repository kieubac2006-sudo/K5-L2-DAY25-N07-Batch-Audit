# Báo cáo cá nhân · Kiều Xuân Bắc · P2

## Phần việc và đối chiếu

P2 phụ trách `src/batch_checks.py`, `src/fix_lot.py` và chạy batch trên sáu lô; vòng T4 đọc/sửa lo1–lo2, xác minh lo6. Các con số bên dưới lấy từ báo cáo batch, nhật ký audit/fix và QC cuối.

| Hạng mục | Kết luận | Dấu hiệu | Việc tiếp theo |
|---|---|---|---|
| T1 | Script quét 1.092 box trên 36 frame; tạo cờ ưu tiên chứ không xác nhận lỗi. | `batch_report.json`, `flags.csv`; 516 cờ trên 456 box duy nhất. | Dùng CVAT để phân biệt lỗi thật và cờ hình học. |
| Vòng 1 · lo1/lo2 | lo1 cờ L-Z; lo2 L-NONE nhưng có E1/E6/E7 được nhìn thấy. | `audit_log.csv`; lo2 145/145 box thiếu pp_id/score/warn. | Bổ sung kiểm tra thuộc tính export và kiểm tra yaw trực quan. |
| Vòng 2 · lo1/lo2 | Chỉ sửa box được CVAT xác minh ở lo2. | Car p1 `dyaw=π`; Bus p9 dx/dy=+0,30/+0,20 m; lo1 không có phép chung đã xác nhận. | Không áp dịch hàng loạt chỉ từ median. |
| Vòng 3 · lo6 | Kiểm tra sau dịch cho thấy batch L-Z gỡ nhưng QC bắt lỗi cục bộ còn lại. | `dz=-0,60 m`; E2 4/11 trong QC. | Tách metric median khỏi tiêu chí chấp nhận box. |

**Cảnh báo dễ nhầm:** không có cờ L-YAW không có nghĩa mọi heading đúng; thuật toán mật độ/đáy không thấy được đảo 180°. **Box sửa đáng chú ý:** lo2 s01f05 p1; yaw thay đổi π nhưng footprint không đổi, vì vậy cần xác minh bằng CVAT chứ không bằng mật độ điểm.

## Exit ticket

1. `L-Z` là sai lệch lặp theo phân bố của lớp/lô; E2 là sai đáy tại box. Lo6 median sau dịch gần mốc nhưng QC còn E2 4/11 (36,4%), vượt ngưỡng lặp.
2. Giữ sửa nếu chỉ số sau sửa gỡ cờ dự kiến và box mẫu khác cùng kiểu đều hợp lý; lo4 scale 1,22 gỡ Car L-SIZE (135/135 ngoài dải trước sửa, 81% vào dải sau). Vẫn cần kiểm tra Cyclist/E5/E6 riêng, không suy ra toàn lô đúng từ Car.
3. 7 box dưới mức tối thiểu phải được ghi `qc_shortfall`; quyết định Hold và ghi thiếu mẫu trong `decision.md`, không đánh đồng box chưa chấm với PASS.

## Phản ánh

Batch hiệu quả để thu hẹp nơi cần xem, nhưng không tự giải quyết semantic errors như E6 hay hướng xe. Kết quả QC là phản hồi quan trọng để bổ sung cảnh báo cục bộ vào cách diễn giải script.
