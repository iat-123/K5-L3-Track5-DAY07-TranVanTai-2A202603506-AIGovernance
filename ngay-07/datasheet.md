# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** Trần Văn Tài (làm cá nhân)
**Phiên bản tập dữ liệu:** v1, nguồn S1B_APP, 977 hồ sơ, lập ngày 08/12/2026

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? Để huấn luyện DriverFast, rút thời gian duyệt hồ sơ tài xế từ 5 ngày xuống 1 ngày; ban lãnh đạo CaseCo yêu cầu, phòng Tuyển dụng tài xế là bên dùng.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? Mô hình **gợi ý** duyệt hoặc loại hồ sơ ứng viên tài xế; nhân viên tuyển dụng ra quyết định cuối cùng, mọi gợi ý LOẠI đều được người xem lại (như M2).

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ ứng tuyển tài xế. Sau khi lọc còn **977 hồ sơ**, đều từ S1B_APP (1.000 hồ sơ trừ 23 hồ sơ đã phản đối huấn luyện); 900 hồ sơ S1A_APP tạm loại cho tới khi đủ điều kiện pháp lý.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? Nữ (12%) và 50+ (4%, chỉ 40 hồ sơ) dưới 15%. Tỷ số duyệt dưới 0,8 ở tỉnh lân cận (0,66) và 50+ (0,77), dù điểm test gần như ngang nhóm khác, nên chênh lệch không đến từ năng lực đo được. Theo giới, tỷ số 0,88 đạt ngưỡng, nhưng nữ có điểm test cao hơn (75,4 so với 73,2) mà vẫn bị duyệt thấp hơn (48% so với 54%), nên vẫn phải theo dõi. Riêng 50+ có ít hồ sơ nên tỷ số kém chắc chắn, cần thêm dữ liệu.
- Dữ liệu thiếu có dồn vào một nhóm không? Có: `nam_kinh_nghiem` bị trống ở 25% hồ sơ nữ so với 3% hồ sơ nam. Nếu mô hình học được "trống = rủi ro" thì sẽ phạt nữ; bản thân việc ô này bị trống đã là biến đại diện cho giới tính (V = 0,30). Bỏ dòng thiếu thì mất 1/4 hồ sơ nữ, làm nhóm vốn đã ít (12%) còn ít hơn.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? `ho_ten` và `ma_ho_so` nhận diện được người. `ten_dem` (tách từ họ tên) đoán được giới tính hoàn toàn (V = 1,00); `thiet_bi` liên quan nhóm tuổi (V = 0,33); việc `nam_kinh_nghiem` bị trống liên quan giới tính (V = 0,30). `khu_vuc` không phải biến đại diện (V = 0,04) nhưng bản thân nó đã có tỷ số duyệt 0,66.

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? S1A_APP (900) và S1B_APP (1.000): ứng viên tự nộp qua app để xét tuyển; S1A chỉ có điều khoản chung "cải thiện dịch vụ", S1B có ô đồng ý riêng, không bật sẵn, cho huấn luyện mô hình với hồ sơ đã ẩn tên. S2_MOI_GIOI (450): mua từ môi giới, mục đích ban đầu không rõ, không có bằng chứng đồng ý. S3_DOI_TAC (250): chuyển giao khi sáp nhập, mục đích "phục vụ vận hành", không có đồng ý.
- Nguồn nào bị loại, vì sao? S2 bị loại: không có bằng chứng đồng ý và nhãn do môi giới gán gần như không liên quan năng lực (−0,11). S3 bị loại: không có đồng ý cho huấn luyện và nhãn theo tiêu chí của hãng cũ. S1A tạm loại (900 hồ sơ) cho tới khi Pháp chế xác nhận cơ sở pháp lý và xin được đồng ý bổ sung.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán? Nhãn là quyết định duyệt/loại của nhân viên tuyển dụng CaseCo năm 2025–26. Nhãn có liên quan tới năng lực (tương quan với điểm test +0,40) nhưng có thiên lệch theo vùng (tỉnh lân cận 0,66) và tuổi (50+ 0,77). Kiểu thiên lệch còn đổi theo giai đoạn: nhãn S1A thiên lệch theo giới mạnh hơn.
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Lọc bỏ 23 hồ sơ S1B đã phản đối huấn luyện và toàn bộ 900 hồ sơ S1A (tạm thời). Bỏ cột `ho_ten`, `thiet_bi`, `hon_nhan`, `phan_doi_huan_luyen`. Giữ `gioi_tinh`, `tuoi`, `khu_vuc`, `nam` ở mức KIEM_DINH, không đưa vào mô hình. Giữ `ma_ho_so`, `nguon` ở mức KHOA để truy vết và xử lý yêu cầu xóa/phản đối, không đưa vào mô hình. `nam_kinh_nghiem`: không coi ô trống là 0 năm, thêm cờ "không khai"; nếu kiểm định cho thấy tỷ số theo giới < 0,8 do cờ này thì bỏ cờ.

## 5. Mục đích sử dụng
- Được dùng cho việc gì? Huấn luyện và kiểm định DriverFast, phiên bản gợi ý duyệt hồ sơ ứng viên tài xế của CaseCo.
- Không được dùng cho việc gì? (ít nhất 2 điều) (1) Đánh giá, xếp hạng hay sa thải tài xế đang làm việc, vì dữ liệu chỉ có hồ sơ ứng tuyển. (2) Tự động loại ứng viên mà không có người xem lại. (3) Huấn luyện mô hình cho mục đích khác ngoài tuyển dụng, như quảng cáo hay chấm điểm tín dụng, vì ô đồng ý S1B chỉ cho "dùng hồ sơ đã ẩn tên để cải thiện quy trình tuyển dụng, kể cả huấn luyện mô hình". (4) Chia sẻ hoặc bán cho bên ngoài CaseCo.

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? Nhóm Dữ liệu được đọc tập đã ẩn tên để huấn luyện. Các cột KIEM_DINH (giới, tuổi, khu vực, năm) để riêng, chỉ người kiểm định được đọc. Không chia sẻ ra ngoài CaseCo.

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? Owner là Trưởng phòng Tuyển dụng tài xế; Trưởng nhóm Dữ liệu vận hành. Cập nhật mỗi quý; mỗi lần cập nhật hoặc gộp nguồn (ví dụ S1A) phải chạy lại số liệu datasheet.
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? Phản hồi trong 2 ngày làm việc; thực hiện xóa trong 20 ngày, phản đối trong 15 ngày (Nghị định 356/2025 Điều 5): xóa dòng khỏi tập; đánh dấu phiên bản mô hình đã học từ hồ sơ đó; lần huấn luyện lại kế tiếp phải dùng tập đã xóa. Có sổ ghi yêu cầu và ngày xử lý (như K8).

**Kết luận:** DUNG_CO_DIEU_KIEN

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Tập 977 hồ sơ S1B hợp pháp (ô đồng ý riêng, không bật sẵn, đã lọc 23 hồ sơ phản đối) và nhãn có liên quan năng lực (tương quan +0,40 với điểm test). Tuy vậy, ngay trong nhãn, tỷ số duyệt đã dưới 0,8 ở tỉnh lân cận (0,66) và nhóm 50+ (0,77), trong khi điểm test của các nhóm này gần như ngang các nhóm khác. Nếu huấn luyện ngay, mô hình sẽ học lại thiên lệch đó. Vì vậy tập chỉ được dùng để huấn luyện khi đạt Y5 (nhãn sau rà soát ≥ 0,8 theo khu vực và tuổi) và Y6 (cờ "không khai" không kéo tỷ số Nữ/Nam xuống dưới 0,8).
