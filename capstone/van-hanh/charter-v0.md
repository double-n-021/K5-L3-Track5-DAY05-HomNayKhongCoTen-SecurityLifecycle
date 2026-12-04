# Charter quản trị dữ liệu CaseCo · v0 · Nhóm HomNayKhongCoTen

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Chép ba mục đầu từ fork của các ngày trước. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Bảng RACI của CaseCo (nguồn Ngày 2: [raci.md](https://github.com/dihnhuonq130104/K5-L3-Track5-DAY02-TapDoanBaChan-GovernanceCouncil/blob/main/capstone/van-hanh/raci.md)): mỗi quyết định có **đúng một chữ `A`** là chức danh nghiệp vụ; Data Engineering là custodian, không giữ `A`.

- Chú giải: `TGĐ` Tổng giám đốc · `CT HĐ` Chủ tịch Hội đồng dữ liệu · `TK VH` Trưởng khối Vận hành · `TK TC` Trưởng khối Tài chính · `MKT` Trưởng Marketing · `Steward` Steward dữ liệu miền · `DPO` Người phụ trách bảo vệ dữ liệu · `DE` Trưởng Data Engineering (custodian).
- Lưu ý nhất quán từ Ngày 3–5: Trong khối Vận hành, **Trưởng nhóm Quản lý tài xế** trực tiếp làm owner các bảng/trường hồ sơ tài xế; **Trưởng bộ phận Chăm sóc khách hàng** (trực thuộc vận hành/CSKH) làm owner thông tin liên hệ và chat hỗ trợ hành khách.

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | | C | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu | I | A | C | C | C | R | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | | C | A | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác ngoài | I | A | C | | C | C | C | R |
| Mua công cụ catalog 2 tỷ đồng/năm | A | R | I | C | I | C | I | C |
| Chuẩn hoá số điện thoại sai định dạng về E.164 | | | I | | | A | | R |
| Quy tắc ai ở chăm sóc khách hàng được xem chuyến đi, khi nào | | I | A | | | C | C | R |
| Tắt hệ thống giám sát truy cập dữ liệu trong 6 tháng để giảm chi phí | A | R | C | C | | I | C | R |

- Nguyên tắc leo thang chính: Quyết định trong phạm vi 1 miền dữ liệu do `Owner` miền ký (`A`); quyết định liên khối hoặc ảnh hưởng chỉ số báo cáo toàn công ty lên `CT HĐ`; quyết định đánh đổi kiểm soát an ninh/ngân sách lớn trình `TGĐ` ký (`A`).

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Trưởng Văn phòng Governance (Chủ tịch Hội đồng dữ liệu) chịu trách nhiệm chung về khung vận hành catalog; từng bộ dữ liệu trong catalog do một chức danh nghiệp vụ cụ thể làm owner (không giao cho Data Engineering hay IT).
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): `11/11` bộ dữ liệu (`100%`: owner `11/11`, mô tả đã duyệt `11/11`, dữ liệu cá nhân `11/11`), đo ngày `2026-12-02` bằng `python3 -m labkit` trên 11 bộ dữ liệu lõi của pipeline doanh thu và dữ liệu tài xế CaseCo (repo Ngày 3: [K5-L3-Track5-DAY03-NhungAnhChang3ChanPlus-MetadataCatalog](https://github.com/double-n-021/K5-L3-Track5-DAY03-NhungAnhChang3ChanPlus-MetadataCatalog)).
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): Trước ngày `2027-03-02`, đạt độ phủ "đủ cả ba" `>= 90%` cho toàn bộ các bảng Tier-1 phục vụ báo cáo tài chính, vận hành và marketing; kèm chỉ số chất lượng: `>= 95%` bảng qua kiểm tra chọn mẫu hằng tháng khớp đúng schema và đơn vị tiền tệ thực tế, `0` mô tả `[AI, chưa duyệt]` tồn quá 14 ngày và `100%` bộ dữ liệu xuất hiện trong lineage tự động phải có dòng trong catalog.
- Quy tắc mô tả do AI viết: Mọi mô tả bảng/cột hoặc thuật ngữ do AI gợi ý khi chưa có người rà soát phải bắt đầu bằng tiền tố `[AI, chưa duyệt]` và không được tính vào "mô tả đã duyệt" khi đo độ phủ. Steward phải đối chiếu lại SQL và dữ liệu thực tế trước khi bỏ tiền tố (khi bỏ tiền tố, Steward chịu trách nhiệm như tự viết). AI không được tự chọn owner, steward, cột dữ liệu cá nhân hay CDE; không đưa giá trị dữ liệu cá nhân thật vào prompt.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): Steward hoặc đại diện khối nghiệp vụ đề xuất (`Nháp`) → Steward miền kiểm tra đủ 3 thành phần (sự kiện, khoảng thời gian, hệ thống nguồn), phần loại trừ và đối chiếu với SQL (`Chờ duyệt`) → Người duyệt đúng tầng ký ban hành: `Owner của mảng` nếu thuật ngữ chỉ dùng nội bộ 1 khối, hoặc `Chủ tịch Hội đồng dữ liệu` nếu dùng chung nhiều khối (không ghi chung chung là "Hội đồng") → chuyển trạng thái `Đã duyệt` kèm số phiên bản và ngày hiệu lực.
- Nhịp rà lại catalog và glossary: Steward rà soát hằng tháng và ngay khi có thay đổi schema/pipeline (hoặc khi `python3 scripts/lineage.py --ghi` cảnh báo bộ dữ liệu mới chưa có trong catalog); Chủ tịch Hội đồng dữ liệu cùng các Owner nghiệp vụ rà soát và ký xác nhận toàn diện hằng quý.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: Có thể bị làm đẹp bằng cách dùng AI sinh mô tả hàng loạt rồi gỡ `[AI, chưa duyệt]` mà không kiểm chứng thực tế, viết mô tả sáo rỗng, gán đại owner cho đội kỹ thuật, hoặc loại bớt bảng đang thiếu khỏi catalog để giữ tỷ lệ `100%`. Nhóm chặn bằng 4 lớp: (1) chỉ đếm mô tả đã bỏ tag `[AI, chưa duyệt]`; (2) đối chiếu tự động giữa `lineage.py` và catalog để phát hiện bảng bị bỏ sót; (3) kiểm tra chọn mẫu ngẫu nhiên hằng tháng đối chiếu mô tả với SQL/dữ liệu thật; (4) Owner nghiệp vụ ký xác nhận định kỳ hằng quý.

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
- Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: Áp dụng **kết hợp RBAC làm xương sống và ABAC cho điều kiện động** tại [ngay-05/ma-tran-truy-cap.csv](../../ngay-05/ma-tran-truy-cap.csv), tuân thủ nguyên tắc mặc định từ chối (`KHONG`) và đặc quyền tối thiểu. Ví dụ điều kiện ABAC: `tong_dai_vien` truy cập lớp `MAT` (`DAY_DU`) hay `van_hanh_tai_xe` truy cập lớp `HAN_CHE` (`DAY_DU`) bắt buộc thỏa đồng thời hai điều kiện `co_ticket;trong_ca` và đúng `muc_dich_duoc_phep` (`goi_lai_khach`/`tra_cuu_khieu_nai` hoặc `duyet_ho_so_tai_xe`), nếu truy cập `ngoai_ca` hoặc thiếu ticket (như `Y08`, `Y09`) hệ thống tự động từ chối.
- Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: Cấp quyền vào lớp `HAN_CHE` phải có phê duyệt kép của **Owner nghiệp vụ** sở hữu dữ liệu và **DPO** (kèm kiểm tra tách nhiệm vụ để người phê duyệt không tự cấp quyền cho chính mình); quyền được gắn hạn tối đa `90` ngày. Nhịp rà soát quyền (`Access Review`): thực hiện **định kỳ mỗi quý** (ngày 05 đầu quý do Owner nghiệp vụ chủ trì xác nhận) và **tức thì theo sự kiện** trong vòng `24` giờ khi nhân sự chuyển vai trò hoặc nghỉ việc, kèm lưu log và biên bản rà soát.
- Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích:
  - Khi lưu: Mã hóa `AES-256` at-rest cho `MAT` và `HAN_CHE`, tách bucket/KMS riêng cho ảnh eKYC và sinh trắc học (`anh_cccd`, `anh_khuon_mat`), tắt tải xuống file thô và bật DLP trên ổ dùng chung.
  - Khi hiển thị trên màn hình nghiệp vụ: Áp dụng che động (`che:3` hoặc `che:4`) và bảo mật theo dòng (`Row-Level Security`) theo khu vực/ticket; theo [ngay-05/ma-tran-truy-cap.csv](../../ngay-05/ma-tran-truy-cap.csv), `van_hanh_tai_xe` xem `CHE` ở lớp `MAT` (chỉ mở `DAY_DU` ở `HAN_CHE` khi `duyet_ho_so_tai_xe` có ticket trong ca), `marketing` xem `CHE` ở lớp `MAT` và `KHONG` ở `HAN_CHE`, còn `tong_dai_vien` chỉ mở `DAY_DU` lớp `MAT` khi thỏa `co_ticket;trong_ca` và bị từ chối lớp `HAN_CHE`.
  - Khi đưa sang phân tích và thử nghiệm: Môi trường phát triển/kiểm thử bắt buộc chạy **che cố định (Static Masking)** trước khi chép ra khỏi sản phẩm; môi trường khoa học dữ liệu chỉ nhận **`TOKEN` tất định HMAC-SHA256** cho lớp `MAT` và **`TONG_HOP`** cho lớp `HAN_CHE` theo [ngay-05/chinh-sach-che.json](../../ngay-05/chinh-sach-che.json) (với ngưỡng nhóm tối thiểu `>= 10` cá nhân), không cấp giá trị gốc.
- Khóa token và khóa mã hóa do ai giữ, ở đâu: **Giám đốc An ninh thông tin (CISO)** chịu trách nhiệm chính (`Owner` bảo mật khóa) phối hợp với **Trưởng Data Engineering (Custodian)** vận hành hạ tầng lưu giữ khóa `CASECO_KHOA_TOKEN` và khóa mã hóa KMS trong **Kho bí mật (Secret Manager / HSM)** tách biệt hoàn toàn khỏi mã nguồn, khỏi tệp cấu hình repo và khỏi quyền truy cập của người nhận dữ liệu (nhà khoa học dữ liệu, marketing, tổng đài viên không bao giờ được cấp quyền đọc khóa).
- Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: Lịch lưu giữ cho `10` tập dữ liệu được quy định đầy đủ tại [ngay-05/lich-luu-giu.csv](../../ngay-05/lich-luu-giu.csv) (tôn trọng sàn `120` tháng cho `chung_tu_thanh_toan` theo **NĐ 174/2016/NĐ-CP Điều 13**, `36` tháng cho `chuyen_di` theo **NĐ 158/2024/NĐ-CP điểm c khoản 2 Điều 18**, `36` tháng cho `du_lieu_gsht` và `12` tháng cho `hinh_anh_lai_xe` theo **TT 71/2024/TT-BCA Điều 6**, `24` tháng cho `log_dang_nhap` theo **NĐ 53/2022/NĐ-CP Điều 27**). **Owner nghiệp vụ** của tập dữ liệu là người ký lệnh xóa sau khi **Pháp chế** xác nhận hết giữ pháp lý; Custodian thực thi xóa an toàn (hoặc ẩn danh) và lưu **biên bản xóa kèm mã lô, số dòng, ngày xóa, hash nhật ký** vào kho audit log bất biến. **Trưởng ban Pháp chế** (hoặc `Kế toán trưởng` phối hợp Pháp chế với thanh tra thuế) là người có thẩm quyền đặt và gỡ lệnh giữ pháp lý (Legal Hold) trong `du-lieu/giu_phap_ly.csv`.
- Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: Với `anh_cccd_tai_xe` và `anh_khuon_mat_tai_xe`, CaseCo có được chuyển mốc tính thời hạn lưu giữ từ `cuoi_nam_tao` sang mốc kể từ ngày tài xế chấm dứt hợp đồng (đồng thời xóa `anh_khuon_mat_tai_xe` ngay khi tài xế ngừng hoạt động thay vì giữ `12` tháng) để đáp ứng nguyên tắc giới hạn lưu trữ của **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** và **Luật 19/2023/QH15** hay không; đồng thời xác nhận bổ sung thời hạn tối thiểu đối với dữ liệu tọa độ `diem_gps_tho` thu từ app tài xế?

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
