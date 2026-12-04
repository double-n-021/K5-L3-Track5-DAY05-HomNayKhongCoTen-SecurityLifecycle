# Phân công công việc nhóm 3 thành viên · Track 5 · Day 05

Tài liệu này điều phối toàn bộ công việc cho nhóm **3 thành viên** trên fork chung `https://github.com/double-n-021/K5-L3-Track5-DAY05-HomNayKhongCoTen-SecurityLifecycle` cho cả **3 giờ thực hành trên lớp (3 chu trình + Lab 5)** lẫn **Checkpoint 1 (Data Governance Charter)**.

Hiện tại bảng phân công sử dụng 3 vị trí chuẩn là `Member A`, `Member B`, `Member C` và **chưa gán cố định cá nhân nào vào vị trí nào**. Khi bắt đầu buổi làm việc, 3 thành viên tự nhận vị trí vào bảng ở Mục 1 rồi đồng bộ sang [TEAM.md](../TEAM.md).

## 1. Danh sách thành viên trên fork (chưa chốt vị trí)

Theo quy định của fork công khai trong [TEAM.md](../TEAM.md), chỉ sử dụng tên tài khoản GitHub và để trống họ tên, MSSV.

| Tài khoản GitHub | Trạng thái trên fork | Vị trí nhận (`Member A` / `Member B` / `Member C`) |
| - | - | - |
| `@double-n-021` | Owner của fork | (Chưa điền) |
| `@Jay-Gabriel` | Collaborator (đã gửi lời mời) | (Chưa điền) |
| `@thbao4545` | Collaborator (đã gửi lời mời) | (Chưa điền) |

## 2. Nguyên tắc phân công đều và kỷ luật làm việc

1. **Khối lượng kỹ thuật và quản trị ngang nhau:** Cả 3 thành viên đều trực tiếp làm phân tích chính sách, sửa cấu hình JSON/CSV, chạy script Python kiểm chứng và viết phần nội dung của mình trong `ngay-05/lab-5.md` và `capstone/van-hanh/charter-v0.md`.
2. **Luân phiên đủ cả 3 vai theo hướng dẫn lớp:** Trong 3 chu trình mở đầu, mỗi người lần lượt giữ đủ 3 vai:
   - **Người gõ (Builder):** Trực tiếp chỉnh file CSV/JSON trong `ngay-05/`.
   - **Người đọc (Reader):** Đọc to yêu cầu từ đề bài, canh giờ theo [CHECKPOINTS.md](../CHECKPOINTS.md), đối chiếu căn cứ pháp lý và luật chơi trong [RULES.md](../RULES.md).
   - **Người chạy (Runner) kiêm Kiểm chứng (Auditor):** Chạy script kiểm thử, ghi lại số liệu thực tế và rà lỗi theo [RUBRIC.md](../RUBRIC.md).
3. **Làm việc trên nhánh riêng, không sửa trực tiếp dữ liệu nguồn:** Tuyệt đối không mở Pull Request vào repo gốc `VinUni-AI20k`. Mọi nhánh chỉ mở PR vào nhánh `main` của fork `double-n-021`. Tuyệt đối không sửa bất kỳ tệp nào trong `du-lieu/`.
4. **Bảo mật khóa và đầu ra tập kiểm:** Không ghi khóa token vào code hoặc file trong repo; chỉ truyền qua biến môi trường `CASECO_KHOA_TOKEN`. Không push tệp `ket-qua/phat_hien_kiem.csv` (chứa giá trị gốc) lên fork công khai; chỉ push `ket-qua/chat_kiem_da_che.csv`.
5. **Trung thực nguồn gốc và số liệu:** Ghi đúng số liệu do script in ra, không chạy lại chỉ để làm đẹp báo cáo. Nếu dùng trợ lý AI hỗ trợ nháp regex hoặc mẫu kiểm tra, bắt buộc ghi rõ nguồn trong `ngay-05/lab-5.md` và tự kiểm tra lại trên tập dev.

## 3. Bảng luân phiên 3 vai trong 3 chu trình trên lớp (0:10 đến 1:10)

| Chu trình (Khung giờ) | Nội dung và tệp đầu ra | Người gõ (Builder) | Người đọc (Reader) | Người chạy & Kiểm chứng (Runner/Auditor) |
| - | - | - | - | - |
| **Chu trình 1** (`0:10` đến `0:30`) | Phân loại 20 trường của CaseCo vào `ngay-05/phan-loai-truong.csv` (lớp nội bộ, loại DLCN, căn cứ, owner là chức danh nghiệp vụ) | `Member A` | `Member B` | `Member C` |
| **Chu trình 2** (`0:30` đến `0:50`) | Thiết kế nháp ma trận truy cập 4 vai trò x 4 lớp vào `ngay-05/ma-tran-truy-cap.csv` (Default Deny + điều kiện ABAC) | `Member B` | `Member C` | `Member A` |
| **Chu trình 3** (`0:50` đến `1:10`) | Thảo luận 6 tình huống chọn kỹ thuật bảo vệ và lập nháp `ngay-05/lich-luu-giu.csv` (thời hạn, căn cứ, việc hết hạn, Legal Hold) | `Member C` | `Member A` | `Member B` |

## 4. Chia đều 3 gói việc song song cho Lab 5 và Checkpoint 1

Từ `1:20` đến `2:45`, khối lượng của **Lab 5 (4 chặng, 100 điểm)** và **Checkpoint 1 (20% điểm khóa học)** được chia thành **3 gói ngang bằng nhau**, tách biệt tệp cấu hình để làm song song không bị xung đột.

### Bảng tóm tắt 3 gói việc

| Vị trí | Gói việc Lab 5 (1:20 đến 2:10) | Gói việc Checkpoint 1 (2:10 đến 2:45) | Tệp chịu trách nhiệm chính | Reviewer chéo |
| - | - | - | - | - |
| **Member A** | Hoàn thiện & soát lại 20 dòng `ngay-05/phan-loai-truong.csv` + Thực hiện **Chặng 3 (Truy cập)**: hoàn thiện `ngay-05/ma-tran-truy-cap.csv`, chạy `scripts/kiem_truy_cap.py`, xử lý 10 yêu cầu `Y01..Y10`, viết mục Chặng 3 trong `ngay-05/lab-5.md` | Kế thừa & chuẩn hóa mục **Vai trò (RACI Day 02)** và mục **Glossary & catalog (Day 03)** vào `capstone/van-hanh/charter-v0.md`; điền 2 dòng tương ứng trong `capstone/checkpoint-1.md` | `ngay-05/phan-loai-truong.csv`, `ngay-05/ma-tran-truy-cap.csv`, phần Chặng 3 của `ngay-05/lab-5.md`, nửa đầu `charter-v0.md` | `Member C` |
| **Member B** | Thực hiện **Chặng 1 (Nhận diện PII)** và **Chặng 2 (Che dữ liệu)**: sửa `ngay-05/nhan-dien.json` (6 loại bắt buộc `EMAIL, SDT, CCCD, BIEN_SO, STK, THE`), chạy `scripts/quet_pii.py`, cấu hình `ngay-05/chinh-sach-che.json`, xuất `ket-qua/chat_kiem_da_che.csv`, viết mục Chặng 1 & 2 trong `ngay-05/lab-5.md` | Kế thừa & chuẩn hóa mục **Lineage và chất lượng dữ liệu (Day 04)** vào `capstone/van-hanh/charter-v0.md`; điền dòng Ngày 4 và rà bảng **Soát chéo owner** (khớp Day 02, 03, 04, 05) trong `capstone/checkpoint-1.md` | `ngay-05/nhan-dien.json`, `ngay-05/chinh-sach-che.json`, `ket-qua/chat_kiem_da_che.csv`, phần Chặng 1 & 2 của `ngay-05/lab-5.md`, mục Ngày 4 trong `charter-v0.md` | `Member A` |
| **Member C** | Thực hiện **Chặng 4 (Lưu giữ)**: hoàn thiện `ngay-05/lich-luu-giu.csv` cho 10 tập (đủ sàn luật và Legal Hold), chạy `scripts/kiem_luu_giu.py`, viết mục Chặng 4 và **Kết luận** trong `ngay-05/lab-5.md` | Viết trọn vẹn 9 ý mục **Phân loại, truy cập và vòng đời (Day 05)** trong `capstone/van-hanh/charter-v0.md`; hoàn thiện các dòng Ngày 5 và **Điểm yếu nhất** trong `capstone/checkpoint-1.md`; chạy kiểm tổng `labkit` | `ngay-05/lich-luu-giu.csv`, phần Chặng 4 & Kết luận của `ngay-05/lab-5.md`, mục Ngày 5 trong `charter-v0.md`, hoàn tất `capstone/checkpoint-1.md` | `Member B` |

### Quy tắc ghép tệp dùng chung (`ngay-05/lab-5.md`, `charter-v0.md`, `TEAM.md`) để không bị xung đột
- **Đợt 1 (Kết thúc Lab 5):**
  1. `Member B` merge trước (đưa `nhan-dien.json`, `chinh-sach-che.json`, `chat_kiem_da_che.csv` và mục Chặng 1 & 2 của `lab-5.md`).
  2. `Member A` pull `main`, ghép tiếp `phan-loai-truong.csv`, `ma-tran-truy-cap.csv` và mục Chặng 3 của `lab-5.md` rồi merge.
  3. `Member C` pull `main`, ghép tiếp `lich-luu-giu.csv`, mục Chặng 4 + Kết luận của `lab-5.md`, chạy `py -m labkit` xác nhận báo `Sẵn sàng nộp.` rồi merge.
- **Đợt 2 (Kết thúc Checkpoint 1):**
  1. `Member A` merge phần **Vai trò** và **Glossary & catalog** vào `charter-v0.md` + `checkpoint-1.md`.
  2. `Member B` pull `main`, điền phần **Lineage và chất lượng dữ liệu** + soát chéo owner 4 ngày rồi merge.
  3. `Member C` pull `main`, điền phần **Phân loại, truy cập và vòng đời** + điểm yếu nhất, chạy `py -m labkit --checkpoint-1` xác nhận `Sẵn sàng nộp Checkpoint 1.` rồi merge.
- **Mục cá nhân trong `TEAM.md`:** Mỗi thành viên cập nhật đúng mục `### @<ten-github>` của mình trong nhánh của chính mình ở Đợt 2.

## 5. Lộ trình thực hiện chi tiết từng bước (Dễ theo dõi từ đầu đến cuối)

### Bước 0 · Chuẩn bị môi trường và chốt vị trí (Trước giờ học hoặc 5 phút đầu)
1. Cả 3 thành viên accept lời mời Collaborator trên repo `double-n-021/K5-L3-Track5-DAY05-HomNayKhongCoTen-SecurityLifecycle`, clone về máy và checkout nhánh `main`.
2. Chốt nhanh ai nhận `Member A`, `Member B`, `Member C` và ghi vào [TEAM.md](../TEAM.md) cùng mục 1 của file này.
3. Mở PowerShell kiểm tra môi trường sẵn sàng:

```powershell
$env:PYTHONUTF8 = "1"
py check_setup.py
```

- **Tiêu chí qua bước:** In ra `Sẵn sàng`. Mở thêm `docs/lab/huong-dan-hoc-vien-ngay-5.html` và `docs/lab/timer-lab-5.html` trên trình duyệt để theo dõi đồng hồ.

### Bước 1 · Thực hiện 3 chu trình mở đầu trên lớp (`0:10` đến `1:10`)
1. **Chu trình 1 (`0:10` đến `0:30`):** Cả nhóm đọc `du-lieu/danh-muc-truong.csv`, phân loại đủ 20 trường vào `ngay-05/phan-loai-truong.csv`. Kiểm tra kỹ sự khác nhau giữa dữ liệu cá nhân cơ bản (Điều 3 Nghị định 356/2025) và nhạy cảm (Điều 4 khoản 1 Nghị định 356/2025); mọi `owner` phải là chức danh nghiệp vụ (không dùng `Data Engineering` hay `IT`).
2. **Chu trình 2 (`0:30` đến `0:50`):** Điền khung 4 vai trò x 4 lớp vào `ngay-05/ma-tran-truy-cap.csv`, đảm bảo mặc định từ chối (`KHONG`) với ô chưa có mục đích, và gắn điều kiện ABAC (`co_ticket`, `trong_ca`) cho dữ liệu `MAT` và `HAN_CHE`.
3. **Chu trình 3 (`0:50` đến `1:10`):** Thảo luận kỹ thuật che/token/ẩn danh và điền nháp 10 dòng vào `ngay-05/lich-luu-giu.csv` (xác định rõ tập nào có sàn luật, tập nào chờ Pháp chế).
4. **Kiểm tra nhanh cuối giờ lý thuyết (`1:10` đến `1:20`):** Chạy `py -m labkit` để xác nhận 3 dòng `phan-loai`, `ma-tran`, `lich-luu-giu` hết lỗi định dạng cơ bản.

### Bước 2 · Triển khai Lab 5 theo 4 chặng (`1:20` đến `2:10`)
3 thành viên chạy song song gói việc của mình:

- **Việc của `Member B` (Chặng 1 & 2 · 24 phút):**
  1. Đọc `du-lieu/chat_dev.csv` và `du-lieu/chat_dev_nhan.csv`. Sửa bộ `SDT` (hỗ trợ dấu cách, dấu chấm, đầu `+84`, loại trừ mã chuyến `CX...`, hotline `1900...`), bổ sung 4 loại bắt buộc `CCCD` (`kiem_tra: "ma_tinh_cccd"`), `BIEN_SO`, `STK` (dùng điểm nền thấp dưới ngưỡng + `ngu_canh` + `loai_tru`), `THE` (`kiem_tra: "luhn"`). Không hardcode theo tập kiểm.
  2. Chạy đánh giá tập dev và thử câu đơn:
     ```powershell
     $env:PYTHONUTF8 = "1"
     py scripts/quet_pii.py
     py scripts/quet_pii.py --van-ban "Gọi giúp em 0912 345 678 nhé"
     ```
  3. Thiết lập toán tử trong `ngay-05/chinh-sach-che.json` (`token` cho trường cần nối bảng, `che:<n>` cho đối chiếu cuối, `thay:<NHAN>` hoặc `xoa` tùy người nhận; nếu dùng `giu` phải giải thích lý do trong `lab-5.md`).
  4. Đặt biến môi trường khóa bí mật (không ghi vào repo) và xuất bản che tập kiểm:
     ```powershell
     $env:CASECO_KHOA_TOKEN = "khoa-bi-mat-nhom-day05-khong-commit"
     py scripts/quet_pii.py --tap kiem --che
     ```
  5. Mở 10 dòng đầu của `ket-qua/chat_kiem_da_che.csv` kiểm tra xem còn sót PII nào không, rồi điền bảng Chặng 1, Chặng 2 và 3 câu hỏi phụ vào `ngay-05/lab-5.md`.

- **Việc của `Member A` (Chặng 3 · 12 phút + rà phân loại 20 trường):**
  1. Rà lại `ngay-05/phan-loai-truong.csv` khớp 100% với danh mục `du-lieu/danh-muc-truong.csv`.
  2. Kiểm thử `ngay-05/ma-tran-truy-cap.csv` trên 10 yêu cầu `Y01` đến `Y10`:
     ```powershell
     $env:PYTHONUTF8 = "1"
     py scripts/kiem_truy_cap.py
     ```
  3. Lưu ý mã nguồn `scripts/kiem_truy_cap.py` có đối chiếu cột `muc_dich_duoc_phep` (nếu không để trống thì phải ghi đúng mã mục đích như `goi_lai_khach;tra_cuu_khieu_nai` ngăn cách bằng dấu `;`, không viết câu dài).
  4. Đối chiếu từng yêu cầu `Y01`..`Y10`: nếu máy cấp sai logic nghiệp vụ (ví dụ cấp thừa cho Marketing hay bỏ sót điều kiện), sửa ma trận và chạy lại. Điền bảng 10 dòng Chặng 3 và 1 ví dụ tách nhiệm vụ (Segregation of Duties) vào `ngay-05/lab-5.md`.

- **Việc của `Member C` (Chặng 4 · 14 phút):**
  1. Đối chiếu 10 tập trong `du-lieu/kho_luu_tru.csv` và 4 dòng trong `du-lieu/giu_phap_ly.csv`.
  2. Điền đầy đủ `ngay-05/lich-luu-giu.csv` theo đúng sàn pháp lý:
     - `chung_tu_thanh_toan`: Nghị định 174/2016/NĐ-CP (Điều 13, tối thiểu 120 tháng).
     - `chuyen_di` (hợp đồng vận tải điện tử): Nghị định 158/2024/NĐ-CP.
     - `du_lieu_gsht` và `hinh_anh_lai_xe`: Thông tư 71/2024/TT-BCA (lưu ý `diem_gps_tho` đến từ app tài xế, không phải thiết bị GSHT).
     - `log_dang_nhap` và các tập còn lại: ghi rõ sàn luật hoặc mục đích công khai theo Luật 19/2023/QH15 (Điều 16, 17, 20) kèm câu hỏi gửi Pháp chế.
  3. Chạy kiểm thử theo 2 mốc thời gian:
     ```powershell
     $env:PYTHONUTF8 = "1"
     py scripts/kiem_luu_giu.py
     py scripts/kiem_luu_giu.py --ngay 2027-12-31
     ```
  4. Kiểm tra các lô `2022` đang giữ pháp lý không bị xóa dù hết hạn; điền bảng tổng số dòng theo việc, trả lời 4 câu hỏi và viết **Kết luận** trong `ngay-05/lab-5.md`.

- **Nghiệm thu cuối Lab 5 (Merge Đợt 1 xong):**
  ```powershell
  $env:PYTHONUTF8 = "1"
  py -m labkit
  ```
  Đảm bảo kết quả cuối in: `Sẵn sàng nộp.`

### Bước 3 · Hoàn thiện Checkpoint 1 – Data Governance Charter (`2:10` đến `2:45`)
1. `Member A` lấy bảng RACI từ repo Day 02 của nhóm và mục Glossary & Catalog từ repo Day 03 của nhóm điền vào `capstone/van-hanh/charter-v0.md`.
2. `Member B` lấy phần Lineage & Chất lượng dữ liệu từ repo Day 04 điền vào `capstone/van-hanh/charter-v0.md`, đồng thời đối chiếu bảng **Soát chéo owner** cho 3 CDE (`gia_cuoc_vnd`, `trang_thai`, `tai_xe_id / hồ sơ tài xế`) từ Day 02 qua Day 03, Day 04 đến Day 05 trong `capstone/checkpoint-1.md`.
3. `Member C` điền đủ 9 ý của mục **Phân loại, truy cập và vòng đời** trong `capstone/van-hanh/charter-v0.md` (liên kết đúng tới `ngay-05/phan-loai-truong.csv`, `ngay-05/ma-tran-truy-cap.csv`, `ngay-05/lich-luu-giu.csv`), giữ nguyên 2 dòng `Điền ở Ngày 12.` và `Điền ở Ngày 6.` ở các mục chưa học, và hoàn thiện `capstone/checkpoint-1.md`.
4. Chạy kiểm tra Checkpoint 1 sau khi merge Đợt 2:
   ```powershell
   $env:PYTHONUTF8 = "1"
   py -m labkit --checkpoint-1
   ```
   Đảm bảo kết quả cuối in: `Sẵn sàng nộp Checkpoint 1.`

### Bước 4 · Chấm chéo, Bàn giao và Việc cá nhân (`2:45` đến `3:00` và trước `23:59`)
1. **Chấm chéo trong lớp (`2:45`):** Đổi link fork với nhóm chấm chéo ghi trong `TEAM.md`, kiểm theo 6 câu hỏi trong `docs/handouts/14-checkpoint-1.md` và để lại 3 nhận xét trong GitHub Issue của nhóm bạn.
2. **Nộp bài nhóm (trước `23:59` UTC+7):** Kiểm tra `git status` không sót `ket-qua/phat_hien_kiem.csv` hay file nháp thừa. Mỗi thành viên nộp **cùng link fork `https://github.com/double-n-021/K5-L3-Track5-DAY05-HomNayKhongCoTen-SecurityLifecycle`** lên LMS.
3. **Hai việc cá nhân bắt buộc:**
   - Hoàn thành **Phiếu ra lớp (2 câu trên giấy)** trong 5 phút cuối giờ theo `docs/handouts/15-phieu-ra-lop-va-bai-ve-nha.md`.
   - Nộp **Bài viết cá nhân (tối đa 400 chữ)** trên LMS trước buổi Ngày 6 về hành trình 1 trường `HAN_CHE` của CaseCo.

## 6. Quy trình Git cho 3 người để tránh xung đột

Mỗi thành viên tạo nhánh riêng từ `main` mới nhất của fork nhóm:

```powershell
# 1. Dong bo nhanh main moi nhat tu fork
git checkout main
git pull --rebase origin main

# 2. Tao nhanh rieng theo vi tri va dot (vi du Member B o Dot 1)
git checkout -b feat/member-b-lab5-pii-che

# 3. Kiem tra file truoc khi add (tuyet doi khong add ket-qua/phat_hien_kiem.csv hay du-lieu/)
git status --short

# 4. Stage dung file phu trach va commit
git add ngay-05/nhan-dien.json ngay-05/chinh-sach-che.json ket-qua/chat_kiem_da_che.csv ngay-05/lab-5.md
git commit -m "feat(lab5): hoan thien nhan dien PII va chinh sach che"

# 5. Day nhanh len fork va tao Pull Request vao main cua double-n-021
git push -u origin feat/member-b-lab5-pii-che
```

## 7. Checklist 6 lỗi dễ mất điểm bắt buộc kiểm trước khi nộp

1. **Owner là phòng ban hoặc đội kỹ thuật:** Mọi `owner` trong `phan-loai-truong.csv`, `lich-luu-giu.csv` và chữ `A` trong RACI phải là chức danh nghiệp vụ (ví dụ `Trưởng khối Vận hành`, `Trưởng khối Tài chính`, `Trưởng ban Pháp chế`, `Trưởng bộ phận Chăm sóc khách hàng`), tuyệt đối không ghi `Data Engineering`, `IT` hay `Team Data`.
2. **Lỗi `muc_dich_duoc_phep` trong `kiem_truy_cap.py`:** Không viết văn xuôi vào cột `muc_dich_duoc_phep` nếu muốn yêu cầu hợp lệ được cấp; chỉ điền mã mục đích khớp `du-lieu/yeu-cau-truy-cap.csv` (ngăn cách bằng `;`) hoặc để trống nếu dòng đó không giới hạn mã mục đích.
3. **Đặt `giu` trong `chinh-sach-che.json` mà không có lý do:** Mọi loại đặt `giu` bắt buộc phải giải trình lý do trong `ngay-05/lab-5.md`.
4. **Sửa tệp trong `du-lieu/` hoặc đẩy `ket-qua/phat_hien_kiem.csv`:** Vi phạm quy định dữ liệu và lộ giá trị gốc tập kiểm lên repo công khai.
5. **Nhầm `diem_gps_tho` với `du_lieu_gsht` hoặc quên kiểm tra ngày hết giữ pháp lý:** `anh_cccd_tai_xe` năm 2020 có `het_hieu_luc = 2025-06-30` nên đã hết giữ pháp lý tại ngày kiểm tra `2026-12-03`.
6. **Còn sót ký tự giữ chỗ khi chạy `labkit`:** Trước khi chạy `py -m labkit --checkpoint-1`, kiểm tra `TEAM.md`, `ngay-05/lab-5.md`, `capstone/van-hanh/charter-v0.md` và `capstone/checkpoint-1.md` không còn `…`, `<...>`, `<link ` hay `Điền ở Ngày [1-5]` ở dòng nội dung.
