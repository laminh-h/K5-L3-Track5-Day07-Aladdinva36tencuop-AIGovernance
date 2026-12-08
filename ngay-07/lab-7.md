# Lab 7: ghi chép của nhóm

**Nhóm:** Aladdinva36tencuop   **Thành viên có mặt:** laminh-h, nghongsan, Thuydesign, dihnhuonq130104

## Ba câu hỏi
1. Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt? Nguồn cần cân nhắc kỹ là S1B_APP. Nguồn này có ô đồng ý riêng cho huấn luyện bằng hồ sơ đã ẩn tên, nhưng vẫn có 23 hồ sơ phản đối. Nhóm chốt dùng có điều kiện, lọc 23 hồ sơ đó và giữ lại 977 hồ sơ.
2. Số liệu nào trong ket-qua/so-lieu-datasheet.md làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào? Chênh lệch dữ liệu thiếu ở cột số năm kinh nghiệm là 25% ở nữ và 3% ở nam. Trạng thái thiếu có V = 0,30 với giới tính, nên nhóm tạm bỏ cột nam_kinh_nghiem khỏi tập huấn luyện.
3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời. Không. Tên đệm tách từ ho_ten có Cramér’s V = 1,00 với giới tính. Nếu dùng tên đệm làm đầu vào, mô hình vẫn có thể học tín hiệu về giới dù đã bỏ cột gioi_tinh. Nhóm bỏ ho_ten và giữ gioi_tinh riêng để kiểm định.
4. Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được? DriverFast có mức THAP theo cách phân loại trong bài lab và mức tác động nội bộ CAO. Mục cần đọc kỹ là VI.5 của Danh mục QĐ 33/2026. Theo handout, phạm vi chấm điểm hồ sơ ở mục này áp dụng cho quản lý nhà nước và dịch vụ công thuộc Bộ Xây dựng. DriverFast hỗ trợ xét tuyển tài xế tại CaseCo. (Nguồn: handout Lab 7.) Với sự cố S4 (xe tự lái Uber), nhóm giữ mức CAO theo mục VI.1 của Phụ lục QĐ 33/2026: hệ thống trực tiếp điều khiển phương tiện và có thể ảnh hưởng đến an toàn tính mạng; báo cáo NTSB xác nhận hệ thống tự lái đang điều khiển xe lúc va chạm. (Nguồn: thuvienphapluat.vn.)

## Câu hỏi nhóm mang sang Ngày 8
- DriverFast không thuộc Danh mục QĐ 33/2026 nên theo luật là THAP, dù tác động lên ứng viên là CAO. Nếu muốn đề xuất bổ sung tuyển dụng vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần bằng chứng gì? Nhân viên tuyển dụng có giám sát thực chất (Điều 8 khoản 2 điểm b) không? Nhóm bổ sung: Nhóm cần thu thập bằng chứng gì về tỷ lệ từ chối theo nhóm, khiếu nại và các quyết định bị đảo để đánh giá tác động của DriverFast? Nhật ký cần ghi gì để chứng minh nhân viên đã đọc hồ sơ, cân nhắc đề xuất và thực sự có quyền thay đổi quyết định?

## Nguồn gợi ý từ trợ lý AI
- Chu trình 1–3 (`vong-doi.csv`, `su-co.csv`, `yeu-cau-kiem-duoc.csv` Y1–Y4): bản nháp do trợ lý AI Claude (Anthropic) soạn dựa trên mô tả của nhóm ngày 08/12/2026, nhóm đã soát lại trước khi push.
- Lab A: trợ lý AI giải thích tiêu chí chọn nguồn, ý nghĩa tương quan nhãn và Cramér's V, ghi quyết định của nhóm vào CSV, chạy script và đối chiếu số liệu. Quyết định 4 nguồn, 15 cột và nội dung datasheet do nhóm chốt và viết.
- Lab B (`khao-sat-phan-loai.csv`, `capstone/khung-ai/danh-muc-ai.csv`, `risk-register.csv`): bản nháp do trợ lý AI Claude (Anthropic) soạn dựa trên mô tả của nhóm ngày 08/12/2026; nhóm đã soát lại mức luật, owner và điểm rủi ro trước khi push.
- Capstone, mục "Quản trị AI" trong `capstone/van-hanh/charter-v0.md`: bản nháp do trợ lý AI Claude (Anthropic) soạn dựa trên mô tả chi tiết từ dihnhuonq130104 ngày 08/12/2026 từ các file Lab 7 của nhóm; mục "Bảo vệ dữ liệu cá nhân" chép nguyên từ fork Ngày 6.
