# Báo cáo Day 14 — Nguyễn Anh Tiến — 2A202603120

- Mã học viên dùng với `--student`: `2A202603120`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (ngưỡng điểm tin cậy lọc bounding box đầu ra).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát ảnh BEV của tập A cho thấy mô hình PointPillars gốc sinh ra nhiều khung bao dương tính giả (box thừa / false positives) ở các vùng nhiễu như lề đường, cây cối, trụ đèn hoặc dự đoán chồng chéo nhiều box lên cùng một phương tiện ở cự ly gần. Khi nâng ngưỡng `score_thr` lên mức phù hợp, hệ thống sẽ loại bỏ trực tiếp các box nhiễu có độ tự tin thấp này, giúp giảm mạnh số thao tác xóa thủ công mà không làm mất đi các phương tiện rõ nét.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 70 | 3 | 3 | 25,5 |
| `best_config.json` | 11 | 11 | 2 | 15,3 |

Sweep thử 15 cấu hình. Cấu hình dùng cho tập B tăng `score_thr` từ 0,1 lên 0,5 và giữ `min_points=0`. Ở ngưỡng 0,5, cả ba giá trị `min_points` (0, 5, 10) đều đạt tổng chi phí thấp nhất trên tập A là 15,3.

Kết quả leave-one-out từ `scripts/pp_sweep.py`

```text
s01f47: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.4 (tốt nhất có thể 5.3)
s03f11: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.8 (tốt nhất có thể 2.9)
s05f34: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 7.7 (tốt nhất có thể 4.1)
```

Hai trong ba lượt chọn ngưỡng 0,5. Khi giữ riêng frame `s05f34` để chấm, hai frame còn lại chọn ngưỡng 0,4. Trên `s05f34`, lựa chọn đó có chi phí 7,7 so với 4,1 ở ngưỡng 0,5.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã tune trên frame s05f34](../../d14_2A202603120/compare/s05f34.jpg)

- Trên ba frame tập A, `scripts/pp_compare.py` đo được tổng chi phí giảm 40%, từ 25,5 xuống 15,3. Riêng frame `s05f34` trong hình giảm từ 12,2 xuống 4,1.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603120/frames_B.txt --config d14_2A202603120/best_config.json --gt d14_2A202603120/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Sweep chỉ dùng ba frame tập A. Kết quả leave-one-out cho thấy ngưỡng được chọn phụ thuộc vào các frame dùng để tune.
- PointPillars học trên KITTI với ba lớp Car, Cyclist và Pedestrian. Pipeline VF suy ra Truck và Bus từ kích thước hộp nên cần kiểm tra hai lớp này trên ảnh và đám mây điểm.
- Chi phí được tính theo trọng số 0,3 cho một lần xóa, 1 cho một lần thêm và 0,5 cho một lần sửa. Muốn biết thời gian thao tác thực tế trên CVAT cần đo riêng.
