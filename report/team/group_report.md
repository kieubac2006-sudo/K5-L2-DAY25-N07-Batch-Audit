# Báo cáo nhóm Day 25 · N07 · L2

## Phạm vi và nguồn bằng chứng

Nhóm kiểm tra sáu lô pre-label bằng ba lớp bằng chứng có vai trò khác nhau: `batch_checks.py` quét hình học trên toàn bộ dữ liệu; CVAT mở trực quan 16/40 lượt để xác minh nghi vấn; QC chấm đủ 60/60 box đã rút trên phiên bản cuối dùng cho quyết định. Kết quả chi tiết nằm trong [`ket-qua/`](../../ket-qua/), đặc biệt `batch_report.json`, `batch_report_sau_sua.json`, `audit_log.csv`, `fix_log.csv`, `qc.csv`, `decision.md` và các phiếu [`TK-01..TK-03`](../../ket-qua/tickets/).

## Kết quả theo lô

| Lô | Tín hiệu ban đầu / sửa đã xác minh | QC cuối | Quyết định |
|---|---|---|---|
| lo1 | Batch gắn L-Z (Cyclist +0,377 m; Pedestrian +0,320 m); xem trực quan có 3/4 box mở là E6, nhưng không đủ căn cứ sửa đồng loạt z. | 2/10 PASS; E2 8/10 (80%). | **Rework / Sửa đổi**, `root_cause=model`: sai lệch đáy cục bộ lặp lại, vượt xa ngưỡng 30%; QC bác bỏ kết luận T4 L-NONE. |
| lo2 | Batch L-NONE; CVAT xác nhận E1 ở Car p1, E6 ở Cyclist p3, E7 ở Bus p9; sửa riêng yaw +π và tâm Bus (+0,30 m, +0,20 m). Lo2 thiếu pp_id/score/warn ở 145/145 box. | 4/9 PASS; E3 3/9 (33,3%), E2 2/9. | **Rework / Sửa đổi**, `root_cause=model`: E3 lặp vượt 30%, batch không phát hiện được lỗi kích thước trong mẫu. |
| lo3 | Batch L-NONE; CVAT xác nhận một Car ma E6 và một Car thật OK; chưa có phép sửa toàn lô được chứng minh. | 4/11 PASS; E3 4/11 (36,4%), E2 3/11. | **Rework / Sửa đổi**, `root_cause=model`: E3 vượt 30%; tín hiệu E2 bổ sung làm tăng nhu cầu xử lý. |
| lo4 | Batch L-SIZE/L-Z; xác nhận Car nhỏ đồng nhất 135/135, scale 1,22 đã xóa L-SIZE Car. E5/E6 còn quan sát được; L-Z Cyclist còn sau sửa. | 4/9 PASS; E2 4/9 (44,4%), E3 1/9. | **Rework / Sửa đổi**, `root_cause=model`: lỗi đáy E2 còn lặp trên mẫu sau sửa; đồng thời lỗi model E5/E6 và L-Z Cyclist chưa được giải quyết. |
| lo5 | Batch báo Pedestrian ngoài dải 8/10 nhưng tỉ lệ lệch kích thước không đồng nhất; CVAT ghi nhận E5/E6/E7 rải rác, không có sửa lô được xác nhận. | 6/10 PASS (60%); E2 2/10, E6 2/10, không mã lỗi nào vượt 30%. | **Release / Phát hành**, `root_cause=model`: đạt đa số PASS và không có mã lỗi lặp quá ngưỡng; giữ các ticket lỗi lẻ để theo dõi. |
| lo6 | Batch L-Z/L-SIZE; dịch z `dz=-0,60 m` đưa median các lớp gần mốc; L-Z toàn lô được gỡ, nhưng còn L-SIZE Pedestrian 3/5. CVAT từng xác nhận E2 lặp và E6 cây ven đường. | 2/11 PASS; E2 4/11 (36,4%), E6 2/11, E3 3/11. | **Rework / Sửa đổi**, `root_cause=model`: E2 cục bộ vẫn vượt 30% dù median toàn lớp đã gần mốc sau hiệu chỉnh. |

## Đối chiếu ba lớp kiểm tra

1. **Thống kê tự động (`batch_checks.py`)** rà toàn bộ 1.092 box/36 frame và tạo danh sách cờ ưu tiên. Nó phát hiện dịch z/kích thước ở lo1, lo4, lo5, lo6, nhưng heuristic không nhận ra E1 quay đầu 180°; lo2/lo3 không có cờ lô dù kiểm tra sau đó thấy lỗi. Cờ tự động là chỉ dấu sàng lọc, không phải nhãn lỗi đã xác nhận.
2. **Soi CVAT (16/40 lượt mở)** xác minh ngữ cảnh vật thể và phép sửa: E6 cây/cột bị gán thành vật thể, E1, E7 và các sai lệch cục bộ. Mẫu mở có chủ đích nên tỷ lệ E6 8/16 không đại diện prevalence toàn lô. Một số bỏ sót E5/box ma chưa được đếm chính xác.
3. **QC (60/60 box)** chấm phiên bản cuối, đủ tối thiểu theo lô (lo1=10, lo2=9, lo3=11, lo4=9, lo5=10, lo6=11). QC cục bộ phát hiện E2/E3/E6; kết quả này phát hiện lỗi lặp mà batch flag lô bỏ qua và sau các phép sửa. Vì vậy quyết định cuối bám tỷ lệ lỗi QC, không chỉ dựa trên batch summary hay lượt mở CVAT.

### Vì sao sửa đổi năm lô và phát hành lo5

Quy tắc quyết định là sửa đổi khi một mã lỗi chính lặp trên hơn 30% mẫu; phát hành nếu phần lớn mẫu đạt và không mã lỗi nào vượt ngưỡng. Lo1 có E2 8/10, lo2 E3 3/9, lo3 E3 4/11, lo4 E2 4/9 và lo6 E2 4/11. Đây là lỗi có căn cứ hình học/đối chiếu sau sửa, không phải chỉ một box đơn lẻ. Các box ma E6 do cây/cột gợi ý lỗi nhận diện của model; riêng E2 đo đáy box lệch ground ring cục bộ quá 0,30 m. Phép dịch z của lo6 làm median theo lớp gần chuẩn nhưng không xóa được các sai lệch ở từng box, nên QC vẫn vượt ngưỡng. Lo4 scale Car cũng không giải quyết E5/E6 và L-Z Cyclist. Tất cả năm lô được chốt `Rework` (Sửa đổi), `root_cause="model"`.

Lo5 có 6/10 PASS; bốn FAIL phân tán, với E2 2/10 và E6 2/10. Không mã nào lớn hơn 30%, vì vậy quy tắc QC cho phép `Release` (Phát hành), đồng thời giữ TK-01/TK-02/TK-03 để theo dõi vấn đề model/pipeline đã quan sát. Cảnh báo kích thước Pedestrian của batch là tín hiệu rà soát; không biến thành mã lặp vượt ngưỡng trong mẫu QC.

## Giới hạn hướng yaw và phối hợp CVAT

Đếm điểm nằm trong box, khoảng cách đáy với ground ring và dải kích thước chỉ kiểm tra hình học. Chúng không xác định được đầu/đuôi xe từ point cloud khi yaw bị đảo đúng 180°: footprint vẫn như cũ, số điểm và kích thước cũng không đổi. Vì vậy thiếu cờ `L-YAW` không chứng minh hướng đúng. Dùng batch để chọn ứng viên, sau đó mở box cùng ảnh/point cloud trong CVAT để xác định đầu xe và đối chiếu các frame lân cận; ghi E1 vào audit log và chỉ sửa yaw box đã xác minh. Lo2 là ví dụ: CVAT xác nhận Car p1 quay ngược, được sửa riêng `dyaw=π` dù batch báo L-NONE.

## Phân công và phản biện

P1–P5 theo roster trong [`TEAM.md`](../../TEAM.md); cá nhân và bằng chứng được ghi trong các báo cáo cùng thư mục này. Nhóm ưu tiên QC độc lập khi nó mâu thuẫn với kết luận trực quan ban đầu; không suy rộng tỷ lệ từ mẫu mở có chủ đích. Hạn chế còn lại: CVAT chỉ dùng 16/40 lượt; E5 chưa đếm đầy đủ; QC hình học không thay thế nhận diện ngữ nghĩa/yaw. Khuyến nghị vòng tiếp theo tập trung hard negatives cây/cột, recall theo khoảng cách và xác minh thủ công các box E2 còn lại trước khi phát hành các lô Rework.

## Ghi chú kỹ thuật khi chạy checkpoint submit

Nhóm giữ đúng đường dẫn `report/team/group_report.md` theo `SUBMISSION.md` và `labkit/__main__.py`. Nhóm không chỉnh sửa `labkit/` để đảm bảo tính nguyên vẹn của bộ kiểm tra. Lần chạy checkpoint hiện báo lỗi regex `MEMBER_REPORT` tại `labkit/git_gate.py:36` nhận nhầm `group_report.md` thành MSSV `group`.
