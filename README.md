# Phân tích Vintage và ma trận Roll Rate danh mục thẻ tín dụng

Phân tích chất lượng danh mục tín dụng theo nhóm tháng mở tài khoản (vintage), đo xác suất chuyển dịch giữa các nhóm nợ (roll rate) và chọn định nghĩa "khách hàng xấu" phục vụ xây dựng mô hình chấm điểm.

## Kết quả chính

- **Roll Rate MOB12 → MOB18** (25.047 tài khoản có đủ 2 mốc quan sát): **29,79% (14/47)** tài khoản đang quá hạn 60–89 ngày tại MOB12 chuyển sang nợ trên 150 ngày tại MOB18. Với nhóm quá hạn 30–59 ngày, tỷ lệ này chỉ 0,8%. Rủi ro tăng vọt khi khoản nợ vượt mốc 60 ngày.
- **Vintage:** tỷ lệ nợ xấu tích lũy (quá hạn trên 60 ngày), bình quân các vintage, tăng nhanh nhất trong giai đoạn MOB3–MOB7 và đạt khoảng 1% tại MOB9. Đây là giai đoạn cần theo dõi chặt sau giải ngân.
- **Định nghĩa khách hàng xấu:** chọn quá hạn trên 60 ngày, với cửa sổ quan sát 20 tháng. Ngưỡng 1 ngày quá phổ biến (khoảng 87% tài khoản), còn ngưỡng 150 ngày quá hiếm (0,4%).

![Roll rate](reports/figures/roll_rate_matrix.png)

![Vintage](reports/figures/vintage_curves.png)

## Dữ liệu

Bộ dữ liệu công khai *Credit Card Approval Prediction* (Kaggle). File `credit_record.csv` có 1.048.575 bản ghi trạng thái nợ theo tháng của 45.985 tài khoản. Hướng dẫn tải xem tại [`data/README.md`](data/README.md).

| STATUS | Ý nghĩa |
|---|---|
| 0 | Quá hạn 1–29 ngày |
| 1 / 2 / 3 / 4 | Quá hạn 30–59 / 60–89 / 90–119 / 120–149 ngày |
| 5 | Quá hạn trên 150 ngày hoặc đã xóa nợ |
| C / X | Đã trả trong tháng / không có dư nợ |

## Phương pháp

1. **MOB:** `open_month` là tháng có bản ghi đầu tiên của tài khoản. `month_on_book` là số tháng kể từ tháng mở.
2. **Tỷ lệ nợ xấu tích lũy** của vintage *v* tại MOB *t* = số tài khoản của *v* từng quá hạn trên 60 ngày tính đến MOB *t* / tổng số tài khoản mở trong tháng *v*. Chỉ giữ các tài khoản có cửa sổ quan sát trên 20 tháng.
3. **Roll Rate:** lấy trạng thái của mỗi tài khoản tại bản ghi thứ 12 và thứ 18. Ô (*i*, *j*) = số tài khoản đi từ trạng thái *i* sang *j* / tổng số tài khoản ở trạng thái *i* (chuẩn hóa theo dòng).
4. **Cửa sổ quan sát:** đo tỷ lệ khách hàng xấu tích lũy theo MOB với từng ngưỡng quá hạn (30–150 ngày) để chọn độ dài cửa sổ.
5. **Kaplan–Meier:** ước lượng xác suất chưa rơi vào nợ xấu theo MOB, so sánh theo giới tính, học vấn, tình trạng hôn nhân.

## Chạy lại

```bash
pip install -r requirements.txt
# đặt credit_record.csv và application_record.csv vào data/
jupyter notebook notebooks/vintage_rollrate_analysis.ipynb
```
