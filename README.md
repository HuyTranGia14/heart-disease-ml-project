# Dự Đoán Bệnh Tim Sử Dụng Machine Learning 🫀

Dự án machine learning dự đoán khả năng mắc bệnh tim của bệnh nhân dựa trên các thông số lâm sàng sử dụng nhiều thuật toán phân loại khác nhau.

## 📋 Tổng Quan Dự Án

Dự án này xây dựng mô hình phân loại nhị phân để dự đoán sự hiện diện của bệnh tim ở bệnh nhân. Sử dụng các thuộc tính y tế và dữ liệu bệnh nhân, chúng ta huấn luyện và đánh giá nhiều thuật toán machine learning để đạt được độ chính xác cao nhất có thể.

## 🎯 Bài Toán

**Với các thông số lâm sàng về bệnh nhân, liệu chúng ta có thể dự đoán họ có mắc bệnh tim hay không?**

Đây là bài toán phân loại nhị phân, sử dụng nhiều chỉ số sức khỏe khác nhau để dự đoán bệnh nhân có bệnh tim (1) hay không (0).

## 📊 Bộ Dữ Liệu

Bộ dữ liệu sử dụng trong dự án này có nguồn gốc từ Cleveland Heart Disease dataset từ UCI Machine Learning Repository.

- **Nguồn gốc**: [UCI Machine Learning Repository - Heart Disease Dataset](https://archive.ics.uci.edu/ml/datasets/heart+Disease)
- **Nguồn thay thế**: [Kaggle - Heart Disease Classification Dataset](https://www.kaggle.com/datasets/sumaiyatasmeem/heart-disease-classification-dataset)
- **File dữ liệu**: `heart-disease.csv`

### Mô Tả Đặc Trưng

Bộ dữ liệu chứa 13 đặc trưng đầu vào và 1 biến mục tiêu:

1. **age** - Tuổi (năm)
2. **sex** - Giới tính (1 = nam; 0 = nữ)
3. **cp** - Loại đau ngực (4 giá trị)
4. **trestbps** - Huyết áp lúc nghỉ (mm Hg)
5. **chol** - Cholesterol huyết thanh (mg/dl)
6. **fbs** - Đường huyết lúc đói > 120 mg/dl (1 = đúng; 0 = sai)
7. **restecg** - Kết quả điện tâm đồ lúc nghỉ (giá trị 0,1,2)
8. **thalach** - Nhịp tim tối đa đạt được
9. **exang** - Đau thắt ngực do gắng sức (1 = có; 0 = không)
10. **oldpeak** - Độ chênh lệch ST do gắng sức so với lúc nghỉ
11. **slope** - Độ dốc của đoạn ST khi gắng sức cao nhất
12. **ca** - Số lượng mạch máu chính (0-3) được nhuộm màu bởi huỳnh quang
13. **thal** - Thalassemia (3 = bình thường; 6 = khiếm khuyết cố định; 7 = khiếm khuyết có thể đảo ngược)
14. **target** - Chẩn đoán bệnh tim (1 = có bệnh; 0 = không có bệnh)

## 🛠️ Công Nghệ & Thư Viện

- **Python 3.x**
- **NumPy** - Tính toán số học
- **Pandas** - Xử lý và phân tích dữ liệu
- **Matplotlib** - Trực quan hóa dữ liệu
- **Seaborn** - Trực quan hóa dữ liệu thống kê
- **Scikit-learn** - Thuật toán machine learning và công cụ hỗ trợ

## 🔬 Các Mô Hình Machine Learning

Dự án khám phá và so sánh nhiều thuật toán phân loại:

- Logistic Regression (Hồi quy Logistic)
- K-Nearest Neighbors (KNN - Láng giềng gần nhất)
- Random Forest Classifier (Rừng ngẫu nhiên)
- Support Vector Machine (SVM - Máy vector hỗ trợ)
- Decision Tree Classifier (Cây quyết định)
- Gradient Boosting Classifier (Tăng cường gradient)

## 📈 Phương Pháp Tiếp Cận

Dự án tuân theo quy trình machine learning có hệ thống:

1. **Định Nghĩa Vấn Đề** - Phân loại nhị phân để dự đoán bệnh tim
2. **Thu Thập Dữ Liệu** - Tải và khám phá bộ dữ liệu bệnh tim
3. **Phân Tích Khám Phá Dữ Liệu (EDA)** - Trực quan hóa và hiểu các mẫu trong dữ liệu
4. **Tiền Xử Lý Dữ Liệu** - Xử lý giá trị thiếu, chuẩn hóa đặc trưng, v.v.
5. **Kỹ Thuật Đặc Trưng** - Lựa chọn và chuẩn bị các đặc trưng liên quan
6. **Huấn Luyện Mô Hình** - Huấn luyện nhiều thuật toán ML
7. **Đánh Giá Mô Hình** - So sánh các mô hình bằng độ chính xác, precision, recall, F1-score
8. **Tinh Chỉnh Siêu Tham Số** - Tối ưu hóa hiệu suất mô hình
9. **Đánh Giá Cuối Cùng** - Kiểm tra mô hình tốt nhất trên dữ liệu chưa thấy

## 🎯 Chỉ Số Đánh Giá

**Mục tiêu độ chính xác**: 95% hoặc cao hơn trong giai đoạn proof of concept

Hiệu suất mô hình được đánh giá bằng:
- Độ chính xác (Accuracy Score)
- Ma trận nhầm lẫn (Confusion Matrix)
- Báo cáo phân loại (Classification Report: Precision, Recall, F1-Score)
- Điểm ROC-AUC
- Điểm Cross-validation

## 📁 Cấu Trúc Dự Án

```
Heart-disease-ml-project/
│
├── heart-disease-classification.ipynb      # Jupyter notebook chính
├── heart-disease-classification-checkpoint.ipynb  # Phiên bản checkpoint
├── heart-disease.csv                       # Bộ dữ liệu
└── README.md                               # Tài liệu dự án
```

## 🚀 Bắt Đầu

### Yêu Cầu

Cài đặt các thư viện cần thiết:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Chạy Dự Án

1. Clone hoặc tải xuống repository này
2. Di chuyển đến thư mục dự án
3. Mở Jupyter Notebook:
   ```bash
   jupyter notebook heart-disease-classification.ipynb
   ```
4. Chạy các cell theo thứ tự để xem phân tích và kết quả

## 📝 Kết Quả Chính

Notebook chứa phân tích chi tiết với:
- EDA toàn diện với các biểu đồ trực quan
- Phân tích tương quan đặc trưng
- Kết quả so sánh các mô hình
- Xác định thuật toán hoạt động tốt nhất
- Code được comment chi tiết để dễ hiểu

## 🤝 Đóng Góp

Mọi góp ý và đề xuất đều được chào đón! Bạn có thể:
- Mở một issue
- Gửi pull request
- Chia sẻ ý kiến của bạn

## 📄 Giấy Phép

Dự án này là mã nguồn mở và có sẵn cho mục đích giáo dục.

## 👨‍💻 Tác Giả

**Trần Gia Huy**
- Email: trangiahuy14092003@gmail.com
- GitHub: [https://github.com/HuyTranGia14](https://github.com/HuyTranGia14)

Dự án được tạo ra như một dự án machine learning cơ bản để minh họa các kỹ thuật phân loại nhị phân và quy trình làm việc trong khoa học dữ liệu.

---

**Lưu ý**: Dự án này chỉ dành cho mục đích giáo dục và nghiên cứu. Không nên sử dụng nó thay thế cho chẩn đoán y tế chuyên nghiệp.

