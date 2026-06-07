# Shoe Classification using Edge Impulse

## Giới thiệu

Dự án xây dựng mô hình phân loại giày bằng công nghệ TinyML sử dụng nền tảng Edge Impulse. Hệ thống được huấn luyện từ tập dữ liệu hình ảnh các loại giày và triển khai trên thiết bị nhúng để thực hiện nhận dạng theo thời gian thực.

Các lớp phân loại:

- Sneaker
- Sandal
- Boot

## Công nghệ sử dụng

- Edge Impulse
- TensorFlow Lite
- TinyML
- Arduino IDE
- ESP32-CAM (hoặc thiết bị triển khai)

---

## Cấu trúc thư mục

```text
shoe-classification-edge-impulse/
│
├── edge-impulse-sdk/        # Thư viện Edge Impulse SDK
├── model-parameters/        # Thông số mô hình
├── tflite-model/            # Mô hình TensorFlow Lite
├── examples/                # Ví dụ triển khai
├── source/                  # Mã nguồn chính (nếu có)
├── images/                  # Hình ảnh minh họa
├── docs/                    # Báo cáo và tài liệu
│
├── README.md
├── LICENSE
└── CMakeLists.txt
```

---

## Quy trình thực hiện

1. Thu thập dữ liệu hình ảnh giày.
2. Gán nhãn dữ liệu.
3. Tiền xử lý dữ liệu trên Edge Impulse.
4. Huấn luyện mô hình học máy.
5. Đánh giá độ chính xác.
6. Export mô hình.
7. Triển khai lên thiết bị nhúng.
8. Kiểm thử và đánh giá kết quả.

---

## Cài đặt

### 1. Clone repository

```bash
git clone https://github.com/nguyenvu-2005/shoe-classification-edge-impulse.git
cd shoe-classification-edge-impulse
```

### 2. Cài đặt công cụ

- Arduino IDE
- ESP32 Board Package
- Edge Impulse CLI (nếu sử dụng)

### 3. Import thư viện

Nếu export dưới dạng Arduino Library:

- Mở Arduino IDE
- Sketch → Include Library → Add .ZIP Library
- Chọn file thư viện Edge Impulse đã export

---

## Cách chạy

### Trên Arduino IDE

1. Mở file chương trình chính.
2. Chọn board:

```text
Tools → Board → ESP32 Arduino → AI Thinker ESP32-CAM
```

3. Chọn đúng cổng COM.
4. Nhấn Upload.

### Kiểm tra kết quả

Mở Serial Monitor:

```text
Baud Rate: 115200
```

Ví dụ kết quả:

```text
Boot     : 0.08
Sandal   : 0.04
Sneaker  : 0.88

Prediction: Sneaker
```

---

## Kết quả mong đợi

Hệ thống có khả năng:

- Nhận ảnh từ camera.
- Tiền xử lý dữ liệu.
- Chạy suy luận bằng mô hình TinyML.
- Hiển thị xác suất dự đoán cho từng loại giày.
- Đưa ra kết quả phân loại cuối cùng.

---

## Tác giả

Nguyễn Vũ

Học viện Công nghệ Bưu chính Viễn thông (PTIT)

---

## Giấy phép

Dự án được phát triển phục vụ mục đích học tập và nghiên cứu.
