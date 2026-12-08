# Charter quản trị dữ liệu CaseCo · v0 · Trần Văn Tài (làm cá nhân)

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

### RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C | C | C |  | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I | C | A | C | R |  | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | A | C |  | R | R | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C | C | C |  | R |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

RACI áp dụng cho phạm vi hồ sơ tại phiên họp 01/12/2026. Dòng SMS phản ánh việc hồ sơ hiện đang được Hội đồng trả lại để bổ sung. R ở hai dòng MKT-07 bao gồm việc hoàn thiện hồ sơ, kiểm thử và thực hiện quyết định dừng hoặc chặn xuất dữ liệu; chỉ triển khai sử dụng khi có quyết định cho phép. Hai dòng đầu giả định thay đổi trong phạm vi đã giao cho từng owner; nếu thay đổi tiêu chuẩn chung hoặc phát sinh tranh chấp giữa các owner thì phải xem lại thẩm quyền.

Nguồn: [Lab Hội đồng Ngày 2](https://github.com/iat-123/K5-L3-Track5-DAY02-NhomSoNam-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md).

Ghi nguồn: bảng RACI và phần giải thích trên là bài làm chung của nhóm NhomSoNam, chép nguyên văn từ Charter trong fork nhóm Ngày 5 ([K5-L3-Track5-DAY05-NhomSoNam-SecurityLifecycle](https://github.com/ngocsangnguyen/K5-L3-Track5-DAY05-NhomSoNam-SecurityLifecycle/blob/main/capstone/van-hanh/charter-v0.md)). Từ Ngày 4, Trần Văn Tài làm cá nhân.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu. Steward dữ liệu doanh thu lo việc hằng ngày, từng bảng thì có owner riêng trong catalog.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ python3 -m labkit): đầu buổi 0/11, cuối buổi 11/11, đo ngày 2026-12-02. Mô tả mới là nhóm tự duyệt, chưa qua steward từng khối.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến 2027-03-02, 100% bảng trong pipeline doanh thu và tài xế đủ cả ba, mô tả do steward khối duyệt. Kèm theo: mỗi tháng lấy ngẫu nhiên 5 mô tả kiểm lại với SQL, phải đúng ít nhất 4/5.
- Quy tắc mô tả do AI viết: chỉ được làm bản nháp, gắn nhãn chưa duyệt và không tính vào độ phủ cho tới khi steward duyệt. Không đưa giá trị thật của cột có dữ liệu cá nhân vào prompt. Cột tiền/đơn vị (so_tien, gia_cuoc_vnd) thì steward phải tự xem dữ liệu trước khi duyệt, vì bảng thanh_toan có cả VND lẫn nghìn đồng.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): ai cũng đề xuất được -> steward viết đủ sự kiện, thời gian, nguồn, không tính (Nháp) -> lấy ý kiến các khối dùng trong 5 ngày làm việc (Góp ý) -> người duyệt ký (Đã duyệt, có phiên bản + ngày hiệu lực). Một khối dùng thì trưởng khối ký, nhiều khối dùng thì Chủ tịch hội đồng dữ liệu ký. Đổi định nghĩa thì lên phiên bản, bản cũ chuyển Ngừng dùng và ghi chú lên số liệu cũ.
- Nhịp rà lại catalog và glossary: catalog rà hằng tháng và mỗi lần có SQL mới (chạy lại lineage.py --ghi, bảng mới phải vào catalog trong 5 ngày làm việc). Glossary rà mỗi quý, riêng thuật ngữ trên dashboard ban điều hành rà hằng tháng.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: điền mô tả hàng loạt cho đủ ô (chỉ tính mô tả đã duyệt + kiểm mẫu 4/5); ghi phòng ban hay DE làm owner cho đủ (labkit chặn, steward rà); bỏ bớt bảng khó ra khỏi catalog cho tỷ lệ đẹp (mẫu số lấy từ lineage tự động và danh sách bảng thật, không lấy từ catalog).

## Lineage và chất lượng dữ liệu

- Owner chương trình chất lượng dữ liệu (chức danh): Trưởng khối Vận hành
- CDE trọng yếu và số quy tắc của mỗi CDE (theo `capstone/chat-luong/quy-tac-cde.md`): `chuyen_di.gia_cuoc_vnd` 2 (DQ-R01, DQ-R02); `chuyen_di.trang_thai` 2 (DQ-R03, DQ-R04); `chuyen_di.tai_xe_id` 2 (DQ-R05, DQ-R06); `thanh_toan.so_tien` 1 (DQ-R07); `thanh_toan.don_vi` 1 (DQ-R08); `chuyen_di.kenh` 1 (DQ-R09); `chuyen_di.ghi_nhan_luc` 1 (DQ-R10); `chuyen_di.chuyen_id` 1 (DQ-R11); `chuyen_di.ket_thuc_luc` 1 (DQ-R12)
- Mức sự cố 1/2/3 và SLA khoanh vùng (theo `capstone/chat-luong/sla.csv`): mức 1 = 2 giờ, mức 2 = 24 giờ, mức 3 = 72 giờ
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: DQ-R08 chặn vì sai đơn vị thường dính cả một lô dữ liệu, làm doanh thu lệch cả nghìn lần nên báo cáo không dùng được. DQ-R09 và DQ-R10 chỉ cảnh báo vì tổng tiền vẫn đúng, chỉ lệch cách chia theo kênh hoặc về muộn, sửa sau được; nếu cách ly thì tổng doanh thu lại bị thiếu. Các quy tắc còn lại cách ly vì dòng lỗi tách riêng được, phần còn lại vẫn đúng và dùng được.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: [lineage-cot.md](https://github.com/iat-123/K5-L3-Track5-DAY04-2A202603506-TranVanTai-DataQuality/blob/main/capstone/chat-luong/lineage-cot.md); nguy hiểm nhất là `thanh_toan.so_tien` bị ghi theo nghìn đồng, làm sai `doanh_thu_theo_kenh.doanh_thu_vnd`
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: 14 ngày ([hop-dong-chat-luong.md](https://github.com/iat-123/K5-L3-Track5-DAY04-2A202603506-TranVanTai-DataQuality/blob/main/capstone/chat-luong/hop-dong-chat-luong.md))
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt), ví dụ `so_tien` bị ghi theo nghìn đồng (74000 thành 74):
  - 1: phòng ngừa ở nguồn bằng cách hệ thống thanh toán kiểm tra `so_tien` phải gần bằng `gia_cuoc_vnd` ngay lúc ghi, cộng hợp đồng bắt báo trước 14 ngày khi đổi đơn vị.
  - 10: nếu lỗi vào kho, phải tìm các dòng bị ghi theo nghìn đồng, sửa lại, chạy lại bước 2 và bước 3, rồi xuất lại báo cáo, mất khoảng một ngày công của Data Engineering và Steward.
  - 100: nếu lỗi lọt tới dashboard, Giám đốc Kinh doanh thấy doanh thu kênh tụt mạnh và cắt nhầm ngân sách của kênh đó, Tài chính đối soát và trả tiền đối tác sai, sau đó phải điều chỉnh lại sổ sách.
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): AI chỉ nháp, ngưỡng luôn ghi "đề xuất"; người làm chốt ngưỡng, mức và hành động; owner chỉ lấy từ `owners.md`; mỗi thẻ ghi dòng **Nguồn** nói rõ AI nào nháp, ai chốt. Với sự cố, AI dừng ở chỗ "chưa đủ dữ kiện", và người làm duyệt nguyên nhân gốc trước khi đóng.
- Nhịp rà quy tắc và ngưỡng: rà định kỳ hằng quý, và rà ngay sau mỗi sự cố mức 1 để xem ngưỡng có cần chỉnh không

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

- Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): (a) Đặt xe, ghép tài xế, tính cước: THOA_THUAN (Luật 91/2025, Điều 19.1.d); (b) Gửi tiếp thị: DONG_Y (Luật 91/2025, Điều 9); (c) Lưu hóa đơn, chứng từ: LUAT_KHAC (Luật 91/2025, Điều 19.1.đ và Luật Kế toán 88/2015). Chọn ba hoạt động này vì chúng là ba loại cơ sở khác nhau, và ba ví dụ chuẩn cho từng loại.
- Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): Lấy màn hình B làm chuẩn: ô chưa tích sẵn; mỗi mục đích một ô; ghi lại thời điểm và phiên bản nội dung mỗi lần tích; rút ngay tại chỗ đã cho và có hiệu lực trong ngày. Thêm 4 quy tắc cấm: (1) không dùng "tiếp tục sử dụng là đồng ý" (màn hình A); (2) không buộc đồng ý mới được dùng dịch vụ hay nhận cuốc; việc nào cần cho hợp đồng thì dựa vào hợp đồng chứ không ép đồng ý (màn hình C); (3) rút không được khó hơn lúc cho, không bắt gửi email hay chờ ngày làm việc (màn hình D); (4) thông tin chính (dữ liệu nào, mục đích, ai nhận, ra nước ngoài hay không, lưu bao lâu) phải hiện ngay trên màn hình, không giấu sau link.
- Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: [ngay-06/ban-do-muc-dich.csv](https://github.com/iat-123/K5-L3-Track5-DAY06-TranVanTai-2A202603506-PrivacyLaw/blob/main/ngay-06/ban-do-muc-dich.csv). Kênh nhận: app, email, tổng đài. Xác minh: yêu cầu gửi qua app thì đăng nhập là đủ; qua email hoặc tổng đài thì gửi OTP về SĐT đã đăng ký; không đòi thêm ảnh CCCD vì như vậy là thu thêm dữ liệu. Owner: DPO điều phối và chịu hạn; Trưởng CSKH chịu trách nhiệm nhận yêu cầu ở kênh tổng đài. Thời hạn (NĐ 356 Điều 5): phản hồi trong 2 ngày làm việc; thực hiện rút đồng ý, hạn chế, phản đối 15 ngày (20 nếu có bên ngoài); xem, sửa, cung cấp 10 ngày (15); xóa 20 ngày (30). Quy tắc: (1) mọi yêu cầu được tự động xác nhận đã nhận; hạn tính từ ngày nhận ở bất kỳ kênh nào; phản hồi trong 2 ngày làm việc (Y02, Y05 trễ, Y06 chưa phản hồi); (2) yêu cầu được chuyển tới mọi hệ thống theo bản đồ mục đích, nên thêm hệ thống mới thì phải cập nhật bản đồ trước; (3) chỉ được áp hạn dài hơn khi có bên xử lý hợp pháp phải cùng làm; bản sao trái phép không được dùng để kéo dài hạn mà phải xử lý như một sự cố; (4) dữ liệu luật buộc giữ (hóa đơn) thì hạn chế truy cập, báo rõ cho khách, hết hạn thì xóa.
- Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: Dữ liệu khách: sao_luu sang Singapore – chưa có hồ sơ, đang chạy nên có thể đã quá hạn 60 ngày, DPO lập và nộp ngay; danh_sach_quang_cao sang nền tảng quảng cáo – chưa có hồ sơ, tạm dừng tải tệp cho tới khi có hồ sơ và xác nhận khách đã đồng ý tiếp thị. Dữ liệu tài xế: app → FaceCheck (ảnh mặt) và kho → FaceCheck (CCCD, chỉ một lần lúc đăng ký) – đang lập, phải xong trước khi triển khai; kho → sao lưu Singapore – đang lập; SDK – chặn, không lập hồ sơ vì không có cơ sở; FaceCheck cải thiện mô hình – chặn qua hợp đồng, không lập hồ sơ.
- DPIA đã làm, kết luận, rủi ro còn lại và người ký: [ngay-06/dpia.md](https://github.com/iat-123/K5-L3-Track5-DAY06-TranVanTai-2A202603506-PrivacyLaw/blob/main/ngay-06/dpia.md) – FaceCheck và SafeScore: CHAP_NHAN_CO_DIEU_KIEN, rủi ro còn lại cao nhất 3 (R1, R5, R6), người ký Trưởng vận hành tài xế, DPO CaseCo; [capstone/dpia-nhap.md](https://github.com/iat-123/K5-L3-Track5-DAY06-TranVanTai-2A202603506-PrivacyLaw/blob/main/capstone/dpia-nhap.md) – Gợi ý điểm đến: CHAP_NHAN_CO_DIEU_KIEN, người ký Giám đốc sản phẩm, DPO CaseCo soát. Quy tắc chung: tính năng nào dùng dữ liệu sinh trắc học, dùng AI hoặc thuật toán để ra quyết định ảnh hưởng tới quyền lợi người dùng hay tài xế, theo dõi vị trí liên tục, hoặc chuyển dữ liệu ra nước ngoài thì bắt buộc làm DPIA và được DPO ký trước khi triển khai; DPIA được làm lại khi tính năng thay đổi mục đích, dữ liệu hoặc bên nhận.
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): [ngay-06/khai-quat.json](https://github.com/iat-123/K5-L3-Track5-DAY06-TranVanTai-2A202603506-PrivacyLaw/blob/main/ngay-06/khai-quat.json) – k ≥ 5, l ≥ 2; không công bố ô nào có ít hơn 10 chuyến; cột điểm đến nhạy cảm (cơ sở y tế, tôn giáo, pháp lý, nơi ở riêng) không được công bố ở mức từng chuyến, chỉ công bố dạng đếm tổng hợp đã đủ ngưỡng. Ghi chú: l ≥ 2 vẫn còn yếu (Chu trình 3 cho thấy vẫn đoán đúng tới khoảng 67%), dữ liệu sức khỏe nên dùng tiêu chí chặt hơn.
- Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: DPO CaseCo (dpo@caseco.vn) là nhân sự bảo vệ dữ liệu và là đầu mối nhận báo cáo sự cố. Nhân viên phát hiện sự cố phải báo DPO ngay, không chờ xác minh xong. Bên xử lý (FaceCheck, nhà cung cấp đám mây, nhà mạng gửi SMS) phải báo CaseCo theo thời hạn ghi trong hợp đồng. DPO quyết định thông báo và theo dõi hạn 72 giờ (NĐ 356 Điều 29). Câu hỏi còn chờ Pháp chế: 72 giờ là hạn báo A05, báo người bị ảnh hưởng hay cả hai; dùng mẫu thông báo nào; hồ sơ sự cố lưu bao lâu; bên xử lý phải báo CaseCo trong bao lâu.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

- Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: danh mục có 11 hệ thống AI (cộng 4 quy tắc viết tay), 3 hệ thống tác động cao (A05, A08, A10) và 5 công cụ shadow AI ([danh-muc-ai.csv](../khung-ai/danh-muc-ai.csv)). Ưu tiên cả hai hệ thống có điểm rủi ro cao nhất, theo hai nhịp: A12 trợ lý lập trình (shadow, R09 điểm 25) xử lý trong 24 giờ (đổi mật khẩu CSDL, chặn tiện ích), vì sửa nhanh và rẻ mà để lâu thì lộ toàn bộ dữ liệu; A10 DriverFast (R03 điểm 25, R01 điểm 20) tạm dừng ngay rồi mở lại theo lộ trình M1, Y5, Y6, vì sửa lâu hơn nhưng tác động lên người cụ thể ([risk-register.csv](../../ngay-07/risk-register.csv)).
- Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: DINH_HINH: K6 (đồng ý theo mục đích), K7 (DPIA) · DU_LIEU: K1, K2, K4, K5, K6, K8 · XAY_DUNG và KIEM_DINH: K3 (phân loại trường) · TRIEN_KHAI: K4 (ma trận truy cập) · GIAM_SAT: K1, K2, K7, K8 · THU_HOI: K5 (xóa cả mô hình, có bằng chứng). Kiểm soát cũ dồn vào DU_LIEU (6/8); KIEM_DINH và TRIEN_KHAI chỉ được phủ trên giấy, nên cần thêm kiểm soát riêng cho AI ([vong-doi.csv](../../ngay-07/vong-doi.csv)).
- Kiểm soát mới riêng cho AI và giai đoạn của nó: M1 · KIEM_DINH: đo tỷ số duyệt theo nhóm trước mỗi phiên bản, < 0,8 thì không phát hành. M2 · TRIEN_KHAI: mọi gợi ý LOẠI được người xem lại và có quyền đảo; tài xế bị từ chối nhận lý do và kênh khiếu nại. Giám sát trôi dạt · GIAM_SAT: so tỷ lệ duyệt và độ chính xác hằng tháng với lúc phát hành, lệch quá ngưỡng thì tạm dừng (Y3). Chống shadow AI · DINH_HINH: cấm dán dữ liệu cá nhân hoặc bí mật vào công cụ AI chưa duyệt; khảo sát công cụ AI mỗi quý; công cụ mới phải vào danh mục trước khi dùng.
- Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: mọi tập dữ liệu dùng để huấn luyện mô hình ra quyết định về người phải có datasheet đủ 7 mục và dòng kết luận trước khi huấn luyện. Owner nghiệp vụ của hệ thống ký kết luận, Pháp chế duyệt mục Thu thập. Kết luận có điều kiện thì điều kiện phải thành yêu cầu kiểm được. Lập lại khi gộp nguồn mới và rà mỗi quý. Ví dụ: datasheet DriverFast kết luận DUNG_CO_DIEU_KIEN trên 977 hồ sơ, điều kiện Y5, Y6 ([datasheet.md](../../ngay-07/datasheet.md)).
- Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: `gioi_tinh`, `tuoi`, `khu_vuc`, `nam` ở mức KIEM_DINH: không đưa vào mô hình, chỉ người kiểm định được đọc, dùng để đo tỷ số duyệt theo nhóm và theo giai đoạn. `ma_ho_so`, `nguon` giữ ở mức KHOA để truy vết và xử lý yêu cầu xóa/phản đối, không vào mô hình. Bỏ `ho_ten` (tên đệm đoán được giới, V = 1,00), `thiet_bi` (biến đại diện cho tuổi, V = 0,33), `hon_nhan`. Cờ "không khai" của `nam_kinh_nghiem` được giữ có điều kiện (Y6) ([quyet-dinh-thuoc-tinh.csv](../../ngay-07/quyet-dinh-thuoc-tinh.csv)).
- Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): Y1 tỷ số duyệt thấp nhất/cao nhất ≥ 0,8, mỗi phiên bản · Y2 100% thư từ chối có ≥ 2 lý do và kênh khiếu nại, trong 2 ngày làm việc, mỗi quyết định · Y3 tỷ lệ duyệt lệch ≤ 5 điểm % và độ chính xác ≥ 85%, hằng tháng · Y4 100% quyết định LOẠI có người ký, ≥ 95% khiếu nại trả lời trong 7 ngày, hằng tháng. Owner của Y1–Y3 là Trưởng phòng Tuyển dụng tài xế, của Y4 là Giám đốc Vận hành tài xế. Thêm Y5, Y6 là điều kiện từ datasheet ([yeu-cau-kiem-duoc.csv](../../ngay-07/yeu-cau-kiem-duoc.csv)).

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>
