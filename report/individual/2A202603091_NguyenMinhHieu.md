# Báo cáo Day 14 — Nguyen Minh Hieu — 2A202603091

- Mã học viên dùng với `--student`: `2A202603091`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ 0.1 lên khoảng 0.4).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều hơn box sót. Ở cấu hình gốc có 61 box phải xóa và 10 box phải thêm. Trên ảnh `png_A/` có nhiều box nằm ở bụi cây, dải phân cách hoặc chồng lên nhau, rõ nhất ở `s03f52` (xóa 34 trên 42 box). Trong `pred_A.json` có 31 trên 105 box có score dưới 0.4. Dự đoán nhiều box thừa nằm trong nhóm này, nên tăng `score_thr` sẽ giảm công xóa. Rủi ro là mất cả vật thật có score thấp: mỗi vật sót tốn 1.0, còn mỗi box thừa bớt được chỉ lợi 0.3. Nếu cứ bớt được 10 box thừa mà mất hơn 3 vật thật thì tổng chi phí sẽ tăng.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                |  61 |   10 |  14 |    35.3 |
| `best_config.json` |  22 |   15 |  12 |    27.6 |

- Tham số đã đổi trong `best_config.json`: `score_thr`: 0.1 → 0.5 (`min_points` giữ 0).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```text
s02f13: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 3.9 (tốt nhất có thể 3.3)
s03f52: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 9.3 (tốt nhất có thể 7.8)
s05f12: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 16.5 (tốt nhất có thể 14.4)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Chưa ổn định hoàn toàn. `score_thr=0.5` giảm chi phí ở `s02f13` (5.7 → 3.3) và `s03f52` (15.2 → 7.8), nhưng tăng ở `s05f12` (14.4 → 16.5). Riêng frame này, số box phải thêm tăng từ 6 lên 10, trong khi số box phải xóa chỉ giảm từ 13 xuống 10. Leave-one-out chọn 0.4 ở hai lượt và 0.5 ở một lượt, chi phí trên frame bỏ ra cao hơn mức tốt nhất 0.6, 1.5 và 2.1. Tôi vẫn chọn 0.5 vì tổng chi phí thấp nhất trong 15 cấu hình (27.6). Tuy vậy, mức này chỉ hơn 0.4 (28.1) 0.5 điểm và phải thêm nhiều hơn 3 box (15 so với 12), nên trên 3 frame chưa đủ cơ sở để nói 0.5 tốt hơn 0.4.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603091/compare/s05f12.jpg)

- `scripts/pp_compare.py` báo giảm 22% công sửa trên tập A (35.3 → 27.6). Theo frame: s02f13 5.7 → 3.3; s03f52 15.2 → 7.8; s05f12 14.4 → 16.5.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng về tham số, lệch một phần về giá trị. `score_thr` là tham số làm chi phí thay đổi nhiều nhất. `min_points` chỉ giảm tối đa 0.6 điểm khi `score_thr` từ 0.3 trở xuống, và không đổi gì ở 0.4 và 0.5. Cấu hình tốt nhất trên lưới là 0.5, không phải khoảng 0.4 như dự đoán. So với cấu hình gốc, số box phải xóa giảm từ 61 xuống 22 (lợi 11.7 điểm), số box phải thêm tăng từ 10 lên 15 (mất 5.0 điểm), số box phải sửa giảm từ 14 xuống 12 (lợi 1.0 điểm), nên tổng giảm 7.7 điểm. Rủi ro mất vật thật như dự đoán có xảy ra, rõ nhất ở `s05f12`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603091/frames_B.txt --config d14_2A202603091/best_config.json --gt d14_2A202603091/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
|  48 |   15 |  19 |    38.9 |

- Loại box tốn công sửa nhất ở tập B: `Car`, chi phí 20.3/38.9 (xóa 26, thêm 3, sửa 19). Tiếp theo là `Cyclist` 10.7 (xóa 19, thêm 5), `Pedestrian` 5.9 (xóa 3, thêm 5), `Truck` 2.0 (thêm 2).

## 5. Giới hạn

- Chỉ tune trên 3 frame, và mỗi cấu hình được chấm trên chính 3 frame dùng để chọn. Vì vậy mức giảm 22% có thể lạc quan hơn thực tế. Chỉ tune hai tham số `score_thr` và `min_points`, chưa thử ngưỡng riêng theo lớp (`thr_car`, `thr_cyc`, `thr_ped`).
- Nhãn tham chiếu do một mình tôi sửa từ box dự đoán, chưa có người kiểm độc lập. Nhãn có thể thiên theo pre-label, nhất là với vật mà model bỏ sót, nên số box phải thêm và phải sửa có thể thấp hơn thực tế.
- Tập B chỉ đo với `best_config.json` và `ref_B.json` được sửa từ chính dự đoán của cấu hình này, nên chưa kết luận được cấu hình tune tốt hơn cấu hình gốc trên tập B. Cũng không nên so thẳng chi phí tập A với tập B vì khác frame và khác số frame.
- Trọng số học trên KITTI chỉ có Car, Cyclist, Pedestrian. Truck và Bus phụ thuộc luật kích thước hoặc phải sửa tay.
- Chi phí 0.3·xóa + 1.0·thêm + 0.5·sửa là công thức quy ước, chưa phải thời gian sửa thật.
