# Demo & Kiểm Tra Template Thiệp Mời Đám Cưới

Tài liệu này tổng hợp bộ ảnh mẫu được điền thử vào template ([demo.html](./demo.html)) để kiểm tra bố cục, tỉ lệ khung hình và giao diện hiển thị thực tế của [index.html](./index.html).

## 1. Kết quả hiển thị thực tế (Chế độ Xem trước)

![Giao diện demo phần Đếm ngược và Nhân vật chính](./samples/preview_couple.png)

**Kết quả kiểm tra trên trình duyệt:**
- CSS thuần tự đóng gói tải đầy đủ, không vỡ bố cục, không phụ thuộc CDN ngoài.
- Chế độ **Xem trước** ẩn gọn các khung viền chỉnh sửa và nút upload.
- Bộ đếm ngược hoạt động chính xác theo thời gian thực.
- Ảnh bìa (`16:9`) và ảnh chân dung Chú rể / Cô dâu (`3:4`) hiển thị cân đối, sắc nét (`object-fit: cover`).

---

## 2. Bộ ảnh mẫu đã điền thử

### Ảnh Bìa Chính (`16:9` / `21:9`)
![Ảnh bìa đám cưới mẫu](./samples/hero.jpg)

### Nhân Vật Chính (`3:4`)

| Chú Rể (`samples/groom.jpg`) | Cô Dâu (`samples/bride.jpg`) |
| :---: | :---: |
| ![Ảnh chú rể mẫu](./samples/groom.jpg) | ![Ảnh cô dâu mẫu](./samples/bride.jpg) |

---

## 3. Danh sách các khung ảnh trong Template

| Mục | Khung hình | Tỉ lệ gợi ý | Trạng thái kiểm tra |
| :--- | :--- | :--- | :--- |
| 1. Bìa thiệp | Ảnh bìa chính (Hero Banner) | `16:9` hoặc `21:9` | Đã test với `samples/hero.jpg` — hiển thị tốt |
| 2. Nhân vật chính | Ảnh Chú rể & Cô dâu | `3:4` | Đã test với `samples/groom.jpg` & `samples/bride.jpg` — hiển thị tốt |
| 3. Câu chuyện tình yêu | 3 khung ảnh kỷ niệm | `4:3` | Sẵn sàng upload / kéo thả |
| 4. Thông tin hôn lễ | 2 khung ảnh Tư gia & Sảnh tiệc | `16:9` | Sẵn sàng upload / kéo thả |
| 5. Album ảnh cưới | 6+ khung ảnh (hỗ trợ tải hàng loạt) | `3:4` | Sẵn sàng upload / thêm khung |
| 6. Hộp mừng cưới | 2 khung ảnh mã QR ngân hàng | `1:1` (`object-contain`) | Sẵn sàng upload QR |
| 7. Footer | Ảnh kết hình tròn | `1:1` | Sẵn sàng upload |

## 4. Cách chạy thử bản có ảnh mẫu

Mở trực tiếp file [demo.html](./demo.html) bằng trình duyệt (hoặc Live Server) để xem bản đã điền sẵn ảnh mẫu, sau đó thử bấm **Xem trước** hoặc **Xuất HTML**.
