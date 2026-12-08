# TEAM · Track 5 · Day 07

- **Tên nhóm**: Aladdinva36tencuop
- **Lớp**: K5 · L3 · Track 5
- **Nhóm đọc chéo datasheet của chúng tôi**: TuHuyBao - 2A202604021

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | laminh-h | | | Gói A (+ chốt cuối) |
| 2 | dihnhuonq130104 | | | Gói B (+ mục Quản trị AI của Charter) |
| 3 | nghongsan | | | Gói C |
| 4 | Thuydesign | | | Gói D (+ các mục Ngày 2–6 của Charter) |

## Chia việc: 4 gói (mỗi bạn chọn một gói)

> **Cách nhận việc:** điền tên GitHub vào cột "Người nhận" ở bảng dưới và vào bảng Thành viên, rồi commit và push.
> Ai nhận trước thì được gói đó. Mỗi gói chiếm khoảng 20–29/100 điểm Lab 7, cộng phần capstone hoặc chốt cuối. Các gói phụ thuộc nhau
> (xem mục "Thứ tự và phụ thuộc"), nên cả nhóm vẫn ngồi chung để thống nhất các quyết định quan trọng.

| Gói | Người nhận | Việc | File phụ trách | Script tự kiểm | Điểm (RUBRIC) |
|---|---|---|---|---|---:|
| **A · Vòng đời & danh mục AI** | laminh-h | Chu trình 1: đặt K1–K8 lên 7 giai đoạn, thêm M1, M2 · Lab B bước 7: phân loại 14 phản hồi khảo sát · **Danh mục AI: file hiện chỉ có dòng A01, phải tự thêm các hệ thống còn lại (10 tính năng trong `du-lieu/tinh-nang.csv` cộng các hệ thống như A10 DriverFast) và 4 dòng shadow (`shadow_ai = CO`), điền đủ 13 cột** · Lab B bước 8: xếp mức theo Luật 134 / QĐ 33 / NĐ 142 · **Chốt cuối** (xem bên dưới) | `ngay-07/vong-doi.csv`, `ngay-07/khao-sat-phan-loai.csv`, `capstone/khung-ai/danh-muc-ai.csv` | `kiem_vong_doi.py`, `kiem_khao_sat.py`, `kiem_danh_muc_ai.py`, `python3 -m labkit` | 7 + 8 + 8 = 23 (+ chốt cuối) |
| **B · Rủi ro AI & risk register** | dihnhuonq130104 | Chu trình 2: 6 sự cố (loại rủi ro, giai đoạn gốc, kiểm soát lẽ ra, `nhom_nist`, `muc_luat_vn`) · Lab B bước 9: risk register ≥ 8 rủi ro (có A10, một hệ thống tác động CAO khác, một shadow; mã hệ thống khớp danh mục của Gói A) · Capstone: viết mục **"Quản trị AI"** của Charter | `ngay-07/su-co.csv`, `ngay-07/risk-register.csv`, `capstone/van-hanh/charter-v0.md` (mục Quản trị AI) | `kiem_su_co.py`, `kiem_risk_register.py`, `python3 -m labkit --capstone` | 8 + 12 = 20 (+ capstone) |
| **C · Lab A: nguồn gốc, thuộc tính & ghi chép** | nghongsan | Bước 1: quyết định 4 nguồn (`DUNG` / `DUNG_CO_DIEU_KIEN` / `LOAI`, căn cứ, `loc_bo`) · Bước 3: quyết định 15 cột (`KHOA` / `NHAN` / `DAC_TRUNG` / `KIEM_DINH` / `BO`) · Chạy script, đẩy file số liệu cho cả nhóm · **Ghi chép `lab-7.md`** (câu 1–3 về Lab A; câu 4 về mức luật lấy ý của Gói A; ghi nguồn mọi gợi ý từ trợ lý AI) | `ngay-07/quyet-dinh-nguon.csv`, `ngay-07/quyet-dinh-thuoc-tinh.csv`, `ket-qua/so-lieu-datasheet.md`, `ngay-07/lab-7.md` | `kiem_datasheet.py --bo-qua-datasheet` | 12 + 12 + 5 = 29 |
| **D · Datasheet, yêu cầu & Charter cũ** | Thuydesign | Chu trình 3: Y1–Y4 (chỉ số, ngưỡng số, dữ liệu, owner là chức danh, nhịp) · Bước 2 + 4: viết 7 mục datasheet, mọi con số lấy từ `ket-qua/so-lieu-datasheet.md` · Bước 5: Kết luận + Y5, Y6 · **Sau buổi: chép các mục Ngày 2–6 của Charter từ fork Ngày 6** (RACI, catalog, chất lượng, phân loại, bảo vệ dữ liệu cá nhân, kể cả phần sửa theo phản hồi Checkpoint 1) | `ngay-07/yeu-cau-kiem-duoc.csv`, `ngay-07/datasheet.md`, `capstone/van-hanh/charter-v0.md` (các mục Ngày 2–6) | `kiem_yeu_cau_ai.py`, `kiem_datasheet.py` | 7 + 15 + 6 = 28 (+ capstone) |

### Thứ tự và phụ thuộc

```text
Gói C (nguồn → số liệu) ──► Gói D (datasheet, kết luận, Y5–Y6)
        │                          │
        └──► số liệu Lab A ──► Gói B (bằng chứng có số cho rủi ro A10)
Gói A (danh mục, mức luật, shadow) ──► Gói B (risk register, Charter)
Gói A, B, D ──► Gói C tổng hợp lab-7.md
Mọi gói ──► Gói A chốt cuối: `python3 -m labkit` + `--capstone` ──► push lần cuối
```

1. **Gói C làm trước bước 1 (nguồn)**, push `ket-qua/so-lieu-datasheet.md` sớm để Gói D và Gói B có số.
2. **Gói A làm xong danh mục, có cả shadow AI, trước Lab B bước 9**, để Gói B biết mã hệ thống khi viết risk register.
3. Các quyết định quan trọng (giữ hay loại nguồn nào, bỏ cột nào, kết luận datasheet) **cả nhóm thảo luận và chốt chung**. Người phụ trách gói chỉ ghi vào file và giải trình.
4. Mỗi người tự chạy script của gói mình đến khi không còn `✗`. Ai dùng gợi ý từ trợ lý AI thì báo Gói C để ghi nguồn vào `lab-7.md` (theo RULES.md).
5. Gói B và Gói D cùng sửa `charter-v0.md` nhưng ở hai mục khác nhau. Người thứ hai nhớ `git pull --rebase` trước khi sửa.

### Chốt cuối trước khi nộp (Gói A phụ trách)

- [ ] `python3 -m labkit` in `Sẵn sàng nộp` (không còn `✗` ở mọi file Lab 7)
- [ ] `python3 -m labkit --capstone` đạt mục "Quản trị AI" của Charter (hạn 23:59 cùng ngày)
- [ ] `ket-qua/so-lieu-datasheet.md` đã được push và là bản chạy **sau khi** chốt nguồn (số trong datasheet khớp file này)
- [ ] Mã hệ thống trong `risk-register.csv` khớp `danh-muc-ai.csv`; owner ở mọi file là chức danh nghiệp vụ
- [ ] Push lần cuối lên `main` và báo cả nhóm

### Việc cá nhân: ai cũng phải tự làm, không chia được

- [ ] Phiếu ra lớp (trên giấy, cuối buổi, handout 19)
- [ ] Bài cá nhân tối đa 400 chữ trên LMS, trước buổi Ngày 8 (handout 19; chọn một hệ thống trong danh mục, **không** chọn DriverFast)
- [ ] Mục INDIVIDUAL ở cuối file này: một việc đã làm và một điều học được
- [ ] Nộp **link fork** của nhóm trên LMS (mỗi người tự nộp)

### Lưu ý chung (bị trừ điểm ở mọi bài)

- Owner là **chức danh nghiệp vụ**, không phải Data Engineering, IT hay một phòng ban.
- **Không sửa `du-lieu/`.** Chỉ sửa file trong `ngay-07/` và `capstone/`.
- Giới tính, tuổi, tình trạng hôn nhân không làm đặc trưng của mô hình. Giữ riêng ở `KIEM_DINH`.
- Xếp `CAO` theo luật thì lý do phải chỉ ra mục cụ thể của Danh mục QĐ 33/2026.
- Để tránh conflict khi push: mỗi người chỉ sửa file của gói mình. Trước khi push, chạy `git pull --rebase`.

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`). Nhóm có 4 người nên thêm vai **Người soát** (đối chiếu với RUBRIC, kiểm owner, mã viết hoa, ngưỡng có số). Gợi ý: người phụ trách gói của phần nào thì làm Người gõ ở phần đó.

| Phần | Người gõ | Người đọc | Người chạy | Người soát |
|---|---|---|---|---|
| Chu trình 1 · vòng đời AI | laminh-h (Gói A) | nghongsan | Thuydesign | dihnhuonq130104 |
| Chu trình 2 · rủi ro AI | dihnhuonq130104 (Gói B) | Thuydesign | laminh-h | nghongsan |
| Chu trình 3 · yêu cầu kiểm được | Thuydesign (Gói D) | dihnhuonq130104 | nghongsan | laminh-h |
| Lab 7 | nghongsan (Gói C) / Thuydesign (Gói D) | dihnhuonq130104 | dihnhuonq130104 | laminh-h |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @laminh-h

- **Việc đã làm** — Phụ trách Gói A. Mình đối chiếu các kiểm soát K1–K8 với các giai đoạn của vòng đời AI, phân loại phản hồi khảo sát và rà mức rủi ro của các hệ thống trong danh mục AI.
- **Điều học được** — Một hệ thống có thể tác động lớn đến người dùng dù không thuộc danh mục rủi ro cao theo luật. Với DriverFast, mình cần đọc phạm vi áp dụng của từng mục trước khi xếp mức.

### @dihnhuonq130104

- **Việc đã làm** — Phụ trách Gói B. Mình phân tích 6 sự cố AI, xác định giai đoạn phát sinh rủi ro và dùng số liệu Lab A làm bằng chứng cho rủi ro của DriverFast trong risk register.
- **Điều học được** — Một lỗi có thể lộ ra khi hệ thống chạy thật nhưng bắt nguồn từ lúc thu thập dữ liệu hoặc gán nhãn. Xác định đúng giai đoạn phát sinh giúp mình đặt biện pháp kiểm soát sớm hơn.

### @nghongsan

- **Việc đã làm** — Phụ trách Gói C. Mình ghi quyết định của nhóm cho 4 nguồn và 15 cột thuộc tính, lọc 23 hồ sơ đã phản đối để còn 977 hồ sơ từ `S1B_APP`, chạy script, đẩy bảng số liệu và tổng hợp câu 1–4 trong `lab-7.md`.
- **Điều học được** — Bỏ cột giới tính khỏi đầu vào vẫn có thể để lại tín hiệu về giới. Trong tập này, `nam_kinh_nghiem` bị thiếu ở 25% hồ sơ nữ và 3% hồ sơ nam, nên ngay cả việc một ô bị trống cũng có thể trở thành biến đại diện.

### @Thuydesign

- **Việc đã làm** — Phụ trách Gói D. Mình viết Y1–Y4 theo chỉ số, ngưỡng, dữ liệu, owner và nhịp kiểm, rồi dùng bảng số liệu sau lọc để tổng hợp datasheet DriverFast.
- **Điều học được** — Yêu cầu “mô hình phải công bằng” chỉ kiểm tra được khi nhóm xác định rõ đo gì, dùng dữ liệu nào và ai chịu trách nhiệm. Ví dụ, Y1 dùng ngưỡng 0,8 cho tỷ số đề xuất duyệt giữa nhóm thấp nhất và nhóm cao nhất, kiểm tra trước mỗi phiên bản.
