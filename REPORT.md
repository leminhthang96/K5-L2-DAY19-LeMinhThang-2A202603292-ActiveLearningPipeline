# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** yolo26n.pt.
- **Số ảnh test:** 30 ảnh, tổng 90 box gồm 72 car, 8 truck và 10 pedestrian.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do:** Sử dụng lệnh init với seed 42 để chọn bộ ảnh ban đầu, đảm bảo khả năng tái lập.
- **Quy ước tôi tự thêm khi gán nhãn:** Không có. Tuân thủ guideline của bài lab, bỏ qua đối tượng cao dưới 16 px và chỉ gán phần nhìn thấy của đối tượng.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.772 | 0.786 | 0.856 | 0.819 | 0.888 | 0.556 | 0.873 |
| round0 | 20 | 0.789 | 0.864 | 0.844 | 0.854 | 0.918 | 0.647 | 0.802 |
| round1 | 35 | 0.781 | 0.830 | 0.867 | 0.848 | 0.936 | 0.564 | 0.844 |
| round2 | 50 | 0.799 | 0.809 | 0.844 | 0.826 | 0.937 | 0.582 | 0.879 |

Môi trường huấn luyện: Google Colab GPU T4.

Cấu hình: 50 epochs, imgsz=640, batch=8, freeze=23.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 46 / 6 / 0 / 7 / 8 | d19_288.jpg (0.7244): ảnh ngược sáng, nhiều bóng cây và xe bị che khuất. |
| round2 | 15/15 | 37 / 1 / 0 / 3 / 3 | d19_008.jpg (0.4843): nhiều xe ở giao lộ, các đối tượng chồng lấn nhau. |

Round 2 có số box cần chỉnh sửa, bổ sung và xóa ít hơn Round 1 trên hai tập ảnh được chọn.

## 4. Phân tích

- **So sánh model sau train với baseline COCO:** mAP50 tăng từ 0.772 lên 0.799, tương đương 2.7 điểm phần trăm. Round 1 giảm nhẹ so với Round 0 nhưng Round 2 đạt mAP50 cao nhất.

- **Lớp cải thiện nhiều nhất:** car, AP50 tăng từ 0.888 lên 0.937.

- **Lớp có kết quả thấp nhất:** truck, AP50 đạt 0.582 và Recall đạt 0.25. Nguyên nhân có thể do số lượng mẫu truck ít và dễ nhầm với car.

- **Lỗi theo ID ảnh:**
  - Bỏ sót (FN): d19_035.jpg có xe car trong bộ test nhưng không xuất hiện trong test_predictions.csv. Nguyên nhân có thể do xe ở xa, kích thước nhỏ hoặc độ tin cậy thấp.
  - Nhận nhầm (FP): d19_024.jpg có dự đoán car chồng lên vùng cabin xe truck với confidence 0.5317. Model có thể nhầm cabin xe tải với xe con.

- **Ảnh model chọn khác gì so với vòng 0:** Round 0 sử dụng seed để chọn ảnh ban đầu. Các vòng sau ưu tiên ảnh có độ bất định cao, thường có nhiều đối tượng, che khuất hoặc điều kiện ánh sáng phức tạp.

## 5. Giới hạn

- Bộ test chỉ gồm 30 ảnh từ ba đoạn ghi nên chưa đại diện cho toàn bộ điều kiện giao thông thực tế. Số lượng truck và pedestrian còn ít, khiến kết quả đánh giá dễ biến động.

- Tôi dừng ở Round 2 sau khi hoàn thành các vòng bắt buộc và huấn luyện trên tổng cộng 50 ảnh. Nếu có thêm hai giờ, tôi sẽ thực hiện Round 3, bổ sung dữ liệu cho lớp truck và kiểm tra các trường hợp model nhận diện sai.