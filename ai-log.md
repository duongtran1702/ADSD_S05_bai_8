# Nhật ký giao việc — S05 Bài 08

- Họ tên: Trần Trí Dương
- Lớp: CNTT1
- Ngày làm: 11/12/2026

## 0. Bảng số lịch đúng của 3 phòng (từ `npm run show:bookings`)

| Phòng | Ngày 14/12/2026 | Ngày 15/12/2026 |
|---|---|---|
| Phòng Sen (`id = 1`) | 1 (`#1 Họp nhóm tuần`) | 0 |
| Phòng Trúc (`id = 2`) | 1 (`#3 Phỏng vấn`) | 0 |
| Phòng Mai (`id = 3`) | 0 | 1 (`#2 Demo cho khách`) |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Thêm ô chọn ngày (mặc định `2026-12-14`) và nhãn `<số> lịch hôm nay` (kể cả `0`) trên mỗi thẻ phòng ở màn "Phòng họp". Phạm vi chỉ sửa `server/index.js` (mở rộng `GET /api/rooms?date=YYYY-MM-DD` đếm các lịch có `cancelled_at IS NULL`) và `src/Rooms.jsx`. Không sửa `BookingForm.jsx`, `MyBookings.jsx`, `db.js`, không thêm ảnh, bộ lọc hay tính năng khác. Nêu cách làm trước khi sửa. | Đề xuất phương án thêm `COUNT(b.id) AS bookingCount` theo `?date=` ở `GET /api/rooms` và ô `<input type="date">` + nhãn `{room.bookingCount ?? 0} lịch hôm nay` trong `src/Rooms.jsx`. | Đối chiếu đúng phạm vi, không đụng các màn hình khác. |
| 2 | Đồng ý cách làm trên, tiến hành sửa `server/index.js` và `src/Rooms.jsx`. | Đã cập nhật `server/index.js`, `src/Rooms.jsx` và chạy `npm run build` thành công. | Kiểm tra `GET /api/rooms?date=2026-12-14` (`1, 1, 0`), `2026-12-15` (`0, 0, 1`), hủy lịch #1 (còn `0, 1, 0`), đặt thêm lịch mới (lên `1, 1, 0`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch.
- Phát hiện bằng cách nào: Đối chiếu trực tiếp với bảng số liệu gốc, sau đó hủy lịch #1 (`Phòng Sen` giảm từ `1` xuống `0`) và đặt thêm 1 lịch mới cho `Phòng Sen` ngày `14/12` (`Phòng Sen` tăng từ `0` lên `1`), đồng thời `npm run build` pass 0 lỗi.
- Đã xử lý và kiểm lại ra sao: Đã xác nhận đủ 4 quy tắc nghiệp vụ.
