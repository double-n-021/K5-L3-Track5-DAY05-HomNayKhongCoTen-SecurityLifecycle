# TEAM · Track 5 · Day 05

- **Tên nhóm:** HomNayKhongCoTen
- **Lớp:** L3-4 · Track 5
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi:** (Điền trong giờ chấm chéo)

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
| -: | - | - | - | - |
| 1 | `@Jay-Gabriel` (`Member A`) | | | Member A: phân loại 20 trường (`phan-loai-truong.csv`), Chặng 3 ma trận truy cập (`ma-tran-truy-cap.csv`), Checkpoint 1 (Vai trò RACI Ngày 2 + Glossary & catalog Ngày 3) |
| 2 | `@thbao4545` (`Member B`) | | | Member B: Chặng 1 `nhan-dien.json` (`quet_pii.py`), Chặng 2 `chinh-sach-che.json` (`chat_kiem_da_che.csv`), Checkpoint 1 (Lineage & Chất lượng dữ liệu Ngày 4 + Soát chéo owner) |
| 3 | `@double-n-021` (`Member C`) | | | Member C: Chặng 4 `lich-luu-giu.csv` (`kiem_luu_giu.py`), mục Phân loại/Truy cập/Vòng đời (Ngày 5) trong `charter-v0.md`, hoàn thiện `checkpoint-1.md`, chạy `labkit` tổng hợp |

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
| - | - | - | - |
| Chu trình 1 · phân loại | `@Jay-Gabriel` (`Member A`) | `@thbao4545` (`Member B`) | `@double-n-021` (`Member C`) |
| Chu trình 2 · truy cập | `@thbao4545` (`Member B`) | `@double-n-021` (`Member C`) | `@Jay-Gabriel` (`Member A`) |
| Chu trình 3 · bảo vệ và vòng đời | `@double-n-021` (`Member C`) | `@Jay-Gabriel` (`Member A`) | `@thbao4545` (`Member B`) |
| Lab 5 | `@Jay-Gabriel` (Chặng 3 & phân loại) · `@thbao4545` (Chặng 1 & 2) · `@double-n-021` (Chặng 4) | Luân phiên đọc và soát đối chiếu giữa 3 gói | `@Jay-Gabriel` (`kiem_truy_cap.py`) · `@thbao4545` (`quet_pii.py`) · `@double-n-021` (`kiem_luu_giu.py` & `labkit`) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @Jay-Gabriel

- Việc đã làm: Nhận vị trí Member A — phân loại đủ 20 trường CaseCo theo lớp mật nội bộ và Nghị định 356/2025/NĐ-CP (`ngay-05/phan-loai-truong.csv`), xây dựng ma trận truy cập RBAC+ABAC 4×4 (`ngay-05/ma-tran-truy-cap.csv`), kiểm thử 10 yêu cầu `Y01..Y10` bằng `scripts/kiem_truy_cap.py`, hoàn thành Chặng 3 & ví dụ tách nhiệm vụ trong `ngay-05/lab-5.md`, đồng thời hợp nhất phần Vai trò (RACI Ngày 2) và Glossary & catalog (Ngày 3) vào Checkpoint 1 (`capstone/van-hanh/charter-v0.md`, `capstone/checkpoint-1.md`).
- Điều học được: Phân loại dữ liệu phải tách hai trục (mức mật nội bộ quyết định chuẩn xử lý vs nhãn pháp lý theo Nghị định 356/2025/NĐ-CP — ví dụ `so_cccd` là cơ bản nhưng vẫn xếp `HAN_CHE`, còn `anh_cccd` và vị trí GPS là nhạy cảm); khi phân quyền theo mục đích, kết hợp Default Deny + RBAC làm xương sống + ABAC (`co_ticket;trong_ca`) và mã hóa/token hóa giúp chặn lạm quyền hiệu quả.

### @double-n-021

- Việc đã làm: Nhận vị trí Member C — xây dựng kế hoạch phân công 3 thành viên (`ngay-05/phan-cong-nhom-3-nguoi.md`), hoàn thiện Chặng 4 lịch lưu giữ 10 tập dữ liệu (`ngay-05/lich-luu-giu.csv`) có sàn pháp lý và kiểm tra Legal Hold qua `scripts/kiem_luu_giu.py`, hoàn thiện phần Phân loại, truy cập và vòng đời (Day 05) trong `capstone/van-hanh/charter-v0.md` và phần tự kiểm của Member C trong `capstone/checkpoint-1.md`.
- Điều học được: Phân biệt rõ dữ liệu có sàn pháp lý chuyên ngành (`NĐ 174/2016/NĐ-CP`, `NĐ 158/2024/NĐ-CP`, `TT 71/2024/TT-BCA`, `NĐ 53/2022/NĐ-CP`) với dữ liệu không có sàn (như `diem_gps_tho` từ app tài xế tách biệt khỏi `du_lieu_gsht`), và hiểu cách Legal Hold chặn lệnh xóa dù đã hết hạn lưu giữ bình thường cho tới khi có người có thẩm quyền gỡ giữ.

### @thbao4545

- Việc đã làm: Nhận vị trí Member B — hoàn thiện bộ nhận diện 8 loại dữ liệu cá nhân đạt F1 = 1,00 trên tập dev (`ngay-05/nhan-dien.json`), cấu hình chính sách che theo người nhận (`ngay-05/chinh-sach-che.json`), hoàn thành Chặng 1–2 trong `ngay-05/lab-5.md`, đồng thời tích hợp mục Lineage và chất lượng dữ liệu (Ngày 4) vào `capstone/van-hanh/charter-v0.md` và `capstone/checkpoint-1.md`.
- Điều học được: Cách kết hợp regex, từ ngữ cảnh, từ loại trừ và kiểm tra thuật toán (`luhn`, `ma_tinh_cccd`) để giảm báo nhầm khi nhận diện dữ liệu cá nhân trong văn bản tự do; phân biệt toán tử `token` tất định (cho phép nối bảng nhưng vẫn là dữ liệu giả danh cần giữ khóa ngoài repo) với `thay:<NHÃN>`, và kiểm tra nhất quán owner CDE xuyên suốt các ngày.
