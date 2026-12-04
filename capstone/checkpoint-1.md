# Checkpoint 1 · Data Governance Charter · Nhóm HomNayKhongCoTen

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | https://github.com/dihnhuonq130104/K5-L3-Track5-DAY02-TapDoanBaChan-GovernanceCouncil/blob/main/capstone/van-hanh/raci.md · capstone/van-hanh/charter-v0.md#vai-trò | Đã hoàn thiện bảng RACI 8 quyết định với đúng một A là chức danh nghiệp vụ cho mỗi dòng, không giao A cho Data Engineering/IT và đồng bộ sang Charter. |
| Glossary và catalog (Ngày 3) | https://github.com/double-n-021/K5-L3-Track5-DAY03-NhungAnhChang3ChanPlus-MetadataCatalog · capstone/van-hanh/charter-v0.md#glossary--catalog | Đã chép đủ 7 mục chuẩn hóa về owner catalog, baseline độ phủ 11/11 (100%) ngày 2026-12-02, mục tiêu 90 ngày, quy tắc gắn tag [AI, chưa duyệt], luồng duyệt thuật ngữ và 4 lớp chống làm đẹp chỉ số. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | https://github.com/double-n-021/K5-L3-Track5-DAY04-NhungAnhChang3Chan-DataQuality/tree/main/capstone/chat-luong · capstone/van-hanh/charter-v0.md | Đã chép kết quả Ngày 4; cần thống nhất owner giá cước với Ngày 5. |
| Phân loại trường (Ngày 5) | ngay-05/phan-loai-truong.csv | … |
| Ma trận truy cập (Ngày 5) | ngay-05/ma-tran-truy-cap.csv | … |
| Lịch lưu giữ (Ngày 5) | ngay-05/lich-luu-giu.csv | … |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành (quyết định đổi hệ số cước) | Bản catalog địa phương chưa ghi owner | Trưởng khối Tài chính | Trưởng khối Vận hành | Chưa khớp; nhóm xác nhận phạm vi quyết định và owner CDE. |
| trang_thai | Chưa thấy quyết định riêng trong RACI | Bản catalog địa phương chưa ghi owner | Trưởng khối Vận hành | Không có trường trong danh mục Ngày 5 | Chưa đủ bằng chứng. |
| tai_xe_id / hồ sơ tài xế | Chưa thấy quyết định riêng trong RACI | Bản catalog địa phương chưa ghi owner | Trưởng nhóm Quản lý tài xế | Trưởng nhóm Quản lý tài xế (hồ sơ tài xế) | Khớp giữa Ngày 4 và 5; còn thiếu bằng chứng Ngày 2 và 3. |

## Điểm yếu nhất nhóm tự thấy

…
