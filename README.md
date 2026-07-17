# Battery Health & RUL Prediction Pipeline


## Tổng quan Dự án (Overview)
Dự án phát triển luồng xử lý dữ liệu và hệ thống Machine Learning nhằm giải quyết hai bài toán cốt lõi trong Hệ thống Quản lý Pin (Battery Management System - BMS):
1. **SoH (State of Health):** Đánh giá dung lượng và sức khỏe hiện tại của pin.
2. **RUL (Remaining Useful Life):** Đếm ngược số chu kỳ sống còn lại trước khi pin chạm ngưỡng hỏng hóc (End of Life < 1.4Ah).

* **Nguồn dữ liệu:** Kho dữ liệu chuỗi thời gian xả pin thực tế từ NASA Ames Prognostics Data Repository.

## Công nghệ & Thư viện (Tech Stack)
* **Ngôn ngữ:** Python
* **Data Pipeline & Processing:** Pandas, NumPy
* **Machine Learning Model:** XGBoost Regressor, Scikit-learn (RandomizedSearchCV)
* **Hậu xử lý (Post-processing):** Thuật toán Monotonic Constraint, Exponential Moving Average (EMA)
* **Model Export:** Joblib (Đóng gói mô hình phục vụ Backend API)

## Kiến trúc Hệ thống & Luồng xử lý (System & Data Pipeline)



* **Tự động hóa Feature Engineering:** Xử lý hàng nghìn điểm dữ liệu cảm biến thô (Điện áp, Dòng điện, Nhiệt độ) để trích xuất các đại lượng vật lý đặc trưng (Thời gian sụt áp xuống 3.5V, Tốc độ sụt áp, Mức nhiệt độ cực đại).
* **Tích hợp Ký ức chu kỳ (Temporal Logic):** Xây dựng các biến trễ (Lag Features) và trung bình trượt (Moving Average) để hệ thống nhận diện được "gia tốc lão hóa" theo thời gian thực.
* **Tối ưu hóa Thuật toán:** Vận hành luồng tìm kiếm không gian siêu tham số (RandomizedSearchCV) để tùy chỉnh kiến trúc XGBoost phù hợp nhất với dữ liệu chuỗi thời gian.
* **Xây dựng Bộ lọc Hậu xử lý (Logic Filter):** Viết thuật toán can thiệp vào đầu ra của AI nhằm ép buộc logic đếm ngược (Tuổi thọ ngày hôm sau bắt buộc phải nhỏ hơn ngày hôm trước), triệt tiêu hoàn toàn sự nhiễu động của mô hình gốc.

## 📊 4. Đánh giá Mô hình (Model Performance)
Hệ thống được kiểm thử bằng kỹ thuật **LOBO-CV (Leave-One-Battery-Out)** trên toàn bộ 34 viên pin để đảm bảo tính khách quan tuyệt đối (không trộn lẫn dữ liệu test vào tập huấn luyện).

### Bài toán SoH (Sức khỏe)
* **Sai số MAE Trung bình:** 2.81%
* **Sai số RMSE Trung bình:** 4.29%
* **Đánh giá:** Khoảng lùi sai số được ép xuống dưới 5%, đáp ứng tốt ranh giới an toàn cho phép trong các bài toán quản lý và vận hành phần cứng công nghiệp.
<img width="1127" height="563" alt="image" src="https://github.com/user-attachments/assets/2fdbd563-e9df-44fa-a725-51e8b587b37f" />


### Bài toán RUL (Tuổi thọ còn lại)
* **Sai số MAE Trung bình:** 8.14 Chu kỳ
* **Đánh giá:** Trên tổng vòng đời trung bình hơn 150 chu kỳ của pin, thuật toán chỉ lệch khoảng 8 chu kỳ. Sau khi qua bộ lọc xử lý logic (Post-processing), đường dự đoán bám sát hoàn hảo vào đồ thị đếm lùi thực tế.
<img width="1122" height="557" alt="image" src="https://github.com/user-attachments/assets/117e4762-245b-49ff-9c89-7829275f90d0" />


## Hướng dẫn Tích hợp (Integration Guide)

Mô hình đã được đóng gói thành công dưới dạng file vật lý (`.pkl`), sẵn sàng tích hợp trực tiếp vào hệ thống Backend.

1. Clone repository này về máy.
2. Cài đặt các dependencies: `pip install pandas numpy xgboost scikit-learn joblib matplotlib`
3. Gọi mô hình trực tiếp trong code để nội suy kết quả:
   * `xgboost_soh_model.pkl`: Nhận Object chứa thông số cảm biến -> Trả về % SoH.
   * `xgboost_rul_model.pkl`: Nhận Object chứa thông số cảm biến -> Trả về Integer (số chu kỳ sống còn lại).

## Định hướng Ứng dụng (Future Work)
* Thiết kế kiến trúc Backend API bọc lõi AI, mở endpoint nhận payload dạng JSON chứa dữ liệu cảm biến và phản hồi dự đoán theo thời gian thực.
* Thiết lập hệ thống cơ sở dữ liệu để ghi nhận và theo dõi vòng đời hoạt động thực tế của từng thiết bị độc lập.
