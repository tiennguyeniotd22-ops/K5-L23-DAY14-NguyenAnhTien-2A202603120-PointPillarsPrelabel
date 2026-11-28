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

Với cùng chi phí 15,3 ở cả ba mức lọc điểm, cấu hình giữ mức gốc `min_points=0`. Khi dùng cấu hình này cho cả tập A, chi phí từng frame lần lượt là 6,4 cho `s01f47`, 4,8 cho `s03f11` và 4,1 cho `s05f34`.

Hai trong ba lượt chọn ngưỡng 0,5. Khi giữ riêng frame `s05f34` để chấm, hai frame còn lại chọn ngưỡng 0,4. Trên `s05f34`, lựa chọn đó có chi phí 7,7 so với 4,1 ở ngưỡng 0,5.

Bản tham chiếu A có 41 cuboid (19, 14 và 8 theo thứ tự trên). Khi đối chiếu với LiDAR, `vf_qa.check_frame` gắn cờ 5 hộp. Trên `s01f47`, một Cyclist có 32 điểm sát ngoài mép, một Car có đáy cao hơn mặt đường ước lượng 0,51 m và một Cyclist có đáy thấp hơn 0,26 m. Trên `s03f11`, một Car cao 2,38 m và một Car có đáy cao hơn mặt đường ước lượng 0,69 m. Frame `s05f34` có 8 hộp và không có cảnh báo. Các số đo trong bảng dùng bản tham chiếu này.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã tune trên frame s05f34](../../d14_2A202603120/compare/s05f34.jpg)

- Trên ba frame tập A, `scripts/pp_compare.py` đo được tổng chi phí giảm 40%, từ 25,5 xuống 15,3. Riêng frame `s05f34` trong hình giảm từ 12,2 xuống 4,1.
- Dự đoán đúng một phần. Tăng `score_thr` giảm số box cần xóa từ 70 xuống 11, nhưng số box sót phải thêm tăng từ 3 lên 11; số box cần sửa giảm từ 3 xuống 2. Tổng chi phí vẫn giảm 40%, từ 25,5 xuống 15,3, nên ở ba frame tập A lợi ích do bỏ box thừa lớn hơn phần công thêm box sót.

## 4. Tập B

Cấu hình đã chọn sinh 144 cuboid trên 12 frame của tập B. Sau khi rà và Save task B trên CVAT, tham chiếu xuất ra có 128 cuboid. Lệnh đo từ gốc repo (PowerShell)

```powershell
$DataVF = "C:\AI_Thực_Chiến\Day13\Data-VF\Data-VF"
.\.venv\Scripts\python.exe scripts/pp_prelabel.py --data "$DataVF" --frames d14_2A202603120/frames_B.txt --config d14_2A202603120/best_config.json --gt d14_2A202603120/ref_B.json
```

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 17 | 1 | 0 | 6,1 |

- Box Car chiếm nhiều thao tác xóa nhất: 14 trong tổng số 17 hộp thừa. Một Bus bị sót cần thêm. Tổng dự đoán ban đầu là 144 hộp, còn tham chiếu sau khi rà là 128.

## 5. Giới hạn

- Sweep chỉ dùng ba frame tập A. Kết quả leave-one-out cho thấy ngưỡng được chọn phụ thuộc vào các frame dùng để tune.
- PointPillars học trên KITTI với ba lớp Car, Cyclist và Pedestrian. Pipeline VF suy ra Truck và Bus từ kích thước hộp nên cần kiểm tra hai lớp này trên ảnh và đám mây điểm.
- Chi phí trong bán kính 50 m dùng trọng số 0,3 cho một lần xóa, 1 cho một lần thêm và 0,5 cho một lần sửa. Hai hộp cùng tính 0,5 điểm dù một hộp chỉ cần đổi lớp, còn hộp kia có thể cần xoay, căn đáy và đối chiếu nhiều camera. Thời gian thao tác trên CVAT cần được đo riêng.
