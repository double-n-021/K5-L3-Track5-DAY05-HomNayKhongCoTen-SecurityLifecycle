# Charter quản trị dữ liệu CaseCo · v0 · Nhóm HomNayKhongCoTen

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Chép ba mục đầu từ fork của các ngày trước. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

- Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI):
  - `CONG_KHAI`: Lưu kho chuẩn; truyền qua HTTPS/TLS; chia sẻ tự do theo bảng giá công bố; được phép dùng với công cụ AI công cộng.
  - `NOI_BO`: Lưu trên hạ tầng nội bộ yêu cầu xác thực SSO; truyền qua kênh nội bộ mã hóa; chỉ chia sẻ trong nhân sự CaseCo; được dán vào trợ lý AI doanh nghiệp đã ký cam kết không huấn luyện lại, không đưa bảng tổng hợp tài chính chưa công bố lên AI công cộng.
  - `MAT`: Lưu tại vùng phân quyền riêng có ghi nhật ký truy cập (Access Log); truyền qua kết nối mã hóa TLS kèm kiểm soát đầu cuối; chia sẻ bằng view có hạn hoặc bản đã che/token hóa theo [ngay-05/chinh-sach-che.json](../../ngay-05/chinh-sach-che.json); cấm dán giá trị gốc vào trợ lý AI công cộng, chỉ dán bản đã che nếu dữ liệu sau che hạ xuống mức được phép.
  - `HAN_CHE`: Lưu tại vùng cách ly có mã hóa theo khóa riêng, bật DLP và tách môi trường thử nghiệm bằng che cố định trước khi sao chép; truyền có xác thực đa lớp và ghi nhật ký từng lượt truy xuất; tuyệt đối không gửi file thô ra ngoài; cấm tuyệt đối dán giá trị gốc hoặc bản `token` còn liên kết định danh vào trợ lý AI công cộng.
- Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): Hai trục được ghi thành hai cột tách biệt trong [ngay-05/phan-loai-truong.csv](../../ngay-05/phan-loai-truong.csv). Nhóm không phải dữ liệu cá nhân (`khong`) xếp `CONG_KHAI` hoặc `NOI_BO` tùy mức mật kinh doanh; dữ liệu cá nhân cơ bản (**Nghị định 356/2025/NĐ-CP, Điều 3** hướng dẫn **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15**) tối thiểu ở lớp `MAT`; toàn bộ dữ liệu cá nhân nhạy cảm (**Nghị định 356/2025/NĐ-CP, Điều 4 khoản 1**, gồm tọa độ định vị điểm `h`, ảnh căn cước điểm `i`, ảnh khuôn mặt/sinh trắc điểm `đ`, sức khỏe điểm `a`, tài khoản ngân hàng) bắt buộc xếp lớp `HAN_CHE` và áp dụng quy chế riêng theo **khoản 2 Điều 4 Nghị định 356/2025/NĐ-CP**. Với **Luật Dữ liệu 60/2024/QH15**, hiện chưa ghi nhận tập dữ liệu cốt lõi; các tập dữ liệu lớn của khách hàng/tài xế được rà soát tiêu chí dữ liệu quan trọng để xin ý kiến Pháp chế bổ sung cột pháp lý chuyên ngành.
- Ai duyệt phân loại một trường mới, và trong bao lâu: **Owner nghiệp vụ** của miền dữ liệu (ví dụ `Trưởng khối Vận hành`, `Trưởng khối Tài chính`, `Trưởng nhóm Quản lý tài xế`, `Trưởng bộ phận Chăm sóc khách hàng`) phối hợp **Steward dữ liệu** đề xuất và phê duyệt phân loại trong tối đa **03 ngày làm việc** kể từ khi mở ticket tạo trường; riêng trường có yếu tố dữ liệu cá nhân hoặc vùng xám pháp lý phải có **DPO (Nhân sự bảo vệ dữ liệu cá nhân)** ký đồng thuận trước khi đưa vào vận hành.
- Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: Áp dụng **kết hợp RBAC làm xương sống và ABAC cho điều kiện động** tại [ngay-05/ma-tran-truy-cap.csv](../../ngay-05/ma-tran-truy-cap.csv), tuân thủ nguyên tắc mặc định từ chối (`KHONG`) và đặc quyền tối thiểu. Ví dụ điều kiện ABAC: vai trò `tong_dai_vien` hoặc `van_hanh_tai_xe` khi truy cập dữ liệu lớp `MAT` / `HAN_CHE` bắt buộc thỏa đồng thời `co_ticket` (khách hàng/tài xế có phiếu hỗ trợ đang mở) và `trong_ca` (truy cập trong ca làm việc được phân công) kèm đúng `muc_dich_duoc_phep`, nếu thiếu bất kỳ điều kiện nào hệ thống tự động từ chối.
- Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: Cấp quyền vào lớp `HAN_CHE` phải có phê duyệt kép của **Owner nghiệp vụ** sở hữu dữ liệu và **DPO** (kèm kiểm tra tách nhiệm vụ để người phê duyệt không tự cấp quyền cho chính mình); quyền được gắn hạn tối đa `90` ngày. Nhịp rà soát quyền (`Access Review`): thực hiện **định kỳ mỗi quý** (ngày 05 đầu quý do Owner nghiệp vụ chủ trì xác nhận) và **tức thì theo sự kiện** trong vòng `24` giờ khi nhân sự chuyển vai trò hoặc nghỉ việc, kèm lưu log và biên bản rà soát.
- Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích:
  - Khi lưu: Mã hóa `AES-256` at-rest cho `MAT` và `HAN_CHE`, tách bucket/KMS riêng cho ảnh eKYC và sinh trắc học (`anh_cccd`, `anh_khuon_mat`), tắt tải xuống file thô và bật DLP trên ổ dùng chung.
  - Khi hiển thị trên màn hình nghiệp vụ: Áp dụng che động (`che:3` hoặc `che:4`) theo cột và bảo mật theo dòng (`Row-Level Security`) theo khu vực/ticket đang xử lý; `tong_dai_vien` chỉ thấy 3 ký tự cuối để đối chiếu và chỉ xem giá trị gốc khi có ticket hợp lệ.
  - Khi đưa sang phân tích và thử nghiệm: Môi trường phát triển/kiểm thử bắt buộc chạy **che cố định (Static Masking)** trước khi chép ra khỏi sản phẩm; môi trường khoa học dữ liệu thay các trường định danh nối bảng (`SDT`, `CCCD`, `STK`) bằng **token tất định HMAC-SHA256** theo [ngay-05/chinh-sach-che.json](../../ngay-05/chinh-sach-che.json), còn nhóm `marketing` chỉ nhận số liệu `TONG_HOP` có ngưỡng nhóm tối thiểu (`>= 10` cá nhân) và xóa/thay nhãn toàn bộ PII không cần nối bảng (`EMAIL`, `BIEN_SO`, `THE`, `HO_TEN`).
- Khóa token và khóa mã hóa do ai giữ, ở đâu: **Giám đốc An ninh thông tin (CISO)** chịu trách nhiệm chính (`Owner` bảo mật khóa) phối hợp với **Trưởng Data Engineering (Custodian)** vận hành hạ tầng lưu giữ khóa `CASECO_KHOA_TOKEN` và khóa mã hóa KMS trong **Kho bí mật (Secret Manager / HSM)** tách biệt hoàn toàn khỏi mã nguồn, khỏi tệp cấu hình repo và khỏi quyền truy cập của người nhận dữ liệu (nhà khoa học dữ liệu, marketing, tổng đài viên không bao giờ được cấp quyền đọc khóa).
- Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: Lịch lưu giữ cho `10` tập dữ liệu được quy định đầy đủ tại [ngay-05/lich-luu-giu.csv](../../ngay-05/lich-luu-giu.csv) (tôn trọng sàn `120` tháng cho `chung_tu_thanh_toan` theo **NĐ 174/2016/NĐ-CP Điều 13**, `36` tháng cho `chuyen_di` theo **NĐ 158/2024/NĐ-CP điểm c khoản 2 Điều 18**, `36` tháng cho `du_lieu_gsht` và `12` tháng cho `hinh_anh_lai_xe` theo **TT 71/2024/TT-BCA Điều 6**, `24` tháng cho `log_dang_nhap` theo **NĐ 53/2022/NĐ-CP Điều 27**). **Owner nghiệp vụ** của tập dữ liệu là người ký lệnh xóa sau khi **Pháp chế** xác nhận hết giữ pháp lý; Custodian thực thi xóa an toàn (hoặc ẩn danh) và lưu **biên bản xóa kèm mã lô, số dòng, ngày xóa, hash nhật ký** vào kho audit log bất biến. **Trưởng ban Pháp chế** (hoặc `Kế toán trưởng` phối hợp Pháp chế với thanh tra thuế) là người có thẩm quyền đặt và gỡ lệnh giữ pháp lý (Legal Hold) trong `du-lieu/giu_phap_ly.csv`.
- Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: Với `anh_cccd_tai_xe` và `anh_khuon_mat_tai_xe`, CaseCo có được chuyển mốc tính thời hạn lưu giữ từ `cuoi_nam_tao` sang mốc kể từ ngày tài xế chấm dứt hợp đồng (đồng thời xóa `anh_khuon_mat_tai_xe` ngay khi tài xế ngừng hoạt động thay vì giữ `12` tháng) để đáp ứng nguyên tắc giới hạn lưu trữ của **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** và **Luật 19/2023/QH15** hay không; đồng thời xác nhận bổ sung thời hạn tối thiểu đối với dữ liệu tọa độ `diem_gps_tho` thu từ app tài xế?

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
