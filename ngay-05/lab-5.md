# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm HomNayKhongCoTen

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1,00 | 0,14 | 0,25 | Không có trên tập dev |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI | 1,00 | 1,00 | 1,00 | Không có trên tập dev; kết quả chưa chứng minh hiệu quả ngoài tập dev |

- Bộ nhận diện khó: họ tên và địa chỉ; hình thức rất đa dạng và tên đường có thể giống tên người.
- Báo nhầm: lần chạy cuối không có báo nhầm trên tập dev; không thể kết luận không có báo nhầm ở dữ liệu khác.
- Nguồn: Codex đề xuất regex, điểm và ngữ cảnh; nhóm đã rà soát và kiểm thử xác nhận trên tập dev (F1 = 1,00) trước khi xuất bản che trên tập kiểm.

## Chặng 2 · Che theo người nhận

Người nhận dự kiến: nhà khoa học dữ liệu cần nối các bản ghi theo số điện thoại; chỉ chia sẻ sau khi rà quyền và bản đã che.

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu | Mã ổn định hỗ trợ nối theo khách mà không hiển thị số gốc. |
| CCCD | `thay:<CCCD>` | Nhà khoa học dữ liệu | Không cần định danh để phân tích. |
| STK | `thay:<STK>` | Nhà khoa học dữ liệu | Giữ dấu hiệu có tài khoản, không đưa số gốc. |
| THE | `thay:<THE>` | Nhà khoa học dữ liệu | Giữ dấu hiệu có thẻ, không đưa số gốc. |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu | Không cần tên gốc để phân tích. |

- `token` tất định cho phép nối các bản ghi; `thay` tạo cùng một nhãn cho mọi số nên không phân biệt được khách. Token cũng cho phép liên kết giữa các tập nên chỉ dùng khi cần nối.
- Khóa `CASECO_KHOA_TOKEN` do Giám đốc An ninh thông tin (CISO) giữ vai trò owner bảo mật và Trưởng Data Engineering (custodian) vận hành trong kho bí mật tách biệt ngoài repo và tách biệt người nhận dữ liệu (khớp `capstone/van-hanh/charter-v0.md`). Tổng đài viên chỉ xem số thật theo đúng quyền, trong ca và có ticket hỗ trợ hợp lệ.
- Chưa đủ cơ sở để dán bản đã che vào AI công cộng: phải rà nội dung còn sót và xác định bản đó thuộc lớp được phép. Token là dữ liệu giả danh, không mặc nhiên ẩn danh.
- Bản `ket-qua/chat_kiem_da_che.csv` đã được xuất bằng khóa truyền qua biến môi trường `CASECO_KHOA_TOKEN` ngoài repo (không lưu khóa trong mã nguồn hay tệp cấu hình); vì tập kiểm không có nhãn trong repo, nhóm cần rà chọn mẫu bản đã che định kỳ để phát hiện bỏ sót.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP (`DAY_DU`: `ho_ten`, `so_dien_thoai`) | Có | Không sửa — tổng đài viên đang trong ca, có ticket cần tên và SĐT để gọi lại khách |
| Y02 | TỪ CHỐI (`KHONG`: `tai_xe.so_cccd`) | Có | Không sửa — gọi lại khách không cần số CCCD của tài xế; lớp `HAN_CHE` mặc định từ chối với tổng đài viên |
| Y03 | CẤP (`TONG_HOP`: `diem_don_vi_do_kinh_do`; `DAY_DU`: `gia_cuoc_vnd`) | Có | Không sửa — huấn luyện mô hình giá chỉ cần tọa độ tổng hợp theo vùng (giảm rủi ro định vị cá nhân) và giá cước |
| Y04 | CẤP (`TOKEN`: `so_dien_thoai`, `lich_su_chuyen`) | Có | Không sửa — nhà khoa học dữ liệu nối bảng theo khách bằng mã `TOKEN` ổn định, không cần xem SĐT hay lịch sử gốc |
| Y05 | CẤP (`CHE`: `email`; `DAY_DU`: `dong_y_tiep_thi`) | Có | Không sửa — Marketing xem cờ đồng ý tiếp thị ở mức gốc và email bị che một phần trên giao diện quản trị (khi gửi chiến dịch đi qua cổng gửi thư) |
| Y06 | TỪ CHỐI (`KHONG`: `diem_don_vi_do_kinh_do`) | Có | Không sửa — Marketing gửi khuyến mãi không cần tọa độ GPS nhạy cảm (`HAN_CHE`) của hành khách |
| Y07 | CẤP (`DAY_DU`: `anh_cccd`, `so_cccd`) | Có | Không sửa — vận hành tài xế cần đối chiếu hồ sơ eKYC hợp lệ, thỏa mãn đủ điều kiện ABAC (`co_ticket`, `trong_ca`) |
| Y08 | TỪ CHỐI (`KHONG`: `khai_bao_suc_khoe`) | Có | Không sửa — yêu cầu gửi `ngoai_ca`, không có ticket và mục đích `xep_ca_tai_xe` không cần đọc hồ sơ sức khỏe nhạy cảm |
| Y09 | TỪ CHỐI (`KHONG`: `noi_dung_chat`) | Có | Không sửa — tổng đài viên có ticket nhưng truy cập `ngoai_ca`, bị điều kiện ABAC `trong_ca` chặn đúng chính sách |
| Y10 | CẤP (`DAY_DU`: `doanh_thu_theo_kenh_tuan`) | Có | Không sửa — dữ liệu báo cáo tổng hợp `NOI_BO` phục vụ phân tích kênh trong ca |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Người phê duyệt quyền truy cập dữ liệu lớp `HAN_CHE` và dữ liệu nhạy cảm (`Owner nghiệp vụ` + `Trưởng ban Pháp chế / DPO` soát rủi ro) phải tách biệt hoàn toàn với `Trưởng Data Engineering / IT` là bên thực thi cấp quyền kỹ thuật và giữ khóa token/mã hóa; đồng thời nhân viên `van_hanh_tai_xe` duyệt hồ sơ eKYC tài xế không được kiêm quyền chỉnh sửa hoặc phê duyệt chi trả `tai_xe.so_tai_khoan_ngan_hang`.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
| - | -: |
| XOA | 10.951.000 |
| AN_DANH | 118.598.000 |
| LUU_TRU_LANH | 548.000 |
| GIỮ PHÁP LÝ | 1.989.000 |

*(Kiểm chứng tại ngày mặc định `2026-12-03`: ngoài 4 nhóm trên còn `191.962.000` dòng ở trạng thái `GIỮ` do còn hạn. Khi chạy mô phỏng sang tương lai `--ngay 2027-12-31`: `AN_DANH` tăng lên `202.429.000`, `GIỮ` giảm còn `103.661.000`, `LUU_TRU_LANH` tăng lên `1.427.000`, `XOA` tăng lên `14.542.000`, còn `GIỮ PHÁP LÝ` giữ nguyên `1.989.000` dòng).*

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT:
  - `chuyen_di` (hợp đồng vận tải điện tử): **Nghị định 158/2024/NĐ-CP, điểm c khoản 2 Điều 18** quy định đơn vị kinh doanh vận tải lưu trữ dữ liệu hợp đồng điện tử **tối thiểu 03 năm (`36` tháng)**; lịch đặt `36` tháng rồi chuyển `AN_DANH`.
  - `du_lieu_gsht` (dữ liệu thiết bị giám sát hành trình): **Thông tư 71/2024/TT-BCA, Điều 6** quy định lưu trữ tra cứu trên hệ thống **tối thiểu `01` năm (`12` tháng)** và sao lưu lưu trữ ngoài hệ thống **tối thiểu `03` năm (`36` tháng)**; lịch đặt `36` tháng (`XOA` khi hết hạn và không bị giữ pháp lý).
  - `hinh_anh_lai_xe` (hình ảnh từ thiết bị ghi nhận hình ảnh người lái xe): **Thông tư 71/2024/TT-BCA, Điều 6** quy định lưu trữ tra cứu trên hệ thống **tối thiểu `03` tháng** và sao lưu ngoài hệ thống **tối thiểu `01` năm (`12` tháng)**; lịch đặt `12` tháng (`XOA` khi hết hạn).
  - Vì sao `diem_gps_tho` không theo sàn GSHT: `diem_gps_tho` là tọa độ GPS thô thu thập mỗi 5 giây **từ ứng dụng di động của tài xế**, không phải dữ liệu từ thiết bị giám sát hành trình (GSHT) gắn trên xe theo Thông tư 71/2024/TT-BCA; mặt khác theo **Nghị định 356/2025/NĐ-CP điểm h khoản 1 Điều 4**, dữ liệu vị trí qua dịch vụ định vị là dữ liệu cá nhân nhạy cảm nên phải áp dụng nguyên tắc giảm thiểu và chỉ giữ ngắn theo mục đích (`12` tháng rồi `AN_DANH`, đang chờ Pháp chế duyệt rút ngắn còn 3 đến 6 tháng).
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: Các tập không có sàn luật chuyên ngành cụ thể (`diem_gps_tho`, `chat_ho_tro`, `ghi_am_tong_dai`, `anh_cccd_tai_xe`, `anh_khuon_mat_tai_xe`) hiện đặt theo mục đích công khai theo **Luật Bảo vệ quyền lợi người tiêu dùng 19/2023/QH15 (Điều 16, 17, 20)** và **Nghị định 356/2025/NĐ-CP (Điều 4)**. Các câu hỏi đã mở chờ Pháp chế trả lời: `(1)` Với `anh_cccd_tai_xe` và `anh_khuon_mat_tai_xe`, mốc tính thời hạn xóa có thể chuyển từ `cuoi_nam_tao` sang mốc sau ngày tài xế chấm dứt hợp đồng (hoặc xóa ngay ảnh khuôn mặt khi tài xế nghỉ việc) không? `(2)` Thời hạn `12` tháng cho `diem_gps_tho` có thể rút xuống `3` hoặc `6` tháng theo chu kỳ khiếu nại và hậu kiểm `TT 71/2024/TT-BCA` đối với dữ liệu camera tại máy chủ đơn vị vận tải không?
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: Vì dữ liệu đang là chứng cứ phục vụ tranh chấp, thanh tra hoặc tố tụng (`du-lieu/giu_phap_ly.csv`: 3 tập năm 2022 gồm `chat_ho_tro`, `ghi_am_tong_dai`, `du_lieu_gsht` đang là chứng cứ vụ kiện tai nạn tháng 8/2022 đang xét xử); việc xóa dù hết hạn lưu giữ bình thường sẽ làm mất chứng cứ và vi phạm nghĩa vụ tố tụng. Chỉ **người yêu cầu giữ có thẩm quyền hoặc người đứng đầu bộ phận Pháp chế** (`Trưởng ban Pháp chế`, hoặc `Kế toán trưởng` phối hợp Pháp chế đối với lệnh giữ kiểm tra thuế khi có quyết định kết thúc thanh tra) mới có quyền gỡ lệnh giữ khi có văn bản/xác nhận kết thúc vụ việc (ví dụ lệnh giữ `anh_cccd_tai_xe` năm 2020 đã hết hiệu lực ngày `2025-06-30` nên đến `2026-12-03` được chuyển sang `XOA`).
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: **Owner nghiệp vụ** của từng tập dữ liệu (ví dụ `Trưởng khối Tài chính`, `Trưởng khối Vận hành`, `Trưởng nhóm Quản lý tài xế`, `Trưởng bộ phận Chăm sóc khách hàng`, `CISO`) là người ký phê duyệt lệnh xóa sau khi **Pháp chế xác nhận không có lệnh giữ pháp lý hiệu lực**; `Data Engineering / IT` (custodian) chỉ thực thi kỹ thuật. Bằng chứng xóa (gồm `ma_lo`, `tap_du_lieu`, `so_dong`, `ngay_thuc_hien`, `chu_ky_duyet_owner`, `xac_nhan_phap_che`, `hash_nhat_ky`) được lưu tại **nhật ký kiểm toán bất biến (immutable audit log)** của hệ thống quản trị lưu trữ và thư mục biên bản tuân thủ do Văn phòng Governance & Pháp chế đồng quản lý.

**Kết luận:** Đã ghép hoàn chỉnh toàn bộ 4 chặng của Lab 5 từ 3 thành viên: Chặng 1 & Chặng 2 (Member B — `@thbao4545`: `ngay-05/nhan-dien.json` đạt `F1 = 1,00` trên tập dev và `ngay-05/chinh-sach-che.json`), Chặng 3 (Member A — `@Jay-Gabriel`: `ngay-05/phan-loai-truong.csv` và `ngay-05/ma-tran-truy-cap.csv` khớp `10/10` yêu cầu `Y01..Y10`) và Chặng 4 (Member C — `@double-n-021`: lịch lưu giữ 10 tập dữ liệu tại `ngay-05/lich-luu-giu.csv` khớp quy định `NĐ 174/2016/NĐ-CP`, `NĐ 158/2024/NĐ-CP`, `TT 71/2024/TT-BCA`, `NĐ 53/2022/NĐ-CP`, `NĐ 356/2025/NĐ-CP`, `Luật 19/2023/QH15` cùng 3 lệnh giữ pháp lý hiệu lực và 1 lệnh hết hiệu lực `2025-06-30`).
