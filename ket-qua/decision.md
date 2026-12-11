# Quyết định cho 6 lô · Nhóm N07

Seed QC: `random.seed("N07")` · lệnh: `python scripts/qc_sample.py draw data --group N07 --n 60 --per-lot 8 --fixed ket-qua --out ket-qua/qc.csv` · mẫu rút: 60 box (lo1=10, lo2=9, lo3=11, lo4=9, lo5=10, lo6=11).

**Trạng thái:** `qc.csv` hiện mới có ID mẫu, chưa có một lượt nào được chấm (0/60). Các quyết định dưới đây là tạm theo CVAT T4 và báo cáo sau sửa; không phải kết quả QC cuối. Không thể khóa tag đến khi reviewer điền code/level cho 60 mẫu.

| Lô | Quyết định tạm | Cờ sau sửa | QC chính/nặng | Nguyên nhân gốc | Bằng chứng |
|---|---|---|---|---|---|
| lo1 | Release | CVAT kết luận L-NONE; script còn cảnh báo L-Z ở Cyclist/Pedestrian | 0/0 (chưa chấm) | model | 4 lượt mở; E6 3/4, Car p8 OK. Cần giải trình cờ script `median_base_cyclist=−1,183 m`, `median_base_pedestrian=−1,140 m`. |
| lo2 | Release | L-NONE theo batch sau sửa; human đã xác nhận/sửa E1 và E7 riêng box | 0/0 (chưa chấm) | model | 3 lượt mở; `dyaw=π` ở p1, Bus p9 `dx=+0,30`, `dy=+0,20 m`. |
| lo3 | Release | L-NONE | 0/0 (chưa chấm) | model | 2 lượt mở: một E6, một OK; không sửa hình học. |
| lo4 | Rework | L-Z Cyclist còn sau scale; L-SIZE Car đã hết | 0/0 (chưa chấm) | model | 3 lượt mở; Car scale 1,22x; sau sửa Cyclist `Δz_bottom=+0,421 m`; E5/E6 vẫn không thể sửa bằng phép đồng nhất. |
| lo5 | Hold | L-SIZE Pedestrian còn (8/10 ngoài dải; không xác nhận scale chung) | 0/0 (chưa chấm) | model | 2 lượt mở có E6; E5/E7 cũng quan sát nhưng chưa đếm. Chờ QC ≥8 box/lô để chốt theo bằng chứng độc lập. |
| lo6 | Release tạm | L-Z đã hết sau `dz=−0,60 m`; L-SIZE Pedestrian còn (3/5 ngoài dải) | 0/0 (chưa chấm) | model | 2 lượt mở; median base sau sửa lần lượt xấp xỉ −1,83/−1,49/−1,45 m. Cần đối chiếu cờ size còn lại qua QC. |

Luật dùng: ưu tiên quyết định CVAT cho lỗi từng box và batch report sau sửa cho lỗi đồng nhất; lỗi model rải rác ghi ticket. Rework khi còn lỗi batch nghiêm trọng hoặc lỗi model ảnh hưởng phát hành; Hold khi QC chưa có đủ bằng chứng. Không ép Release cho lo5 trước khi chấm QC. Cờ L-Z lo1 và L-SIZE lo6 đang mâu thuẫn với kết luận phát hành tạm, cần xem QC trước khi khóa.
