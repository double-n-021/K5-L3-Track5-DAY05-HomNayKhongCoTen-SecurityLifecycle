# Checkpoint 1 · Data Governance Charter · Nhóm HomNayKhongCoTen

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | … | … |
| Glossary và catalog (Ngày 3) | … | … |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | … | … |
| Phân loại trường (Ngày 5) | ngay-05/phan-loai-truong.csv | … |
| Ma trận truy cập (Ngày 5) | ngay-05/ma-tran-truy-cap.csv | … |
| Lịch lưu giữ (Ngày 5) | ngay-05/lich-luu-giu.csv | Đủ 10 tập dữ liệu với thời hạn có căn cứ sàn pháp lý (`NĐ 174/2016`, `NĐ 158/2024`, `TT 71/2024`, `NĐ 53/2022`), phân tách `diem_gps_tho` khỏi GSHT, tôn trọng 3 lệnh giữ pháp lý hiệu lực và xử lý hết hiệu lực `2025-06-30` của lô ảnh CCCD năm 2020. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | … | … | … | … | … |
| trang_thai | … | … | … | … | … |
| tai_xe_id / hồ sơ tài xế | … | … | … | … | … |

## Điểm yếu nhất nhóm tự thấy

Mốc tính thời hạn lưu giữ hiện tại đang cố định theo `cuoi_nam_tao` (tất cả 10 tập) thay vì gắn với sự kiện kết thúc hợp đồng/nghỉ việc của tài xế đối với `anh_cccd_tai_xe` và `anh_khuon_mat_tai_xe`, đồng thời một số tập chưa có sàn luật riêng (`diem_gps_tho`, `chat_ho_tro`, `ghi_am_tong_dai`) đang chờ Pháp chế chốt thời hạn cuối cùng; hướng khắc phục là gửi phiếu hỏi chính thức tới Trưởng ban Pháp chế trước Ngày 6 và bổ sung cơ chế trigger sự kiện nghỉ việc khi sang Day 06. (Sẽ rà bổ sung điểm yếu chung của toàn Charter sau khi Member A và Member B ghép phần Day 02–04 và Chặng 1–3).
