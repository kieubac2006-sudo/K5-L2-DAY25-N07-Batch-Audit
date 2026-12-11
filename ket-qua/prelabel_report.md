# Báo cáo đầu vào pre-label · Nhóm N07 · T1

**Nguồn:** `data/lo1`–`data/lo6/prelabel.json`. Đã đọc 6/6 lô, mỗi lô có 6 frame (tổng 36 frame), 1.092 box. Các số đếm dưới đây lấy trực tiếp từ JSON. `pp_score` không phải tên trường trong JSON gốc: script nạp `score` thành thuộc tính CVAT `pp_score`. Vì vậy báo cáo phân biệt `score=null` với trường `pp_score` không hiện diện.

## Thống kê theo lô

| Lô | Frame | Tổng box | Ô tô | Xe tải | Xe buýt | Xe đạp | Người đi bộ | `score` null/thiếu | `pp_id` thiếu | `warn` không có giá trị |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| lo1 | 6 | 220 | 142 | 0 | 0 | 69 | 9 | 128/220 (58,2%) | 0/220 | 219/220 (99,5%) |
| lo2 | 6 | 145 | 82 | 11 | 4 | 34 | 14 | 145/145 (100%) | 145/145 (100%) | 145/145 (100%) |
| lo3 | 6 | 183 | 138 | 0 | 0 | 38 | 7 | 77/183 (42,1%) | 0/183 | 182/183 (99,5%) |
| lo4 | 6 | 170 | 135 | 0 | 0 | 30 | 5 | 78/170 (45,9%) | 0/170 | 168/170 (98,8%) |
| lo5 | 6 | 182 | 123 | 0 | 0 | 49 | 10 | 100/182 (54,9%) | 0/182 | 181/182 (99,5%) |
| lo6 | 6 | 192 | 128 | 0 | 0 | 59 | 5 | 106/192 (55,2%) | 0/192 | 192/192 (100%) |
| **Tổng** | **36** | **1.092** | **748** | **11** | **4** | **279** | **50** | **634/1.092 (58,1%)** | **145/1.092 (13,3%)** | **1.087/1.092 (99,5%)** |

`warn không có giá trị` tính cả trường không tồn tại và trường rỗng/null. Có 5/1.092 box (0,5%) có `warn` khác rỗng. Trường `pp_score` vắng mặt theo tên ở cả 6 JSON; giá trị `score` được `scripts/prelabel.py` ánh xạ sang `pp_score` khi đẩy CVAT. Riêng lo2 không có `pp_id`, `score` có giá trị, hay `warn`; các trường vắng/null không được xem là lỗi parse.

## Chi phí và giới hạn so sánh

Lệnh `python -X utf8 scripts/prelabel.py cost` đã được thử nhưng CLI yêu cầu hai đối số vị trí `prelabel` và `final` (snapshot CSV), nên trả về usage và không tính cost. Workspace hiện không có snapshot cuối/Day 24 v1 để ghép box; do đó **không thể đưa ra số giữ/sửa/xóa/thêm, effort sửa thực tế hoặc tỷ lệ tiết kiệm có căn cứ**. Không dùng JSON pre-label làm cả hai phía vì sẽ tạo kết quả cost giả bằng 0.

Quy mô công việc tối đa nếu vẽ lại toàn bộ là **1.092 box-unit** (1 box vẽ = 1 đơn vị). Với thời gian trung bình `t` giây/box do nhóm đo, tương đương `1.092 × t / 3.600` giờ-người. Khi có snapshot final và snapshot Day 24, chạy `python -X utf8 scripts/prelabel.py cost <prelabel.csv> <final.csv>` cho từng cặp; cần bổ sung hỗ trợ JSON/6-lô nếu muốn công cụ cost tổng hợp trực tiếp từ gói này.

## Ví dụ score để chọn mẫu (chưa xác minh bằng mắt)

Điểm cao nhất/thấp nhất chỉ là thứ hạng confidence, **không đồng nghĩa** box đúng/sai. ID `pN` là vị trí box trong frame như quy ước `batch_checks.py`; lo2 không có score nên không có ví dụ theo confidence.

| Nhóm mẫu | Lô/frame/box | Lớp | score | Diễn giải |
|---|---|---|---:|---|
| score cao | lo6 · s04f47 · p3 | Car | 0,9758 | confidence cao nhất trong các score có giá trị |
| score cao | lo1 · s01f29 · p2 | Car | 0,9699 | confidence cao |
| score cao | lo3 · s03f45 · p15 | Car | 0,9698 | confidence cao |
| score thấp | lo6 · s04f47 · p14 | Car | 0,1008 | confidence thấp nhất có giá trị; ưu tiên rà soát |
| score thấp | lo5 · s04f58 · p20 | Cyclist | 0,1192 | confidence thấp; ưu tiên rà soát |
| score thấp | lo6 · s04f47 · p16 | Car | 0,1097 | confidence thấp; ưu tiên rà soát |

Chưa mở CVAT trong T1; không có kết luận tin/không tin bằng trực quan và chưa tiêu lượt nào trong hạn mức 40.

## Cost so với bản sau xử lý T4

Đã xuất snapshot CSV tạm từ mỗi cặp JSON bằng `scripts/prelabel.py to-csv`, rồi chạy `scripts/prelabel.py cost <original.csv> <final.csv>`. CSV trung gian được lưu ngoài repo. Cost chỉ xét box trong 50 m theo quy tắc công cụ; do đó số box bên dưới có thể thấp hơn tổng JSON. Lô không sửa được so với chính snapshot gốc. Đây là effort tương đương sửa thủ công box-by-box, không phải số phút (nhóm chưa đo thời gian/box).

| Lô | Prelabel trong 50 m | Final trong 50 m | Giữ | Sửa | Xóa | Thêm | Cost (0,3×xóa + thêm + 0,5×sửa) | Vẽ lại từ đầu | Tiết kiệm |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| lo1 | 219 | 219 | 219 | 0 | 0 | 0 | 0,0 | 219 | 100,0% |
| lo2 | 114 | 115 | 114 | 0 | 0 | 1 | 1,0 | 115 | 99,1% |
| lo3 | 183 | 183 | 183 | 0 | 0 | 0 | 0,0 | 183 | 100,0% |
| lo4 | 170 | 170 | 35 | 135 | 0 | 0 | 67,5 | 170 | 60,3% |
| lo5 | 182 | 182 | 182 | 0 | 0 | 0 | 0,0 | 182 | 100,0% |
| lo6 | 192 | 192 | 0 | 192 | 0 | 0 | 96,0 | 192 | 50,0% |
| **Tổng** | **1.060** | **1.061** | **733** | **327** | **0** | **1** | **164,5** | **1.061** | **84,5%** |

Lưu ý cost lo2 không đếm thay đổi yaw của box Car p1 vì box này nằm ngoài vùng 50 m bị `cost` lọc; một box được đẩy vào vùng 50 m sau khi dịch Bus nên được đếm là thêm. Vì vậy bảng phản ánh đúng định nghĩa công cụ nhưng không phải kiểm kê toàn bộ thao tác T4. Với tốc độ `t` giây/box, effort 164,5 đơn vị tương đương `164,5 × t / 3.600` giờ-người.
