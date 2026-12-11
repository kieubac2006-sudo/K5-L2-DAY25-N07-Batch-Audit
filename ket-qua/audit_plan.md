# Kế hoạch kiểm định · Nhóm N07

## 1. Giả thuyết và cách bác bỏ

- H1 — Một hoặc nhiều lô có sai lệch độ cao đồng nhất theo lớp (`L-Z`). Bác bỏ khi mọi lớp có ít nhất 5 hộp đều có trung vị `z − h/2` lệch không quá 0,30 m so với VF.
- H2 — Một hoặc nhiều lô có sai kích thước diện rộng (`L-SIZE`). Bác bỏ khi không quá 50% hộp của từng lớp vượt Bảng 4.3 và không có hệ số scale đồng nhất lệch quá 15%.
- H3 — Một hoặc nhiều lô có quy luật yaw/toạ độ bất thường (`L-YAW`, `L-XY`). Đây chỉ là cờ sàng lọc; bác bỏ hoặc xác nhận sau khi đối chiếu các hộp được chọn trên CVAT. Không suy ra hướng đúng chỉ từ phân bố yaw.

## 2. Thống kê và ngưỡng cảnh báo

| Chỉ số | Phạm vi | Ngưỡng cờ | Hạn chế |
|---|---|---|---|
| Trung vị đáy hộp `z − h/2` | từng lớp, tối thiểu 5 hộp | lệch VF > 0,30 m | không kết luận nếu mẫu lớp quá ít |
| Kích thước `l,w,h` | từng lớp, tối thiểu 5 hộp | >50% hộp ngoài Bảng 4.3 hoặc scale đồng nhất lệch >15% | cờ cần kiểm chứng CVAT |
| Yaw | toàn lô, tối thiểu 8 hộp | ≥80% yaw cách một góc phần tư (0, π/2, π, 3π/2) dưới 0,12 rad | heuristic; hướng đường thay đổi có thể tạo phân bố tập trung |
| XY | toàn lô, tối thiểu 8 hộp | một trục có SD <0,05 m trong khi trục kia >1 m | không thể phát hiện tịnh tiến hằng hoặc hoán đổi trục nếu thiếu bản đồ tham chiếu |
| Nhãn | toàn lô | lớp khác 0 chiếm <1% khi tổng ≥10 | chỉ là gợi ý rà soát, không tự đổi nhãn |

Giá trị đáy VF (m): Car −1,74; Truck −1,65; Bus −1,73; Cyclist −1,56; Pedestrian −1,46. Các phép sửa đồng nhất chỉ được áp dụng sau xác nhận bằng người trên CVAT; chạy lại kiểm tra sau sửa trước khi quyết định.

## 3. Ngân sách 40 lần mở box

Không mở ở T1. Phân bổ kế hoạch 26 lượt thăm dò và 14 lượt xác minh; đây là hạn mức tối đa, không phải bằng chứng rằng lượt mở đã xảy ra. Thứ tự chọn: lớp chiếm đa số; box lệch thống kê nhất và box đại diện gần trung vị; đối chiếu qua nhiều frame. Nếu một lô sạch, chỉ dùng 1–2 lượt để rà soát và chuyển phần còn lại sang lô có cờ, không vượt tổng 40.

| Lô | T1 | Thăm dò tối đa | Xác minh tối đa | Dự phòng chưa phân | Trần |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 4 | 2 | 0 | 6 |
| lo2 | 0 | 4 | 2 | 0 | 6 |
| lo3 | 0 | 4 | 2 | 0 | 6 |
| lo4 | 0 | 4 | 2 | 0 | 6 |
| lo5 | 0 | 5 | 3 | 0 | 8 |
| lo6 | 0 | 5 | 3 | 0 | 8 |
| **Cộng** | **0** | **26** | **14** | **0** | **40** |

Mỗi lần mở CVAT phải được ghi ngay thành một dòng `opened=Y` trong `audit_log.csv`, chỉ dùng mã vai `P1`–`P5`. Dừng mở khi đạt 40; script và QC không tiêu ngân sách.

## 4. Quy tắc kết luận và sử dụng AI

- Gắn cờ lô theo các ngưỡng ở bảng trên; kết hợp số hộp và tỷ lệ cụ thể trong mọi kết luận. Cần ít nhất 4 lượt thăm dò trên lô có cảnh báo và tối thiểu 1 lượt ở lô không cảnh báo trước khi kết luận lỗi hàng loạt; trường hợp không đủ lượt hoặc bằng chứng mâu thuẫn chọn `Giữ`.
- Chỉ xem xét sửa đồng nhất khi các mẫu xác nhận cùng một biến đổi và không có bằng chứng trái chiều. Sau sửa, mọi cờ còn lại phải được nêu rõ; không sửa chỉ dựa trên heuristic yaw/XY.
- Nếu Coach cho phép, AI chỉ được xử lý JSON nhãn/toạ độ và markdown/thống kê. Không đưa ảnh camera, ảnh BEV, point cloud, dữ liệu bí mật hoặc thông tin xác thực vào AI.

## 5. Thay đổi sau khóa

- Chưa khóa. Nếu thay đổi phán quyết sau `lock-d25`, ghi bổ sung ở `ket-qua/verdict_revised.json`, không sửa tệp đã khóa.
