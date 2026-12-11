# ĐỘI · Ngày 25

- Mã nhóm: N07
- Lớp: L2

## Thành viên

| MSSV | Họ và tên | Mã vai | Phần việc |
| :--- | :--- | :--- | :--- |
| 2A202603338 | Trần Khánh Chi | P1 | Trưởng nhóm chuyên môn: lập `audit_plan.md`, chuẩn hóa mã lỗi, luật định & `root_cause` |
| 2A202603317 | Kiều Xuân Bắc | P2 | Phụ trách Script & Máy chính (6 lô): viết `src/batch_checks.py`, `src/fix_lot.py`, xuất `batch_report.json` & `script_note.md` |
| 2A202603337 | Khưu Minh Phú | P3 | Phụ trách Nhật ký & Phiếu lỗi: kiểm soát ngân sách 40 lượt (`audit_log.csv`, `fix_log.csv`), viết `model_defect_report.md` & `tickets/TK-*.md` |
| 2A202604069 | Vũ Gia Khang | P4 | Phụ trách QC & Quyết định: chạy QC ≥ 60 hộp (`qc.csv`), chốt `decision.md` & `diagnosis.json` |
| 2A202603252 | Phan Đình Giáp | P5 | Điều phối tiến độ & Báo cáo: nhắc mốc giờ/đổi vòng T4, soát tên tệp & Git tag, tổng hợp `present.pdf` & `group_report.md` |

## Chia vòng T4 (Nhóm 5 người)

| Vòng | P1 (Khánh Chi) | P2 (Xuân Bắc) | P3 (Minh Phú) | P4 (Gia Khang) | P5 (Đình Giáp) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1 · Đọc báo cáo kịch bản** | lo1, lo2 | lo3 | lo4 | lo5 | lo6 |
| **2 · Mở hộp và sửa** | lo6 | lo1, lo2 | lo3 | lo4 | lo5 |
| **3 · Xác minh sau sửa** | lo5 | lo6 | lo1, lo2 | lo3 | lo4 |

## Phân bổ máy giữ task CVAT

- **Máy P2 (Kiều Xuân Bắc — Máy chính):** Giải nén đủ 6 lô (`lo1`–`lo6`) trong `data/` để chạy script tổng hợp và QC; giữ task CVAT **`lo1`, `lo2`**.
- **Máy P1 (Trần Khánh Chi):** Giữ task CVAT **`lo3`**.
- **Máy P3 (Khưu Minh Phú):** Giữ task CVAT **`lo4`**.
- **Máy P4 (Vũ Gia Khang):** Giữ task CVAT **`lo5`**.
- **Máy P5 (Phan Đình Giáp):** Giữ task CVAT **`lo6`**.