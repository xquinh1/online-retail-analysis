# Phân tích dữ liệu bán lẻ online (Online Retail – UCI)

Phân tích ~540.000 giao dịch của một công ty bán lẻ online ở Anh (12/2010 – 12/2011) bằng **Python / Pandas** để trả lời 5 câu hỏi kinh doanh: doanh thu theo mùa, sản phẩm chủ lực, thị trường quốc tế, khách hàng lớn và tỷ lệ hủy/trả hàng.

Toàn bộ phân tích, biểu đồ và insight nằm trong [`analysis.ipynb`](analysis.ipynb).

## Dữ liệu

- **Nguồn:** [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Quy mô:** 541.909 dòng × 8 cột (`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`)
- **Đặc điểm:** phần lớn khách là **khách sỉ** (cửa hàng quà tặng); hóa đơn bắt đầu bằng `C` là đơn hủy/trả.

## 5 câu hỏi kinh doanh

| # | Câu hỏi |
|---|---|
| Q1 | Doanh thu theo tháng thay đổi ra sao? Tháng nào cao điểm? |
| Q2 | Top 10 sản phẩm mang lại nhiều doanh thu nhất là gì? |
| Q3 | Ngoài Anh, thị trường nào tiềm năng nhất? |
| Q4 | Nhóm khách hàng lớn đóng góp bao nhiêu % doanh thu? Bao nhiêu khách quay lại mua? |
| Q5 | Tỷ lệ đơn bị hủy/trả hàng là bao nhiêu? Sản phẩm nào bị trả nhiều nhất? |

## Kết quả chính

**Q1 – Mùa vụ:** doanh thu đạt đỉnh tháng 11/2011 (~1,43 triệu £), **tăng ~104% từ tháng 8 đến tháng 11** do khách sỉ nhập hàng Giáng sinh; thấp nhất tháng 4 (~0,48 triệu £).
→ Chốt nhập hàng từ tháng 8, tuyển nhân sự thời vụ tháng 8–9, đẩy marketing vào mùa thấp điểm (tháng 1–4).

**Q2 – Sản phẩm:** sản phẩm top 1 (REGENCY CAKESTAND 3 TIER, ~165 nghìn £) chỉ chiếm **~1,7%** doanh thu; cả top 10 chỉ **~8,2%**.
→ Doanh thu phân tán trên hàng nghìn mã hàng: ít rủi ro phụ thuộc một sản phẩm, nhưng cần quản lý tồn kho chặt.

**Q3 – Thị trường:** UK chiếm **~85%** doanh thu. Ngoài UK có 2 nhóm: *ít khách nhưng mua lớn* (Ireland, Hà Lan, Úc – Ireland chỉ 3 khách, ~87 nghìn £/khách) và *nhiều khách nhỏ* (Đức, Pháp, Tây Ban Nha, Bỉ, Thụy Sĩ).
→ Giữ chân khách lớn ở nhóm 1, tăng giá trị đơn ở nhóm 2, ưu tiên mở rộng Hà Lan và Úc.

**Q4 – Khách hàng:** **top 20% khách tạo ra ~74% doanh thu** (gần Pareto 80/20); **~65% khách mua lại** từ 2 lần trở lên.
→ Công ty phụ thuộc vào *khách hàng* nhiều hơn hẳn vào *sản phẩm* (74% so với 8,2%): cần chăm sóc riêng nhóm khách chủ lực.

**Q5 – Hủy/trả hàng:** tỷ lệ hủy **~17% theo số đơn nhưng chỉ ~2,3% theo tiền**, vì đơn hủy trung bình chỉ ~68 £ so với ~519 £ của đơn mua. Sản phẩm bị trả nhiều tiền nhất (CAKESTAND) thực ra có tỷ lệ trả thấp (~5,6%) vì bán rất chạy; một số sản phẩm khác có tỷ lệ trả bất thường (tới ~82%) cần kiểm tra thêm.

## Làm sạch dữ liệu – các quyết định chính

| Vấn đề phát hiện | Cách xử lý | Lý do |
|---|---|---|
| `UnitPrice ≤ 0` (hàng tặng, điều chỉnh kho) | Loại bỏ | Không phải giao dịch bán |
| Mã không phải sản phẩm: phí ship (`POST`, `DOT`), phí ngân hàng, phí Amazon, giảm giá (`D`), phiếu quà tặng… | Loại bỏ theo danh sách mã | Làm phình doanh thu sản phẩm |
| Đơn hủy (mã `C…`, số lượng âm) | **Giữ lại** để tính **doanh thu thuần** | Đơn đặt rồi hủy tự triệt tiêu, không thổi phồng doanh thu |
| 2 đơn lỗi khổng lồ (80.995 và 74.215 sản phẩm, đặt rồi hủy ngay) | Loại khỏi phân tích tỷ lệ hủy | Chiếm ~51% tiền hủy, là lỗi nhập liệu |
| `CustomerID` thiếu (~25% dòng, ~15% doanh thu) | Chỉ loại khi phân tích khách hàng (Q4) | Các câu hỏi khác vẫn dùng được dòng này |
| `StockCode` lẫn kiểu số và chữ; `Description` có khoảng trắng thừa | Ép kiểu chuỗi, `str.strip()`; nhóm theo mã, lấy tên phổ biến nhất | Tránh tách một sản phẩm thành nhiều dòng |
| Tháng 12/2011 chỉ có dữ liệu đến ngày 9 | Loại khỏi biểu đồ theo tháng | Tránh hiểu nhầm doanh thu sụt giảm |

## Kỹ năng sử dụng

- **Pandas:** lọc bằng boolean mask, `groupby` + `agg` (named aggregation), `nlargest`, `join`, `map`, `cumsum`, xử lý chuỗi `.str`, chuỗi thời gian `.dt.to_period`
- **Trực quan hóa (Matplotlib):** line chart, bar chart ngang, scatter có nhãn, đường cong Pareto
- **Tư duy phân tích:** doanh thu thuần vs gộp, % theo dòng vs % theo tiền, bẫy mẫu nhỏ khi tính tỷ lệ, dữ liệu tháng không đủ kỳ, nêu rõ giới hạn của từng kết luận
- Mỗi bước Pandas đều được đối chiếu với câu SQL tương ứng (`GROUP BY`, `COUNT DISTINCT`, `LEFT JOIN`, window function)

## Cách chạy

```bash
# 1. Cài thư viện
python -m venv .venv
.venv\Scripts\activate        # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt

# 2. Tải "Online Retail.xlsx" từ link UCI ở trên, đặt vào thư mục data/
#    data/Online Retail.xlsx

# 3. Mở analysis.ipynb và chạy Run All
```

> File dữ liệu (~23 MB) không được đưa lên repo, cần tải riêng.

## Cấu trúc thư mục

```
online-retail-analysis/
├── analysis.ipynb      # Notebook phân tích Q1–Q5
├── requirements.txt    # pandas, openpyxl, matplotlib, seaborn, ipykernel
├── README.md
└── data/               # (tự tạo) Online Retail.xlsx
```

## Hướng phát triển

- Nạp dữ liệu vào **PostgreSQL** (`to_sql`) và viết lại toàn bộ phân tích bằng SQL (CTE, window function)
- Phân khúc khách hàng **RFM** và phân tích **cohort** (tỷ lệ giữ chân khách theo tháng)
- Dựng dashboard **Power BI**
