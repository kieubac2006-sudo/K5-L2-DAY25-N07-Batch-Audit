# Quyết định cho 6 lô · Nhóm N07

Seed QC: `random.seed("N07")` · lệnh rút: `python scripts/qc_sample.py draw data --group N07 --n 60 --per-lot 8 --fixed ket-qua --out ket-qua/qc.csv` · đã chấm 60/60 box (lo1=10, lo2=9, lo3=11, lo4=9, lo5=10, lo6=11).

QC áp dụng kiểm tra cục bộ: <5 điểm trong box → E6; đáy so với ground ring >0,30 m → E2; kích thước ngoài Bảng 4.3 → E3. `qc.csv` ghi `reviewer=P4` theo phân công. Đây là đánh giá tự động từ hình học và điểm LiDAR; point cloud không đủ để phân biệt chắc chắn đầu/đuôi xe khi yaw lệch đúng 180°, nên cần xác nhận CVAT riêng nếu còn nghi E1.

| Lô | Quyết định | Lỗi lặp nhiều nhất trong mẫu | QC nặng/chính | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---|---|
| lo1 | Rework | E2 8/10 (80,0%) | 8/0 | model | Chỉ 2/10 PASS; QC độc lập mâu thuẫn với kết luận T4 L-NONE, cần xử lý cờ z trước phát hành. |
| lo2 | Rework | E3 3/9 (33,3%) | 2/3 | model | 4/9 PASS; batch report chưa bắt được cờ size lặp trong mẫu QC. |
| lo3 | Rework | E3 4/11 (36,4%) | 3/4 | model | 4/11 PASS; có thêm E2 3/11. |
| lo4 | Rework | E2 4/9 (44,4%) | 4/1 | model | 4/9 PASS; Car L-SIZE đã sửa nhưng L-Z Cyclist và lỗi E5/E6 còn. |
| lo5 | Release | E6 2/10 hoặc E2 2/10 (20,0%) | 4/0 | model | 6/10 PASS (60%); 4 FAIL, không mã lỗi nào vượt 30%. Theo quy tắc lặp lỗi QC, phát hành; giữ ticket E5/E6/E7 rải rác. |
| lo6 | Rework | E2 4/11 (36,4%) | 6/3 | model | 2/11 PASS; QC còn thấy z lệch dù median theo lớp sau `dz` nằm trong ±0,1 m. |

Quy tắc chốt: Rework khi một mã lỗi chính (nặng + chính) lặp trên >30% mẫu; Release nếu đa số đạt và không có mã lỗi lặp quá ngưỡng; Hold nếu thiếu mẫu hoặc bằng chứng chưa kết luận. `qc_sample summary` gợi ý Rework cho lo1/lo2/lo3/lo4/lo6 và Release cho lo5; các lô Rework có `root_cause=model`. Kết quả QC buộc nhóm đổi các kết luận Release tạm ở T4 cho lo1/lo2/lo3/lo6.
