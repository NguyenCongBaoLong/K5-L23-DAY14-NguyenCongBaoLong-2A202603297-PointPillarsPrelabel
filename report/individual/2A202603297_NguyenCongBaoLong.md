# Báo cáo Day 14 — Nguyễn Công Bảo Long — 2A202603297

- Mã học viên dùng với `--student`: `2A202603297`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- **Tham số tôi nghĩ giảm công sửa nhiều nhất:** `score_thr` (mặc định của cấu hình gốc đang để rất thấp là `0.1`).
- **Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?):**
  - **Chi phí xóa box thừa chiếm tỷ trọng lớn nhất:** Trên 3 frame tập A, mô hình sinh `102` box nhưng nhãn tham chiếu chỉ có `52` box, dẫn tới **56 box thừa phải xóa** (`s03f34` thừa `39` box chủ yếu ở dải cây xanh/bụi rậm hai bên đường, `s01f57` thừa `17` box nhiễu ven đường, `s04f22` thừa `0` box). Riêng công xóa tốn **16.8 / 24.3 điểm (~69.1% tổng chi phí)**, lớn hơn nhiều so với **6 box bị sót** (`6.0` điểm — gồm `Pedestrian`, `Cyclist`, `Truck`) và **3 box cần sửa** ở `s01f57` (`1.5` điểm).
  - **Độ tin cậy `score` tách biệt rõ giữa box đúng và box nhiễu:** Kiểm tra `pred_A.json` cho thấy **48/56 box thừa (~85.7%)** có `score < 0.50` (trong đó `38/56` box có `score < 0.40`), trong khi **41/46 box khớp đúng (~89.1%)** đạt `score >= 0.50` (chỉ có 4 box đúng có `score` thấp trong khoảng `0.23–0.34`).
  - **So sánh với `min_points`:** Tới **50/56 box thừa (~89.3%)** vẫn chứa từ `10` điểm LiDAR trở lên do tán cây và vật cản ven đường phản xạ dày điểm, nên chỉ tăng `min_points` lên `5` hoặc `10` sẽ không loại bỏ được phần lớn hộp thừa. Ngược lại, nâng `score_thr` lên vùng `0.4–0.5` được kỳ vọng sẽ cắt giảm mạnh công xóa và hạ tổng chi phí sửa rõ rệt (dù có thể đánh đổi làm sót thêm vài box đúng có `score` thấp).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603297/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603297/frames_B.txt --config d14_2A202603297/best_config.json --gt d14_2A202603297/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
