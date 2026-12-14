# Cpp for Automation

Khóa học tương tác học C++ rồi lập trình vi điều khiển PIC18F4431 với XC8, dạng trò chơi: bài học ngắn, câu hỏi, bài tập viết code chạy ngay trên trang với bo mạch PIC ảo (LED, nút nhấn, ADC, LED 7 đoạn, ngắt, Timer0, PWM), điểm XP, huy hiệu và sổ tay.

Không cần cài đặt hay máy chủ. Có thể **cài thành ứng dụng trên điện thoại** và **dùng offline**. Tiến độ học lưu trong trình duyệt của bạn (localStorage).

## Nội dung

1. Khởi động cùng C++
2. C nhúng cho PIC18F4431
3. Đọc cảm biến và ra quyết định
4. Hàm, mảng, LED 7 đoạn và lọc nhiễu
5. Ngắt, Timer0 và PWM

## Các file

| File | Việc |
| --- | --- |
| `index.html` | Toàn bộ khóa học |
| `manifest.webmanifest` | Thông tin ứng dụng (tên, biểu tượng, màu) để cài lên điện thoại |
| `sw.js` | Service worker lưu bản sao để chạy offline |
| `icons/` | Biểu tượng ứng dụng |

## Xem trên mạng (GitHub Pages)

Settings, Pages, Source: Deploy from a branch, chọn nhánh `main` và thư mục `/ (root)`. Sau vài phút trang có tại `https://<tên-github>.github.io/<tên-repo>/`.

## Cài thành ứng dụng

- **Android (Chrome):** mở trang, bấm "Cài ứng dụng" ở góc dưới, hoặc menu ba chấm, "Cài đặt ứng dụng".
- **iPhone (Safari):** bấm nút Chia sẻ, chọn "Thêm vào MH chính".
- **Máy tính (Chrome, Edge):** bấm biểu tượng cài đặt ở cuối thanh địa chỉ.

Mở trang một lần khi có mạng để trình duyệt lưu bản sao, sau đó dùng được khi mất mạng. Phông chữ Google cũng được lưu ở lần mở đầu tiên có mạng; trước đó trang dùng phông hệ thống.

## Cập nhật

Thay `index.html` bằng bản mới trên GitHub. Lần mở tiếp theo có mạng, ứng dụng tải bản mới ở nền, lần mở sau nữa sẽ dùng bản mới. Muốn xóa sạch bộ nhớ đệm cũ, đổi `cfa-v1` trong `sw.js` thành `cfa-v2`.
