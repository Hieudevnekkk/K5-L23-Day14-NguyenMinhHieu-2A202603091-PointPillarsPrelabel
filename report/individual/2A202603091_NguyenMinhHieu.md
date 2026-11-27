# Báo cáo Day 14 — Nguyen Minh Hieu — 2A202603091

- Mã học viên dùng với `--student`: `091`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ 0.1 lên khoảng 0.4).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa nhiều hơn box sót. Ở cấu hình gốc có 61 box phải xóa và 10 box phải thêm. Trên ảnh `png_A/` có nhiều box nằm ở bụi cây, dải phân cách hoặc chồng lên nhau, rõ nhất ở `s03f52` (xóa 34 trên 42 box). Trong `pred_A.json` có 31 trên 105 box có score dưới 0.4. Dự đoán nhiều box thừa nằm trong nhóm này, nên tăng `score_thr` sẽ giảm công xóa. Rủi ro là mất cả vật thật có score thấp: mỗi vật sót tốn 1.0, còn mỗi box thừa bớt được chỉ lợi 0.3. Nếu cứ bớt được 10 box thừa mà mất hơn 3 vật thật thì tổng chi phí sẽ tăng.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                |  61 |   10 |  14 |    35.3 |
| `best_config.json` |     |      |     |         |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
|     |      |     |         |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
