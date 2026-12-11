# Ghi chú script và kết quả thật · Nhóm N07 · T3

## Công thức/ngưỡng đang chạy

- `L-Z`: `z_bottom = z − h/2`; trung vị theo lớp, chỉ xét lớp có ít nhất 5 box; cờ nếu lệch VF >0,30 m (Car −1,74; Truck −1,65; Bus −1,73; Cyclist −1,56; Pedestrian −1,46 m).
- `L-SIZE`: chỉ xét lớp có ít nhất 5 box; cờ nếu >50% box ngoài Bảng 4.3 hoặc tỷ lệ dimension lệch >15% đồng nhất (ít nhất 60% tỷ lệ dimensions nằm trong ±0,05 của hệ số median).
- `L-YAW`: heuristic sàng lọc nếu ≥80% yaw nằm trong 0,12 rad quanh cùng một góc phần tư; không đủ để xác định hướng đúng.
- `L-XY`: heuristic nếu một trục có SD <0,05 m và trục kia >1 m; không phát hiện được tịnh tiến hằng nếu không có bản đồ tham chiếu.
- `L-OTHER`: gợi ý rà soát khi lớp có mặt nhưng <1% tổng box (tổng ≥10); không tự sửa nhãn.
- Box-level flags: `E2` đáy box lệch ground cục bộ >0,30 m; `E3` kích thước vượt dải kiểm tra ±15%; `E6` dưới 5 điểm LiDAR trong box. `E6` riêng lẻ không chứng minh box sai vì vật thể xa/bị che khuất có thể ít điểm.

## Kết quả chạy 6 lô

Đã chạy `python -X utf8 src/batch_checks.py data --out ket-qua/batch_report.json --flags ket-qua/flags.csv`. Đọc được đủ 6 lô; thiếu `pp_id`, `pp_score`/`score`, `warn` không làm crash: `read_lot` yêu cầu trường hình học/lớp, còn score là tùy chọn (`raw.get("score")`). Box ID là vị trí `pN` trong frame. Kết quả gồm **516 cờ box trên 456 box duy nhất**: E2 400, E3 66, E6 50. Đây là cờ để chọn mẫu, không phải số lỗi đã xác nhận.

| Lô | Quyết định script (cờ lô) | Bằng chứng chính | E2 | E3 | E6 | Box có ≥1 cờ |
|---|---|---|---:|---:|---:|---:|
| lo1 | `L-Z` | Cyclist median base −1,183 m (n=69; lệch VF +0,377 m); Pedestrian −1,140 m (n=9; lệch +0,320 m) | 90 | 2 | 18 | 100 |
| lo2 | `L-NONE` | Không có cờ lô; một số box-level E2/E3 cần mẫu kiểm tra | 15 | 10 | 1 | 21 |
| lo3 | `L-NONE` | Không có cờ lô; một số box-level E2/E3 cần mẫu kiểm tra | 47 | 2 | 4 | 51 |
| lo4 | `L-Z`, `L-SIZE` | Cyclist median base −1,139 m (n=30; lệch +0,421 m); Car ngoài kích thước 135/135 (100%), median scale ratio 0,757 | 52 | 49 | 9 | 81 |
| lo5 | `L-SIZE` | Pedestrian ngoài kích thước 8/10 (80%) | 61 | 3 | 10 | 66 |
| lo6 | `L-Z`, `L-SIZE` | Car −1,230 m (n=128; lệch +0,510 m), Cyclist −0,890 m (n=59; lệch +0,670 m), Pedestrian −0,852 m (n=5; lệch +0,608 m); Pedestrian ngoài kích thước 3/5 (60%) | 135 | 0 | 8 | 137 |

Không lô nào bị cờ `L-YAW`, `L-XY` hoặc `L-OTHER`. Không gộp nhiều loại cờ trên cùng lô: lo4/lo6 đồng thời có `L-Z` và `L-SIZE` trong JSON report.

## Hộp đề xuất mở trên CVAT lúc 15:50

Chọn box theo cờ/lớp ảnh hưởng batch; dùng các dòng dưới làm shortlist, không phải lệnh mở tất cả. Trong ngân sách 40, ưu tiên 4–6 box mỗi lô có cờ lô, 1–2 box mỗi lô không có cờ; ghi từng lượt mở vào `audit_log.csv` bằng mã vai P1–P5. Box được xếp theo số rule box-level cùng gắn cờ; kiểm tra các frame gần nhau để xem lỗi có nhất quán.

| Lô | Frame · box · lớp | Cờ box | Vì sao ưu tiên |
|---|---|---|---|
| lo1 | s05f39 · p9 · Cyclist | E2, E6 | vừa lệch ground, vừa ít điểm; lớp Cyclist có L-Z |
| lo1 | s01f59 · p17 · Pedestrian | E2, E3 | đáy và kích thước cùng cần kiểm tra; Pedestrian có L-Z |
| lo1 | s05f39 · p43 · Pedestrian | E2, E6 | đối chiếu thêm frame/lớp với trung vị lệch |
| lo1 | s01f29 · p37 · Cyclist | E2 | đại diện lớp có median base lệch |
| lo2 | s01f05 · p3 · Cyclist | E2, E3 | box-level cảnh báo kép; lô chưa có cờ batch |
| lo2 | s01f05 · p5 · Cyclist | E2, E3 | cùng frame/lớp, kiểm tra tính lặp lại |
| lo2 | s05f28 · p23 · Pedestrian | E2, E6 | ground + ít điểm; lưu ý không có thuộc tính pp_id/score/warn trong lô |
| lo2 | s01f44 · p25 · Cyclist | E3 | mẫu kích thước bổ sung ở frame khác |
| lo3 | s03f45 · p18 · Car | E2, E6 | box-level cảnh báo kép |
| lo3 | s05f24 · p17 · Car | E2, E6 | box-level cảnh báo kép ở frame khác |
| lo3 | s01f33 · p17 · Cyclist | E2 | score thấp nhất lô (0,2142), đồng thời E2 |
| lo3 | s01f33 · p13 · Cyclist | E2 | cảnh báo ground cùng frame, so sánh liền kề |
| lo4 | s02f06 · p25 · Car | E2, E3, E6 | ba cờ cùng box; đại diện nhóm Car bị size flag |
| lo4 | s02f06 · p1 · Car | E2, E3 | cùng frame và cùng lớp, đánh giá scale có hệ thống |
| lo4 | s02f06 · p15 · Car | E2, E3 | mẫu Car thứ ba trong cụm cảnh báo |
| lo4 | s02f06 · p28 · Cyclist | E2 | đối chiếu riêng median base Cyclist lệch |
| lo5 | s01f18 · p21 · Pedestrian | E2, E3 | cảnh báo kép; lớp Pedestrian có 80% ngoài dải |
| lo5 | s02f33 · p4 · Pedestrian | E2, E3 | lặp lại qua frame khác |
| lo5 | s05f19 · p7 · Pedestrian | E2, E3 | lặp lại lần ba; kiểm tra trước khi kết luận lỗi batch |
| lo5 | s01f18 · p9 · Car | E2, E6 | đối chứng lớp Car không bị L-SIZE |
| lo6 | s04f47 · p14 · Car | E2, E6 | box-level cảnh báo kép; Car có median base lệch |
| lo6 | s04f47 · p13 · Car | E2, E6 | cùng frame, box khác để xác nhận tính hệ thống |
| lo6 | s01f43 · p15 · Cyclist | E2 | lớp Cyclist có median base lệch mạnh |
| lo6 | s01f43 · p1 · Pedestrian | E2 | mẫu Pedestrian (n=5) ngoài dải size 3/5 |

Ứng viên từ `flags.csv` không được xem là lỗi đã xác nhận cho tới khi đối chiếu 7 góc nhìn CVAT. Không chạy `fix_lot.py` trước khi nhóm xác nhận nguyên nhân đồng nhất.

## Đối chiếu định lượng chuẩn bị T4

Số liệu dưới đây dùng cùng tập box mà `batch_checks.py` dùng (loại box ngoài phạm vi 50 m). `Δz_bottom = median(z − h/2) − VF`; dấu dương nghĩa đáy hộp cao hơn tham chiếu. D/r/c là trung vị dài/rộng/cao. Tỷ lệ kích thước so với Car `4,42 × 1,80 × 1,55 m`; lớp khác so với trung điểm từng dải Bảng 4.3. `Ngoài dải` là số box có ít nhất một kích thước ngoài Bảng 4.3.

| Lô/lớp | n | median z_bottom (m) | Δz_bottom (m) | median d/r/c (m) | Lệch d/r/c (%) | Ngoài dải |
|---|---:|---:|---:|---:|---:|---:|
| lo1 Car | 141 | −1,627 | +0,113 | 4,04 / 1,73 / 1,49 | −8,6 / −4,0 / −4,0 | 60/141 (42,6%) |
| lo1 Cyclist | 69 | −1,183 | +0,377 | 1,89 / 0,70 / 1,75 | −25,9 / −30,5 / +3,1 | 5/69 (7,2%) |
| lo1 Pedestrian | 9 | −1,140 | +0,320 | 0,88 / 0,82 / 1,72 | +46,4 / +35,9 / +21,0 | 3/9 (33,3%) |
| lo4 Car | 135 | −1,699 | +0,041 | 3,54 / 1,49 / 1,27 | −19,9 / −17,4 / −17,8 | 135/135 (100%) |
| lo4 Cyclist | 30 | −1,139 | +0,421 | 1,90 / 0,68 / 1,77 | −25,4 / −31,6 / +4,0 | 1/30 (3,3%) |
| lo4 Pedestrian | 5 | −1,567 | −0,107 | 0,84 / 0,76 / 1,74 | +40,1 / +26,2 / +22,3 | 2/5 (40,0%) |
| lo5 Car | 123 | −1,620 | +0,120 | 4,12 / 1,74 / 1,50 | −6,9 / −3,3 / −3,0 | 38/123 (30,9%) |
| lo5 Cyclist | 49 | −1,583 | −0,023 | 1,89 / 0,70 / 1,76 | −26,0 / −30,2 / +3,6 | 3/49 (6,1%) |
| lo5 Pedestrian | 10 | −1,333 | +0,127 | 0,98 / 0,72 / 1,76 | +63,7 / +19,4 / +23,4 | 8/10 (80,0%) |
| lo6 Car | 128 | −1,230 | +0,510 | 3,99 / 1,72 / 1,50 | −9,7 / −4,4 / −3,5 | 60/128 (46,9%) |
| lo6 Cyclist | 59 | −0,890 | +0,670 | 1,87 / 0,66 / 1,75 | −26,9 / −33,5 / +2,9 | 2/59 (3,4%) |
| lo6 Pedestrian | 5 | −0,852 | +0,608 | 0,95 / 0,77 / 1,71 | +58,9 / +28,7 / +19,8 | 3/5 (60,0%) |

**Hàm ý sửa:** lo6 có dịch đáy cùng chiều ở cả ba lớp (Δ trung vị lớp +0,510 đến +0,670 m), là ứng viên tốt nhất để kiểm tra phép dịch `dz` âm; chỉ chốt sau khi mẫu CVAT nhất quán. lo1 và lo4 có lệch z chủ yếu ở Cyclist/Pedestrian, trong khi riêng mẫu Car của lo1 được P2 xác nhận chìm >0,3 m — bằng chứng không đồng nhất, cần mở thêm box trước một `dz` toàn lô. lo4 Car có kích thước trung vị nhỏ hơn chuẩn khoảng 17–20% trên cả ba chiều và 135/135 ngoài dải, củng cố giả thuyết scale Car; xác minh box trước khi chọn hệ số. lo5 Pedestrian có 8/10 ngoài dải nhưng tỷ lệ lệch d/r/c không đồng nhất, nên chưa đủ căn cứ scale đồng nhất. Không tính sẵn lệnh hay ghi `lo<n>_fixed.json` trước khi hoàn tất lượt CVAT.

## Kết quả sau các phép sửa T4

Đã ghi tham số vào `fix_log.csv`; giữ file gốc làm nguồn cho các lô không sửa và chỉ tạo `_fixed.json` cho lo2/lo4/lo6. `batch_report_sau_sua.json` được chạy lại trên 6 lô cuối; kết quả có 408 cờ box-level. Lo2 không có cờ lô từ các heuristic hiện có, nhưng batch checker chưa có phép đo đủ tin cậy để tự phát hiện hướng mũi xe E1 hoặc sai tâm cục bộ E7; các hai box đã chỉnh theo xác nhận CVAT. Lo4 Car L-SIZE đã hết (median 4,32×1,81×1,55 m; 81% box nằm trong dải), nhưng L-Z Cyclist vẫn còn (+0,421 m) và model E5/E6 vẫn tồn tại. Lo6 L-Z đã hết sau `dz=−0,60 m`, nhưng L-SIZE Pedestrian còn ở 3/5 box. Lo1 vẫn hiện L-Z trong thống kê tự động (Cyclist +0,377 m; Pedestrian +0,320 m) trong khi P2 kết luận L-NONE sau xem CVAT; giữ rõ khác biệt này để người phụ trách QC/quyết định giải trình, không xóa cờ khỏi báo cáo. Lo5 L-SIZE Pedestrian vẫn còn 8/10 ngoài dải dù không có scale đồng nhất được xác nhận; chưa sửa lô này.
