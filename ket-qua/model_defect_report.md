# Báo cáo lỗi model · Nhóm N07

## 1. Tóm tắt

Nhóm đã ghi nhận 16 lượt mở trên 6 lô: 8 lượt có mã E6, 2 E2, 2 E3, 1 E1, 1 E7 và 2 OK. E6 chủ yếu là cây/cột/bụi cây bị gán thành đối tượng; lo4 còn có 42 annotation ở frame s03f52 trong khi quan sát CVAT cho thấy chỉ khoảng 5–6 xe thật. E5 (bỏ sót xe) được quan sát ở lo4 và lo5 nhưng số xe bỏ sót chưa được đếm; E7 lệch tâm cục bộ có 1 box Bus xác định ở lo2. Các bộ sửa chỉ áp dụng cho box/nhóm biến đổi được xác minh; sau chạy lại, L-SIZE Car của lo4 đã hết nhưng còn lỗi model E5/E6 và cờ L-Z Cyclist; lo6 đã hết L-Z nhưng còn cờ L-SIZE Pedestrian.

## 2. Lỗi theo class × khoảng cách × lô

| Lô | Lỗi và số liệu quan sát được | Khoảng cách | Nguồn |
|---|---|---|---|
| lo1 | 3/4 box mở là E6: Cyclist giả pp_id 464; Car giả pp_id 268, 518. Mẫu Car pp_id 788 bám mặt đường (OK). | Chưa ghi | `audit_log.csv` |
| lo2 | 1 E6 Cyclist, 1 E1 Car quay ngược, 1 E7 Bus lệch tâm XY; cả 145/145 box không có pp_id/score/warn. | Chưa ghi | `audit_log.csv`, JSON lo2 |
| lo3 | 1/2 E6 Car giả; 1/2 Car thật ôm khít, đúng hướng (OK). | Chưa ghi | `audit_log.csv` |
| lo4 | 2 E3 Car (2/2 mở); E6 trên bụi cây/dải phân cách; frame s03f52 có 42 box và khoảng 5–6 xe thật (~7,0–8,4 annotation/xe nếu lấy 5–6 xe làm mẫu số); E5 thấy nhưng chưa đếm. | Chưa ghi | `audit_log.csv`, CVAT s03f52 |
| lo5 | 2/2 box mở là E6: Car pp_id 497 (score 0,16), Pedestrian gán nhầm cột/cây; có E5 và lệch tâm E7 cục bộ, chưa đếm. | Chưa ghi | `audit_log.csv` |
| lo6 | 2/2 box mở có E2; đáy hộp cao hơn mặt đường khoảng 0,5–0,6 m; thêm nhiều E6 cây ven đường nhưng chưa có số box cụ thể. | Chưa ghi | `audit_log.csv`, CVAT s01f43 |

**Mẫu mở có mã theo lượt:** E6 8/16 (50%), E2 2/16 (12,5%), E3 2/16 (12,5%), E1 1/16 (6,25%), E7 1/16 (6,25%), OK 2/16 (12,5%). Đây là tỷ lệ trong mẫu mở có chủ đích, không phải ước lượng prevalence toàn lô. E5 và các box ma “nhiều” chưa có số lượng chính xác, không suy ra tỷ lệ giả tạo.

## 3. Nguyên nhân gốc sơ bộ

| Lô | Nguyên nhân | Bằng chứng |
|---|---|---|
| lo1 | model | pp_id 464/268/518 là cây ven đường gán sai; 3/4 box mở E6. Kết luận người kiểm tra: không có lỗi biến đổi lô, không sửa. |
| lo2 | model / pipeline | E1 và E7 quan sát được; thuộc tính bị thiếu 145/145 box cho thấy vấn đề dữ liệu/pipeline cần điều tra riêng. |
| lo3 | model | 1/2 E6, 1/2 OK; không thấy lỗi hình học đồng nhất. |
| lo4 | model | dù scale Car đã sửa, E5/E6 còn rải rộng; một phép biến đổi kích thước không thể sửa nhận diện cây và bỏ sót xe. |
| lo5 | model | E6/E5/E7 rải rác, CVAT không xác nhận một phép biến đổi hình học đồng nhất. |
| lo6 | model | z được dịch đồng nhất; E6 cây ven đường vẫn là lỗi nhận diện riêng. |

## 4. So với Day 24

Chưa có snapshot Day 24 v1 trong workspace để đối chiếu định lượng. Các ví dụ E6/E5/E1/E7 ở đây là lỗi nhận diện/pipeline quan sát trên nhãn pre-label; không được quy thành lỗi người gán Day 24 khi chưa có nhãn sửa cuối và snapshot chuẩn.

## 5. Chưa xem / giới hạn

Chưa có khoảng cách camera/đo khoảng cách để điền các cột <15 m, 15–30 m, 30–50 m. Tổng box ma ở lo4/lo6 và số xe E5 bỏ sót chưa được đếm. Hai record lo3 và ID61 lo4 chưa được cung cấp vị trí `pN` tương ứng; audit log giữ nguyên mã quan sát thay vì suy đoán.
