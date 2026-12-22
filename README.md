# Driver Drowsiness Detection

Đề tài **Computer Vision**: Hệ thống phát hiện tài xế buồn ngủ theo thời gian thực từ camera.

## Mục tiêu

- Phát hiện trạng thái buồn ngủ / mất tập trung của tài xế qua webcam hoặc video.
- Cảnh báo kịp thời (âm thanh / hiển thị) khi phát hiện dấu hiệu buồn ngủ.
- Đánh giá độ chính xác và tốc độ xử lý của mô hình.

## Hướng tiếp cận dự kiến

- Phát hiện khuôn mặt và các điểm mốc (facial landmarks).
- Tính các chỉ số: EAR (Eye Aspect Ratio), MAR (Mouth Aspect Ratio), PERCLOS, hướng đầu...
- Kết hợp luật hoặc mô hình học sâu để phân loại trạng thái (tỉnh táo / buồn ngủ / ngáp...).

## Cấu trúc thư mục dự kiến

```
.
├── data/          # Dữ liệu (không commit dữ liệu lớn)
├── notebooks/     # Thí nghiệm, phân tích
├── src/           # Mã nguồn chính
├── models/        # Trọng số mô hình đã huấn luyện
├── scripts/       # Script huấn luyện / chạy demo
├── tests/         # Kiểm thử
└── docs/          # Tài liệu, báo cáo
```

## Cài đặt & chạy

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

> Cập nhật phần này khi có mã nguồn.

## Thành viên

- [@lethai1999](https://github.com/lethai1999)

## Tài liệu tham khảo

- (bổ sung sau)
