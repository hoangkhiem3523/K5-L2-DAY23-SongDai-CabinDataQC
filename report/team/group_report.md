# Hồ sơ gói dữ liệu cabin GĐ2 — Ô 4: QC tự động (lô CAB-B01)

Người lập: Nhóm SongDai (K5-L2 — Hoàng Sỹ Khiêm, Hoàng Thuận Thiên, Nguyễn Đức Anh, Hoàng Bá Đạt)
Ngày: 2026-12-09
Guideline: Day21-DMS Gán nhãn và kiểm tra · Day22-OMS và kiểm tra

## 1. Máy quét gì

Script `src/kiem_cabin.py` (tích hợp 4 mô-đun `src/qc_hoso.py`, `src/qc_dms.py`, `src/qc_bai3.py`, `src/qc_oms.py`) đã quét toàn bộ lô `lo/CAB-B01` và xuất `ket-qua/report_CAB-B01.csv` gồm **182 cờ** (kiểm chứng trên lô luyện `luyen/CAB-L01`: bắt buộc đạt **Precision 100%, Recall 100% — 26/26, 40/40 điểm**; điểm cộng đạt **Recall 100% — 5/5**):

| Phần | Số mục quét | Số cờ | Cờ mức cao |
|---|---:|---:|---:|
| Hồ sơ (manifest, phiếu, chia tập, ma trận) | 354 dòng | 29 | 26 |
| DMS (frame, sự kiện, Bài 3) | 8 clip / 2.880 frame | 133 | 123 |
| OMS (Bài 1, 2, 4) | 40 ảnh / 264 nhãn | 20 | 9 |
| **Tổng cộng** | — | **182** | **158** |

*Ghi chú*: Phần DMS có 113 cờ Bài 3 (`thieu_skeleton`: 61, `dao_trai_phai`: 31, `occ_va_out`: 11, `trung_point_id`: 10) được ghi theo từng frame trong 4 đoạn lỗi liên tục (`cab_1006` 20–80, `cab_1002` 59–89, `cab_1006` 220–230, `cab_1005` 200–209).

## 2. Người xem gì

- **Đã mở ảnh/video & đối chiếu bảng**: **44 cờ từ script** (cách chọn: **100% cờ OMS — toàn bộ 9/9 cờ OMS mức `cao` + 11 cờ OMS mức `tb`/`thap`**, kèm **14 cờ DMS & Bài 3** đại diện đủ các loại quy tắc và **10 cờ Hồ sơ** phủ toàn bộ loại lỗi hồ sơ & danh tính nâng cao). Tổng 45 dòng trong `ket-qua/issue_list.csv` (44 cờ + 1 mẫu ngoài cờ), kèm 45 ảnh bằng chứng trong `ket-qua/issue/`.
- **Trong 44 cờ đã mở**: **40 lỗi thật (`loi_that`)**, **4 hợp lệ (`hop_le`)** (`I-D17` đến `I-D20`: 4 ghế trẻ em `child_seat` thực sự trống trên ảnh) → **precision ước lượng = 40 / 44 = 90,9%** (riêng nhóm bắt buộc đạt 100% lỗi thật trên mẫu mở).
- **Mẫu kiểm tay ngoài cờ (ảnh/clip KHÔNG bị cờ)**: đã mở kiểm tra thủ công **1 mục** (`I-C06`: `cab_1001` frame 150, `ket-qua/issue/xem_cab_1001_f150.png`), thấy **0 lỗi** (đủ 50 điểm/7 nhóm, đúng thứ tự trái–phải theo ảnh, nằm trong hộp mặt) → **ước lượng lỗi lọt = 0/1** (cỡ mẫu nhỏ, chỉ mang tính kiểm tra nhanh, chưa đủ để khẳng định tỷ lệ lỗi lọt bằng 0 trên toàn lô).

## 3. Rủi ro đã biết (nói thật phần còn lọt)

- **Loại lỗi script không thấy được**:
  - Box người/ghế trẻ em vẽ lỏng hoặc lệch nhẹ biên nhưng vẫn đúng thuộc tính (`seat`, `age`, `belt`) và không vi phạm vùng hông.
  - Bỏ sót hoàn toàn một người hoặc một sự kiện khi cả nhãn frame lẫn `events.csv` cùng ghi sai (ví dụ: không mở mắt/ngáp nhưng cả landmark lẫn nhãn đều sai đồng bộ).
  - Rò rỉ danh tính dạng tên viết tắt, nickname, hoặc thông tin cá nhân tự do không theo mẫu họ phổ biến/tọa độ/biển số trong `ghi_chu`.
  - Độ chính xác đường viền mặt nạ dây an toàn (`seatbelt`) trong trường hợp không phủ cổ tay và không trùng mặt nạ khác.
- **Quy tắc còn báo nhầm nhiều / ồn**:
  - `ghe_tre_khong_tre` (mức `thap`): tạo 4/5 cờ là `child_seat` thực sự trống (`I-D17`–`I-D20`), vì script chỉ đọc JSON nên không phân biệt được "ghế trống hợp lệ" với "bỏ sót nhãn trẻ" (`I-D16`); bắt buộc giữ mức thấp và luôn mở ảnh xác nhận.
  - Các quy tắc Bài 3 (`src/qc_bai3.py`) hiện xuất theo từng frame rời thay vì gộp đoạn bằng `gop_frame()`, làm tăng số dòng trùng trong CSV (không ảnh hưởng precision nhưng cần gộp đoạn ở phiên bản sau để người kiểm dễ đọc hơn).
  - Cỡ mẫu kiểm tay ngoài cờ còn nhỏ (1 frame), nên chưa ước lượng chắc chắn tỷ lệ bỏ sót trên các ảnh OMS không bị cờ.

## 4. Quyết định lô: Release / Hold / Rework

- **Quyết định**: **REWORK** (tạm giữ lô, trả lại sửa lỗi bắt buộc trước khi bàn giao; tuyệt đối chưa Release).
- **Lý do (dẫn mã issue)**:
  1. **Vi phạm pháp lý, đồng ý & rò rỉ dữ liệu (mức nghiêm trọng, chặn Release)**:
     - Lộ danh tính thật, toạ độ GPS và biển số xe trong metadata: `I-A01`, `I-A02`, `I-A09`, `I-A10`.
     - Clip thật thiếu phiếu đồng ý, sai người, phiếu bị rút (`da_rut`) hoặc nhân viên tick thay / thiếu mục: `I-A03`, `I-A04`, `I-A05`.
     - Lỗi chia tập làm sai lệch đánh giá model (3 ảnh synthetic trong `test`, rò rỉ `P002` ở cả `train` và `test`) và thiếu 3 ô ma trận phủ: `I-A06`, `I-A07`, `I-A08`.
  2. **Lỗi nhãn DMS & Bài 3 ảnh hưởng trực tiếp tới huấn luyện**:
     - Sai lệch bảng sự kiện và nhãn frame (đảo start/end, quá ngắn, chồng lấn, thiếu nhãn `gaze`, lệch đoạn ngáp, thiếu sự kiện nhắm mắt, sai nhãn mắt theo EAR/MAR): `I-001`–`I-009`.
     - Hỏng cấu trúc Facial Landmark 50 (trùng Point ID, thiếu skeleton `longmayphai` 61 frame, bật đồng thời `occluded` + `outside`, đảo trái/phải, điểm ngoài hộp): `I-C01`–`I-C05`.
  3. **Lỗi nhãn OMS (Bài 1, 2, 4) — 16/20 cờ là lỗi thật**:
     - Sai thuộc tính cốt lõi (`trung_ghe`, `tre_ghe_lai`, thiếu `belt`, lệch `seat` theo hông, thiếu nhãn trẻ trong `child_seat`, đoán `belt` khi bị che ngực): `I-D01`–`I-D03`, `I-D11`–`I-D16`.
     - Sai mặt nạ dây an toàn (thiếu `diagonal`, mặt nạ trùng 91,6%, tô phủ bàn tay) và sai pose 17 điểm (đảo L/R, `occ+out`, thiếu pose, thiếu `UNCERTAIN_SCOPE`): `I-D04`–`I-D10`.
- **Việc phải xong trước khi gửi khách**:
  1. **Xử lý ngay phần Hồ sơ & Pháp lý**: Xoá toàn bộ 5 clip gắn phiếu `C021` (`da_rut`, `I-A04`) kèm nhãn liên quan và báo team model; tạm giữ các clip thiếu phiếu / phiếu chưa hợp lệ (`I-A03`, `I-A05`); ẩn danh tên file, xoá GPS và biển số (`I-A01`, `I-A02`, `I-A09`, `I-A10`); sửa `chia_tap.csv` để loại synthetic khỏi `test` và gom `P002` về một tập (`I-A06`, `I-A07`); lên kế hoạch thu bù 3 ô ma trận thiếu (`I-A08`).
  2. **Rework nhãn DMS, Bài 3 & OMS**: Sửa dứt điểm toàn bộ 30 lỗi nhãn đã xác nhận (`I-001`–`I-009`, `I-C01`–`I-C05`, `I-D01`–`I-D16`) theo cột `viec_can_lam` trong `ket-qua/issue_list.csv`.
  3. **Chạy QC vòng 2 (Re-QC)**: Chạy lại `python src/kiem_cabin.py lo/CAB-B01` sau rework, đảm bảo 0 cờ mức `cao` ở Hồ sơ/DMS/OMS, kiểm thêm tối thiểu 5–10 mẫu ngoài cờ rồi mới phê duyệt **Release**.
