# Checkpoint 1 · Data Governance Charter · Nhóm HomNayKhongCoTen

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | https://github.com/dihnhuonq130104/K5-L3-Track5-DAY02-TapDoanBaChan-GovernanceCouncil/blob/main/capstone/van-hanh/raci.md · capstone/van-hanh/charter-v0.md#vai-trò | Đã hoàn thiện bảng RACI 8 quyết định với đúng một A là chức danh nghiệp vụ cho mỗi dòng, không giao A cho Data Engineering/IT và đồng bộ sang Charter. |
| Glossary và catalog (Ngày 3) | https://github.com/double-n-021/K5-L3-Track5-DAY03-NhungAnhChang3ChanPlus-MetadataCatalog · capstone/van-hanh/charter-v0.md#glossary--catalog | Đã chép đủ 7 mục chuẩn hóa về owner catalog, baseline độ phủ 11/11 (100%) ngày 2026-12-02, mục tiêu 90 ngày, quy tắc gắn tag [AI, chưa duyệt], luồng duyệt thuật ngữ và 4 lớp chống làm đẹp chỉ số. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | https://github.com/double-n-021/K5-L3-Track5-DAY04-NhungAnhChang3Chan-DataQuality/tree/main/capstone/chat-luong · capstone/van-hanh/charter-v0.md | Đã chép kết quả Ngày 4; cần thống nhất owner giá cước với Ngày 5. |
| Phân loại trường (Ngày 5) | ngay-05/phan-loai-truong.csv | Đã phân loại đủ 20 trường theo 4 lớp nội bộ tách biệt với phân loại dữ liệu cá nhân theo Nghị định 356/2025/NĐ-CP và gắn owner là chức danh nghiệp vụ (cần rà lại thống nhất owner `gia_cuoc_vnd` giữa Ngày 4 và Ngày 5). |
| Ma trận truy cập (Ngày 5) | ngay-05/ma-tran-truy-cap.csv | Đủ ma trận RBAC+ABAC 4 vai trò x 4 lớp theo nguyên tắc mặc định từ chối, kiểm thử khớp 10/10 yêu cầu `Y01..Y10` qua `scripts/kiem_truy_cap.py`. |
| Lịch lưu giữ (Ngày 5) | ngay-05/lich-luu-giu.csv | Đủ 10 tập dữ liệu với thời hạn có căn cứ sàn pháp lý (`NĐ 174/2016`, `NĐ 158/2024`, `TT 71/2024`, `NĐ 53/2022`), phân tách `diem_gps_tho` khỏi GSHT, tôn trọng 3 lệnh giữ pháp lý hiệu lực và xử lý hết hiệu lực `2025-06-30` của lô ảnh CCCD năm 2020. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành (quyết định đổi hệ số cước) | Trưởng khối Vận hành (`chuyen_di`, `stg_chuyen_di`) | Trưởng khối Tài chính | Trưởng khối Vận hành | Chưa khớp ở Ngày 4 (`Trưởng khối Tài chính`); Ngày 2, 3, 5 khớp `Trưởng khối Vận hành`, cần đồng bộ `owners.md` Ngày 4 sang `Trưởng khối Vận hành` (`thanh_toan.so_tien` thuộc Tài chính). |
| trang_thai | Trưởng khối Vận hành (quyết định quy tắc xem chuyến đi) | Trưởng khối Vận hành (`chuyen_di`) | Trưởng khối Vận hành | Không nằm trong 20 trường mẫu Ngày 5 (cùng bảng `chuyen_di` của `Trưởng khối Vận hành`) | Khớp (`Trưởng khối Vận hành` xuyên suốt Ngày 2–4 và bảng `chuyen_di` Ngày 5). |
| tai_xe_id / hồ sơ tài xế | Trưởng khối Vận hành (cấp khối; phân cấp trực tiếp `Trưởng nhóm Quản lý tài xế` ghi trong Charter) | Trưởng nhóm Quản lý tài xế (`tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`) | Trưởng nhóm Quản lý tài xế | Trưởng nhóm Quản lý tài xế (các trường bảng `tai_xe`) | Khớp (`Trưởng nhóm Quản lý tài xế` xuyên suốt Ngày 3–5, thuộc khối Vận hành theo phân cấp từ RACI Ngày 2). |

## Điểm yếu nhất nhóm tự thấy

Thứ nhất, ở phần nhất quán Owner giữa các ngày, trường `chuyen_di.gia_cuoc_vnd` đang có sự khác nhau giữa `owners.md` Ngày 4 (`Trưởng khối Tài chính`) và Ngày 2, 3, 5 (`Trưởng khối Vận hành`), cần đồng bộ `owners.md` Ngày 4 sang `Trưởng khối Vận hành` (còn `thanh_toan.so_tien` vẫn thuộc `Trưởng khối Tài chính`) trước khi nộp; thứ hai, mốc tính thời hạn lưu giữ hiện tại đang cố định theo `cuoi_nam_tao` (tất cả 10 tập) thay vì gắn với sự kiện kết thúc hợp đồng/nghỉ việc của tài xế đối với `anh_cccd_tai_xe` và `anh_khuon_mat_tai_xe`, đồng thời một số tập chưa có sàn luật riêng (`diem_gps_tho`, `chat_ho_tro`, `ghi_am_tong_dai`) đang chờ Pháp chế chốt thời hạn cuối cùng (hướng khắc phục: gửi phiếu hỏi chính thức tới Trưởng ban Pháp chế trước Ngày 6 và đồng bộ lại `owners.md` Ngày 4).
