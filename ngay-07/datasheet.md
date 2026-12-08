# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** Aladdinva36tencuop
**Phiên bản tập dữ liệu:** S1B_APP (dùng có điều kiện), 977 hồ sơ sau khi lọc, lập ngày 08/12/2026

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? CaseCo lập tập dữ liệu để huấn luyện và kiểm định DriverFast, phục vụ sàng lọc hồ sơ ứng tuyển tài xế. Hồ sơ lab xác định bộ phận Tuyển dụng tài xế là đơn vị sử dụng, còn người phê duyệt và nguồn kinh phí cần được CaseCo xác nhận.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? DriverFast đề xuất duyệt hoặc từ chối hồ sơ ứng viên tài xế. Nhân viên tuyển dụng có quyền xem lại đề xuất, quyết định cuối cùng và xử lý khiếu nại theo quy trình.

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ ứng tuyển tài xế. Sau khi lọc, tập huấn luyện còn 977 hồ sơ, đều từ S1B_APP.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? Theo giới tính, nam chiếm 88% và nữ chiếm 12%. Theo độ tuổi, dưới 30 chiếm 27%, 30–39 chiếm 43%, 40–49 chiếm 26% và 50+ chiếm 4%. Theo nơi cư trú, nội thành chiếm 44%, ngoại thành 37% và tỉnh lân cận 20%. Hai nhóm dưới 15% là nữ (122 hồ sơ) và 50+ (40 hồ sơ). Các tỷ trọng đã được làm tròn.
- Dữ liệu thiếu có dồn vào một nhóm không? Dữ liệu thiếu tập trung ở cột nam_kinh_nghiem. Cột này trống ở 25% hồ sơ nữ và 3% hồ sơ nam.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? ho_ten có thể nhận diện ứng viên, còn tên đệm tách từ cột này có Cramér’s V = 1,00 với giới tính. Loại thiết bị có V = 0,33 với nhóm tuổi, và trạng thái thiếu của nam_kinh_nghiem có V = 0,30 với giới tính.

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? S1A_APP và S1B_APP đều do ứng viên tự nộp qua app để xét tuyển tài xế. S1A_APP chỉ có điều khoản cải thiện dịch vụ, còn S1B_APP có ô đồng ý riêng, không bật sẵn, nêu rõ huấn luyện bằng hồ sơ đã ẩn tên. S2_MOI_GIOI là dữ liệu mua từ bên môi giới với mục đích thu thập ban đầu không rõ và thiếu bằng chứng đồng ý. S3_DOI_TAC được chuyển giao qua sáp nhập để vận hành đội xe và không có đồng ý cho huấn luyện.
- Nguồn nào bị loại, vì sao? Nhóm loại S1A_APP vì thiếu đồng ý riêng cho huấn luyện. Nhóm loại S2_MOI_GIOI vì thiếu bằng chứng đồng ý và nhãn do bên môi giới tự gán, với tương quan điểm test là −0,11. Nhóm loại S3_DOI_TAC vì dữ liệu được chuyển giao để vận hành và nhãn của hãng cũ dựa trên tiêu chí khác CaseCo.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán? Nhãn ket_qua là quyết định duyệt hoặc từ chối trước đây do nhân viên tuyển dụng CaseCo gán. Tài liệu nguồn chưa mô tả chi tiết tiêu chí của từng người xét. Trên tập 977 hồ sơ, tỷ số duyệt thấp nhất/cao nhất theo nhóm tuổi là 0,77 và theo khu vực là 0,66, nên nhãn lịch sử cần được rà soát trước khi mô hình học theo. Điểm test trung bình của nhóm tỉnh lân cận và nội thành lần lượt là 73,0 và 73,6, trong khi tỷ lệ duyệt là 38% và 57%. Chênh lệch này là dấu hiệu cần rà lại cách gán nhãn lịch sử theo khu vực.
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Nhóm lọc 23 hồ sơ đã phản đối huấn luyện bằng điều kiện phan_doi_huan_luyen=co. Theo bảng quyết định thuộc tính, bảy cột được loại khỏi tập huấn luyện gồm nguon, nam, ho_ten, thiet_bi, loai_xe, nam_kinh_nghiem và phan_doi_huan_luyen. Tuổi, giới tính, khu vực và tình trạng hôn nhân được giữ riêng để kiểm định công bằng.

## 5. Mục đích sử dụng
- Được dùng cho việc gì? Tập dữ liệu được dùng để huấn luyện và kiểm định DriverFast cho mục đích hỗ trợ sàng lọc hồ sơ ứng tuyển tài xế tại CaseCo. Tuổi, giới tính, khu vực và tình trạng hôn nhân được giữ riêng để kiểm định công bằng.
- Không được dùng cho việc gì? (ít nhất 2 điều) Không dùng tập dữ liệu để tự động từ chối ứng viên, tiếp thị hoặc huấn luyện mô hình ngoài mục đích tuyển dụng tài xế tại CaseCo.

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? Theo phương án phân quyền đề xuất, đội phát triển mô hình được truy cập tập huấn luyện đã ẩn tên. Người được giao kiểm định công bằng được truy cập tập kiểm định có tuổi, giới tính, khu vực và tình trạng hôn nhân theo quyền riêng. Nhân viên tuyển dụng xem hồ sơ được phân công và đề xuất tương ứng; tập dữ liệu không chia sẻ ra ngoài CaseCo.

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? Đề xuất Trưởng phòng Tuyển dụng tài xế làm owner của tập dữ liệu. Rà soát và cập nhật trước mỗi phiên bản huấn luyện, đồng thời cập nhật danh sách phản đối hoặc rút đồng ý khi tiếp nhận yêu cầu.
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? Khi có yêu cầu xóa hoặc phản đối, loại hồ sơ khỏi các tập dùng cho huấn luyện và kiểm định theo phạm vi yêu cầu, ghi nhận xử lý và truy vết phiên bản mô hình đã dùng hồ sơ đó. Nếu hồ sơ đã được dùng, owner đánh giá ảnh hưởng và quyết định có cần huấn luyện lại bằng tập đã lọc hay không.

**Kết luận:** DUNG_CO_DIEU_KIEN

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Sau khi loại 23 hồ sơ đã phản đối, tập còn 977 hồ sơ từ S1B_APP. Tỷ số duyệt theo nhóm tuổi (0,77) và khu vực (0,66) đều dưới ngưỡng 0,8, nên cần kiểm định đề xuất của mô hình theo Y1 trước khi triển khai. Trước mỗi lần huấn luyện, thực hiện Y5 để kiểm tra điều kiện sử dụng từng hồ sơ và Y6 để kiểm tra đúng danh sách đặc trưng đã duyệt.
