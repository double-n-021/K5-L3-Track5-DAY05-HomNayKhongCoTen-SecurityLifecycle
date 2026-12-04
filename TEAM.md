# TEAM · Track 5 · Day 05

- **Tên nhóm**: HomNayKhongCoTen
- **Lớp**: L3-4 · Track 5
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @Jay-Gabriel | | | Member A: phân loại 20 trường, Chặng 3 ma trận truy cập, Checkpoint 1 (Vai trò RACI Ngày 2 + Glossary & catalog Ngày 3) |
| 2 | | | | |
| 3 | | | | |

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | @Jay-Gabriel | | |
| Chu trình 2 · truy cập | | | @Jay-Gabriel |
| Chu trình 3 · bảo vệ và vòng đời | | @Jay-Gabriel | |
| Lab 5 | @Jay-Gabriel (Chặng 3 & phân loại) | | @Jay-Gabriel (kiem_truy_cap.py) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @Jay-Gabriel

- Việc đã làm: Nhận vị trí Member A — phân loại đủ 20 trường CaseCo theo lớp mật nội bộ và Nghị định 356/2025/NĐ-CP (`ngay-05/phan-loai-truong.csv`), xây dựng ma trận truy cập RBAC+ABAC 4×4 (`ngay-05/ma-tran-truy-cap.csv`), kiểm thử 10 yêu cầu `Y01..Y10` bằng `scripts/kiem_truy_cap.py`, hoàn thành Chặng 3 & ví dụ tách nhiệm vụ trong `ngay-05/lab-5.md`, đồng thời hợp nhất phần Vai trò (RACI Ngày 2) và Glossary & catalog (Ngày 3) vào Checkpoint 1 (`capstone/van-hanh/charter-v0.md`, `capstone/checkpoint-1.md`).
- Điều học được: Phân loại dữ liệu phải tách hai trục (mức mật nội bộ quyết định chuẩn xử lý vs nhãn pháp lý theo Nghị định 356/2025/NĐ-CP — ví dụ `so_cccd` là cơ bản nhưng vẫn xếp `HAN_CHE`, còn `anh_cccd` và vị trí GPS là nhạy cảm); khi phân quyền theo mục đích, kết hợp Default Deny + RBAC làm xương sống + ABAC (`co_ticket;trong_ca`) và mã hóa/token hóa giúp chặn lạm quyền hiệu quả.

### @ten-github

- Việc đã làm:
- Điều học được:
