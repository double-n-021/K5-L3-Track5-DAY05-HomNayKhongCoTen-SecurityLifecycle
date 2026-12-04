# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm …

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1,00 | 0,14 | 0,25 | Không có trên tập dev |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI | 1,00 | 1,00 | 1,00 | Không có trên tập dev; kết quả chưa chứng minh hiệu quả ngoài tập dev |

- Bộ nhận diện khó: họ tên và địa chỉ; hình thức rất đa dạng và tên đường có thể giống tên người.
- Báo nhầm: lần chạy cuối không có báo nhầm trên tập dev; không thể kết luận không có báo nhầm ở dữ liệu khác.
- Nguồn: Codex đề xuất regex, điểm và ngữ cảnh; nhóm cần rà và xác nhận trên tập dev trước khi nộp.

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
- Đề xuất custodian giữ khóa tách biệt người nhận và lưu ngoài repo; nhóm cần xác nhận người giữ khóa. Tổng đài chỉ xem số thật theo quyền, trong ca và có ticket hỗ trợ hợp lệ.
- Chưa đủ cơ sở để dán bản đã che vào AI công cộng: phải rà nội dung còn sót và xác định bản đó thuộc lớp được phép. Token là dữ liệu giả danh, không mặc nhiên ẩn danh.
- Lần xuất hiện tại dùng khóa mẫu của lab; cần dùng khóa riêng ngoài repo và xuất lại trước khi dùng token để nối thực tế. Tập kiểm chưa có nhãn; bộ nhận diện có thể bỏ sót.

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
|---|---:|
| XOA | … |
| AN_DANH | … |
| LUU_TRU_LANH | … |
| GIỮ PHÁP LÝ | … |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: …
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: …
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: …
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: …

**Kết luận:** …
