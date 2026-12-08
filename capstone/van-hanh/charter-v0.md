# Charter quản trị dữ liệu CaseCo · v0 · Nhóm Aladdinva36tencuop

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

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

- Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19):
  - Cung cấp dịch vụ vận chuyển: `THOA_THUAN` (Điều 19) – xử lý dữ liệu cần thiết để thực hiện chuyến đi mà khách hàng đã đặt.
  - Quảng cáo, tiếp thị: `DONG_Y` (Điều 9) – cần sự đồng ý tự nguyện, rõ ràng và riêng cho mục đích quảng cáo.
  - Xác minh danh tính và đánh giá an toàn tài xế (FaceCheck, SafeScore): `KHONG_CO` theo DPIA Lab 6 (`ngay-06/muc-dich.csv`, P1–P2) – không dùng được `DONG_Y` vì màn hình C khiến tài xế mất cơ hội nhận chuyến nếu từ chối, nên đồng ý không tự nguyện; chưa xác định được căn cứ khác. Đã gửi Pháp chế hỏi thỏa thuận với tài xế có quy định riêng về xác minh danh tính không; chưa có căn cứ thì chưa triển khai.
- Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): CaseCo thiết kế màn hình xin đồng ý theo mẫu B: lựa chọn đồng ý được để trống mặc định, không bắt buộc khách hàng phải đồng ý để tiếp tục sử dụng dịch vụ. Mỗi mục đích xử lý có lựa chọn riêng, nêu rõ loại dữ liệu, mục đích sử dụng, đơn vị xử lý và quyền của khách hàng. Khi khách hàng chủ động tích chọn, hệ thống lưu mã khách hàng, mục đích đồng ý, nội dung và phiên bản thông báo, thời điểm đồng ý và trạng thái lựa chọn. Khách hàng có thể rút lại đồng ý ngay trong ứng dụng bằng thao tác dễ tìm, tương đương với thao tác đồng ý. Khi nhận yêu cầu rút, CaseCo cập nhật trạng thái, ngừng xử lý dữ liệu cho mục đích tương ứng và ghi nhận thời điểm thực hiện (Luật 91/2025, Điều 9; Điều 10 về rút lại sự đồng ý).
- Quy trình yêu cầu của chủ thể: kênh nhận là app, email và tổng đài, mọi yêu cầu ghi vào một sổ yêu cầu chung; xác minh bằng mã OTP gửi về số điện thoại đã đăng ký hoặc đăng nhập app; owner chịu hạn là Trưởng bộ phận Chăm sóc khách hàng. Thời hạn (Nghị định 356, Điều 5): phản hồi trong 2 ngày làm việc; thực hiện trong 10 ngày với xem, sửa, cung cấp (15 ngày nếu có bên ngoài cùng làm), 15 ngày với rút đồng ý, phản đối, hạn chế (20 ngày), 20 ngày với xóa (30 ngày). Danh sách hệ thống phải xử lý theo mục đích ở `ngay-06/ban-do-muc-dich.csv`, gồm cả `sao_luu` và `file_excel_doi_tac`. Bài học từ 8 yêu cầu: Y02 phản hồi trễ 3 ngày, Y05 trễ 1 ngày, Y06 chưa phản hồi quá hạn.
- Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: (1) `sao_luu` cơ sở dữ liệu khách sang đám mây Singapore; (2) `danh_sach_quang_cao` tải lên nền tảng quảng cáo nước ngoài; (3) ảnh mặt và ảnh căn cước tài xế tới API FaceCheck Singapore; (4) sao lưu kho tài xế sang Singapore; (5) SDK phân tích trong app tài xế, chưa rõ nơi lưu. Tình trạng: chưa chặng nào có hồ sơ đánh giá tác động chuyển dữ liệu ra nước ngoài (Mẫu số 09, Nghị định 356 Điều 18; nộp A05 trong 60 ngày kể từ lần chuyển đầu, Luật 91 Điều 20). Chặng (1) và (2) đang chạy nên ưu tiên lập trước; (3)–(5) gắn với FaceCheck/SafeScore đang dừng.
- DPIA đã làm, kết luận, rủi ro còn lại và người ký: FaceCheck và SafeScore (`ngay-06/dpia.md`): kết luận DUNG vì P1–P6 chưa có cơ sở pháp lý; rủi ro còn lại cao nhất 4 sau biện pháp (khóa tài khoản tự động, điểm an toàn hạ ưu tiên xếp chuyến); ký: Giám đốc vận hành tài xế, Nhân sự bảo vệ dữ liệu cá nhân, 07/12/2026. Tệp đối tượng quảng cáo (`capstone/dpia-nhap.md`, bản nháp): chấp nhận có điều kiện, rủi ro còn lại 3; ký: Giám đốc Marketing.
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): bảng công bố phải đạt k ≥ 5 và l ≥ 2 với cột nhạy cảm (điểm đến), bỏ không quá 5% số dòng (tập 300 chuyến đạt k = 5, l = 2, bỏ 2%, quy tắc ở `ngay-06/khai-quat.json`); bảng 12 dòng trên slide đạt k = 3 nhưng l = 1 nên không được công bố. Số liệu gộp (như số chuyến theo quận để điều phối) không hiển thị ô dưới 5 người. Email chia sẻ cho nền tảng quảng cáo chỉ được băm, và vẫn coi là dữ liệu cá nhân.
- Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: Nhân sự bảo vệ dữ liệu cá nhân của CaseCo (chức danh, báo cáo trực tiếp Ban điều hành) nhận mọi báo cáo vi phạm từ nhân viên và từ bên xử lý (FaceCheck, nhà mạng, nhà cung cấp đám mây phải báo ngay khi phát hiện theo hợp đồng); trong 72 giờ kể từ khi phát hiện thông báo A05 và người bị ảnh hưởng (Nghị định 356, Điều 28–29), lập và lưu hồ sơ vi phạm. File Excel gửi đối tác bảo hiểm tháng 9/2026 được ghi nhận là vi phạm đầu tiên cần xử lý.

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

- Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: danh mục có 15 dòng, gồm 11 hệ thống AI (trong đó 4 công cụ shadow A12–A15 tìm ra từ khảo sát) và 4 quy tắc viết tay (A02, A04, A07, A09). 4 hệ thống AI có tác động CAO: A05 phát hiện gian lận, A08 SafeScore, A10 DriverFast, A11 FaceCheck (đang dừng theo DPIA Ngày 6). Theo Luật 134 và NĐ 142: CAO 0, TRUNG_BINH 2 (A06, A13), THAP 9, vì không hệ thống nào thuộc mục của Danh mục QĐ 33/2026. Ưu tiên trước: quy tắc A07 loại hồ sơ trên 60 tuổi (điểm rủi ro 25, cao nhất sổ rủi ro, tắt ngay), A10 DriverFast (tỷ số tỷ lệ duyệt theo khu vực 0,66 và nhóm tuổi 0,77 trên 977 hồ sơ), rồi hai công cụ shadow A12, A13 (điểm 20, đang làm lộ khóa truy cập và số điện thoại khách); FaceCheck A11 giữ trạng thái dừng cho tới khi có cơ sở pháp lý (điểm 15). Nguồn: `capstone/khung-ai/danh-muc-ai.csv`, `ngay-07/risk-register.csv`.
- Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: K1 catalog và lineage ở DU_LIEU, XAY_DUNG; K2 quy tắc chất lượng ở DU_LIEU; K3 phân loại trường ở DU_LIEU, XAY_DUNG; K4 ma trận truy cập ở DU_LIEU; K5 lưu giữ và tiêu hủy ở DU_LIEU, THU_HOI; K6 cơ sở pháp lý và đồng ý ở DINH_HINH, DU_LIEU; K7 DPIA ở DINH_HINH; K8 yêu cầu của chủ thể ở DU_LIEU, XAY_DUNG. Các kiểm soát cũ dồn ở đầu vòng đời; KIEM_DINH, TRIEN_KHAI và GIAM_SAT chưa có kiểm soát nào. Nguồn: `ngay-07/vong-doi.csv`.
- Kiểm soát mới riêng cho AI và giai đoạn của nó: M1 kiểm định độ chính xác và tỷ lệ duyệt theo giới, nhóm tuổi, khu vực trên tập kiểm định giữ riêng trước mỗi phiên bản, đo lại hằng tháng khi chạy thật (KIEM_DINH, GIAM_SAT); M2 người xét duyệt xem lại mọi đề xuất từ chối, có quyền đảo quyết định, ứng viên có kênh khiếu nại (TRIEN_KHAI).
- Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: không tập dữ liệu nào được đưa vào huấn luyện khi chưa có datasheet 7 mục (Gebru và cộng sự, 2021) với kết luận DUNG_DUOC hoặc DUNG_CO_DIEU_KIEN, và mọi điều kiện đã viết thành yêu cầu kiểm được. Owner nghiệp vụ của tập dữ liệu duyệt datasheet; Nhân sự bảo vệ dữ liệu cá nhân cùng ký khi tập có dữ liệu cá nhân. Datasheet DriverFast do Trưởng phòng Tuyển dụng tài xế duyệt: DUNG_CO_DIEU_KIEN, chỉ giữ S1B_APP, lọc 23 hồ sơ đã phản đối, còn 977 hồ sơ, điều kiện Y5 và Y6. Nguồn: `ngay-07/datasheet.md`.
- Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: tuoi, gioi_tinh, khu_vuc và hon_nhan ở KIEM_DINH, chỉ dùng để đo tỷ lệ duyệt theo nhóm. ho_ten bị bỏ vì tên đệm có Cramér's V = 1,00 với giới tính; thiet_bi bị bỏ vì V = 0,33 với nhóm tuổi. Mô hình chỉ dùng 2 đặc trưng so_vi_pham và diem_bai_test. Nguồn: `ngay-07/quyet-dinh-thuoc-tinh.csv`.
- Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): Y1 (quyền con người): tỷ số tỷ lệ duyệt nhóm thấp nhất / cao nhất ≥ 0,8 theo giới, tuổi, khu vực; Trưởng phòng Tuyển dụng tài xế; mỗi phiên bản. Y2 (minh bạch): 100% thư từ chối có lý do chính và cách khiếu nại, gửi trong 2 ngày làm việc; Trưởng phòng Tuyển dụng tài xế; mỗi quyết định. Y3 (an toàn): PSI của điểm mô hình so với tập kiểm định < 0,2, vượt thì chuyển sang xét thủ công; Trưởng phòng Tuyển dụng tài xế; hằng tháng. Y4 (trách nhiệm): 100% quyết định từ chối có người xét duyệt ký xác nhận, khiếu nại trả lời trong 5 ngày làm việc; Giám đốc Vận hành tài xế; hằng tháng. Thêm Y5 (0 hồ sơ thiếu đồng ý hoặc đã phản đối) và Y6 (0 cột ngoài danh sách đặc trưng đã duyệt) từ datasheet. Nguồn: `ngay-07/yeu-cau-kiem-duoc.csv`.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>
