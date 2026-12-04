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

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
