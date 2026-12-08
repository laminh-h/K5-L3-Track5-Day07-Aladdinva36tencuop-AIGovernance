# TEAM · Track 5 · Day 07

- **Tên nhóm**: Aladdinva36tencuop
- **Lớp**
- **Nhóm đọc chéo datasheet của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | | | | Gói A |
| 2 | | | | Gói B |
| 3 | | | | Gói C |
| 4 | | | | Gói D |

## Chia việc: 4 gói (mỗi bạn chọn một gói)

> **Cách nhận việc:** điền tên GitHub vào cột "Người nhận" ở bảng dưới và vào bảng Thành viên, rồi commit và push.
> Ai nhận trước thì được gói đó. Mỗi gói chiếm khoảng 20–28/100 điểm Lab 7. Các gói phụ thuộc nhau
> (xem mục "Thứ tự và phụ thuộc"), nên cả nhóm vẫn ngồi chung để thống nhất các quyết định quan trọng.

| Gói | Người nhận | Việc | File phụ trách | Script tự kiểm | Điểm (RUBRIC) |
|---|---|---|---|---|---:|
| **A · Vòng đời & danh mục AI** | | Chu trình 1: đặt K1–K8 lên 7 giai đoạn, thêm M1, M2 · Lab B bước 7: phân loại 14 phản hồi khảo sát, thêm dòng shadow AI · Lab B bước 8: xếp mức theo Luật 134 / QĐ 33 / NĐ 142 · Ghi chép `lab-7.md` | `ngay-07/vong-doi.csv`, `ngay-07/khao-sat-phan-loai.csv`, `capstone/khung-ai/danh-muc-ai.csv`, `ngay-07/lab-7.md` | `kiem_vong_doi.py`, `kiem_khao_sat.py`, `kiem_danh_muc_ai.py` | 7 + 8 + 8 + 5 = 28 |
| **B · Rủi ro AI & risk register** | | Chu trình 2: 6 sự cố (loại rủi ro, giai đoạn gốc, kiểm soát lẽ ra, `nhom_nist`, `muc_luat_vn`) · Lab B bước 9: risk register ≥ 8 rủi ro (có A10, một hệ thống tác động CAO khác, một shadow) · Capstone: mục "Quản trị AI" của Charter | `ngay-07/su-co.csv`, `ngay-07/risk-register.csv`, `capstone/van-hanh/charter-v0.md` | `kiem_su_co.py`, `kiem_risk_register.py`, `python3 -m labkit --capstone` | 8 + 12 = 20 (+ capstone) |
| **C · Lab A: nguồn gốc & thuộc tính** | | Bước 1: quyết định 4 nguồn (`DUNG` / `DUNG_CO_DIEU_KIEN` / `LOAI`, căn cứ, `loc_bo`) · Bước 3: quyết định 15 cột (`KHOA` / `NHAN` / `DAC_TRUNG` / `KIEM_DINH` / `BO`) · Chạy script, đẩy file số liệu cho cả nhóm | `ngay-07/quyet-dinh-nguon.csv`, `ngay-07/quyet-dinh-thuoc-tinh.csv`, `ket-qua/so-lieu-datasheet.md` | `kiem_datasheet.py --bo-qua-datasheet` | 12 + 12 = 24 |
| **D · Datasheet & yêu cầu kiểm được** | | Chu trình 3: Y1–Y4 (chỉ số, ngưỡng số, dữ liệu, owner là chức danh, nhịp) · Bước 2 + 4: viết 7 mục datasheet, mọi con số lấy từ `ket-qua/so-lieu-datasheet.md` · Bước 5: Kết luận + Y5, Y6 | `ngay-07/yeu-cau-kiem-duoc.csv`, `ngay-07/datasheet.md` | `kiem_yeu_cau_ai.py`, `kiem_datasheet.py` | 7 + 15 + 6 = 28 |

### Thứ tự và phụ thuộc

```text
Gói C (nguồn → số liệu) ──► Gói D (datasheet, kết luận, Y5–Y6)
        │                          │
        └──► số liệu Lab A ──► Gói B (bằng chứng có số cho rủi ro A10)
Gói A (danh mục, mức luật, shadow) ──► Gói B (risk register, Charter)
Mọi gói ──► Gói A tổng hợp lab-7.md ──► cả nhóm chạy `python3 -m labkit` trước khi push
```

1. **Gói C làm trước bước 1 (nguồn)**, push `ket-qua/so-lieu-datasheet.md` sớm để Gói D và Gói B có số.
2. **Gói A làm xong danh mục, có cả shadow AI, trước Lab B bước 9**, để Gói B biết mã hệ thống khi viết risk register.
3. Các quyết định quan trọng (giữ hay loại nguồn nào, bỏ cột nào, kết luận datasheet) **cả nhóm thảo luận và chốt chung**. Người phụ trách gói chỉ ghi vào file và giải trình.
4. Mỗi người tự chạy script của gói mình đến khi không còn `✗`. Ai dùng gợi ý từ trợ lý AI thì ghi nguồn vào `lab-7.md` (theo RULES.md).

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
| Chu trình 1 · vòng đời AI | (Gói A) | | | |
| Chu trình 2 · rủi ro AI | (Gói B) | | | |
| Chu trình 3 · yêu cầu kiểm được | (Gói D) | | | |
| Lab 7 | (Gói C / D) | | | |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @ten-github

- Việc đã làm:
- Điều học được:
