# Descriptive Statistics

Bài tập thống kê mô tả của khóa CyberSoft Machine Learning 03, thực hiện trên tập dữ liệu giá nhà Ames (1460 căn nhà, 81 cột).

## Đề bài
1. Áp dụng lý thuyết CLT để tính giá trị trung bình của `SalePrice` (tập dữ liệu giá nhà) chỉ sử dụng 400 mẫu. Tính độ lệch chuẩn và vẽ biểu đồ histogram cho dữ liệu mean dựa vào CLT.
2. Phân tích mối quan hệ giữa SalePrice và các thuộc tính kiểu loại (categorical data) và rút ra nhận xét. Ít nhất 3 thuộc tính.
3. Phân tích mối quan hệ giữa SalePrice và các thuộc tính kiểu số (numerical data) và rút ra nhận xét. Ít nhất 3 thuộc tính.
4. Chọn kỹ thuật phù hợp (LabelEncoder và OnehotEncoding) để biến đổi các thuộc tính kiểu loại.
5. Xử lý các dữ liệu nhiễu trong dữ liệu và tính lại hệ số tương quan so với SalePrice.

## Kết quả chính
| Bài | Kết quả |
|---|---|
| 1 | Trung bình của 1000 mean là 180.867 (thật: 180.921). Độ lệch chuẩn 4.055, CLT dự đoán 3.971. |
| 2 | `ExterQual` giải thích khoảng 48% phương sai của giá, `MSZoning` 11%, `LotShape` 8%, `Street` gần như không. |
| 3 | Tương quan với giá: `GrLivArea` 0,71, `TotalBsmtSF` 0,61, `LotArea` 0,26. |
| 4 | OrdinalEncoder cho thuộc tính có thứ bậc, OneHotEncoder cho thuộc tính không có thứ bậc. |
| 5 | Bỏ 2 nhà có `GrLivArea` > 4500 và lấy log `LotArea`: tương quan thành 0,735, 0,651 và 0,392. |

## Cách chạy
Cần Python 3.12 trở lên.

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook ML03_BaiTap12345_An.ipynb
```

Chạy lại toàn bộ notebook từ dòng lệnh:

```bash
jupyter nbconvert --to notebook --execute --inplace ML03_BaiTap12345_An.ipynb
```

## Cấu trúc
- `ML03_BaiTap12345_An.ipynb`: phần thực hành và bài làm.
- `data/house_price.csv`: dữ liệu giá nhà.
- `data/data_description.txt`: ý nghĩa của từng cột. Lưu ý `NA` ở nhiều cột nghĩa là nhà không có hạng mục đó, còn `None` ở `MasVnrType` nghĩa là không ốp gạch.
- `pic/`: hình minh họa cho phần mã hóa.

## Nguồn dữ liệu
Tập dữ liệu Ames Housing do Dean De Cock biên soạn (*Journal of Statistics Education*, 2011), bản dùng trong cuộc thi "House Prices: Advanced Regression Techniques" trên Kaggle.
