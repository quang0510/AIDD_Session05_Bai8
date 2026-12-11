# Bài tập 08 – Số lịch trong ngày trên màn Phòng họp

## 1. Bảng đối chiếu số lịch đúng (từ `npm run show:bookings`)

Dữ liệu gốc ban đầu trong `server/data.db`:

| id | room_id | Phòng | owner | title | date | start_time | end_time | cancelled_at |
|---:|---:|---|---|---|---|---|---|---|
| 1 | 1 | Phòng Sen | Nam | Họp nhóm tuần | 2026-12-14 | 09:00 | 10:00 | `null` |
| 2 | 3 | Phòng Mai | Nam | Demo cho khách | 2026-12-15 | 14:00 | 15:30 | `null` |
| 3 | 2 | Phòng Trúc | Hà | Phỏng vấn | 2026-12-14 | 13:30 | 14:30 | `null` |

Bảng số lịch **chưa hủy** (`cancelled_at IS NULL`) của 3 phòng trong ngày 14/12/2026 và 15/12/2026:

| Phòng | Ngày 14/12/2026 | Ngày 15/12/2026 |
|---|---:|---:|
| Phòng Sen (id 1) | 1 | 0 |
| Phòng Trúc (id 2) | 1 | 0 |
| Phòng Mai (id 3) | 0 | 1 |

---

## 2. Lời giao có phạm vi cho Agent

> **Bối cảnh:** Trong `starter-booking-app`, màn "Phòng họp" (`src/Rooms.jsx`) hiện chưa có ô chọn ngày và nhãn số lịch trong ngày của từng phòng.
>
> **Phạm vi thực hiện:**
> - Chỉ bổ sung vào màn "Phòng họp" (`src/Rooms.jsx`) và CSS tương ứng (`src/styles.css`):
>   1. Một ô chọn ngày (`<input type="date">`) mặc định là `2026-12-14` (14/12/2026).
>   2. Trên mỗi thẻ phòng, hiển thị số lịch **chưa hủy** của ngày đang chọn, hiển thị cả khi bằng `0` (ví dụ: `0 lịch trong ngày`, `1 lịch trong ngày`).
>
> **Nguồn dữ liệu:**
> - Dùng dữ liệu thật từ API sẵn có `GET /api/rooms` và `GET /api/bookings` (endpoint này đã lọc sẵn `WHERE b.cancelled_at IS NULL` cho tất cả người đặt).
>
> **Phần không được đụng:**
> - Không sửa `server/index.js`, `server/db.js`, `src/BookingForm.jsx`, `src/MyBookings.jsx`, `src/main.jsx`.
> - Không thêm ảnh phòng, không thêm bộ lọc sức chứa/tìm kiếm, không thêm tính năng nào ngoài yêu cầu trên.
>
> **Yêu cầu trước khi sửa:**
> - Nêu rõ phương án thiết kế (file sẽ sửa, cách lấy dữ liệu và cách đếm theo ngày) để tôi duyệt trước khi sửa mã.

---

## 3. Đề xuất của Agent & Quyết định chọn phương án

- **Đề xuất của Agent:**
  - Không cần thêm API mới vì `GET /api/bookings` (không truyền `?owner=`) đã trả về toàn bộ lịch chưa hủy (`cancelled_at IS NULL`) của mọi người dùng kèm `roomId` và `date`.
  - Trong `src/Rooms.jsx`: thêm state `selectedDate` mặc định `'2026-12-14'`, gọi song song `GET /api/rooms` và `GET /api/bookings` bằng `Promise.all`, gom nhóm đếm số lịch theo `roomId` cho `booking.date === selectedDate`, mặc định `0` nếu không có lịch.
  - Trong `src/styles.css`: thêm style gọn cho thanh tiêu đề + ô chọn ngày (`.rooms-toolbar`, `.rooms-date-picker`) và nhãn số lịch (`.room-booking-count`).
- **Quyết định:** Chấp thuận phương án vì giữ nguyên backend và các màn hình khác, đúng phạm vi tối thiểu và dùng dữ liệu thật 100%.

---

## 4. Nhật ký giao việc (theo mẫu `templates/ai-log.md`)

### 4.1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | *(Lời giao ở Mục 2: nêu rõ phạm vi `Rooms.jsx` + `styles.css`, nguồn dữ liệu `/api/bookings`, phần không được đụng, yêu cầu nêu cách làm trước khi sửa)* | Đề xuất phương án dùng `Promise.all` gọi `/api/rooms` và `/api/bookings`, đếm theo `selectedDate` mặc định `2026-12-14`, không sửa backend hay các màn khác. | Đối chiếu với `server/index.js` thấy `GET /api/bookings` đã có `WHERE b.cancelled_at IS NULL`, phù hợp nên cho thực hiện. |
| 2 | Đồng ý phương án trên, tiến hành sửa `src/Rooms.jsx` và `src/styles.css`. | Sửa xong `src/Rooms.jsx` và `src/styles.css`, chạy `npm run build` thành công. | Chạy `npm run server` + `npm run dev` tại `http://localhost:5190`, kiểm tra số lịch ngày 14/12, 15/12, hủy 1 lịch và đặt thêm 1 lịch. |

### 4.2. Kết quả kiểm tra thực tế trên trình duyệt (`http://localhost:5190`)

| Bước kiểm tra | Phòng Sen | Phòng Trúc | Phòng Mai | So với kỳ vọng |
|---|---:|---:|---:|---|
| 1. Mặc định mở màn "Phòng họp" (`14/12/2026`) | 1 lịch trong ngày | 1 lịch trong ngày | 0 lịch trong ngày | Khớp 100% bảng gốc |
| 2. Đổi ô chọn ngày sang `15/12/2026` | 0 lịch trong ngày | 0 lịch trong ngày | 1 lịch trong ngày | Khớp 100% bảng gốc |
| 3. Hủy lịch `"Họp nhóm tuần"` (Phòng Sen, 14/12) ở "Lịch của tôi", quay lại "Phòng họp" (`14/12/2026`) | 0 lịch trong ngày | 1 lịch trong ngày | 0 lịch trong ngày | Khớp (Phòng Sen giảm 1 -> 0) |
| 4. Đặt thêm `"Họp kiểm thử"` (Phòng Mai, 14/12, 10:00–11:00) ở "Đặt phòng", quay lại "Phòng họp" (`14/12/2026`) | 0 lịch trong ngày | 1 lịch trong ngày | 1 lịch trong ngày | Khớp (Phòng Mai tăng 0 -> 1) |

Kiểm tra lại bằng `npm run show:bookings` sau bước 4:
- Lịch `id = 1` (`Phòng Sen`, `2026-12-14`) có `cancelled_at = '2026-12-11T02:54:42.268Z'` (không còn được tính).
- Lịch mới `id = 4` (`Phòng Mai`, `2026-12-14`, `10:00–11:00`) có `cancelled_at = null` (đã được tính).

### 4.3. Một chỗ lệch hoặc sự cố môi trường đã gặp

- **Lệch gì:** Không có lỗi logic ở code mới, nhưng khi mở `http://localhost:5190` lần đầu thì thấy phiên bản cũ không có ô chọn ngày và không có nhãn số lịch.
- **Phát hiện bằng cách nào:** Khi chạy `npm run server` và `npm run dev` bị lỗi `EADDRINUSE` trên cổng `5191`/`5190`; kiểm tra tiến trình thấy `ex04/app` vẫn đang chạy nền chiếm hai cổng này.
- **Đã xử lý và kiểm lại ra sao:** Tắt các tiến trình cũ của `ex04/app`, khởi động lại `npm run server` và `npm run dev` trong `starter-booking-app`, sau đó chạy đủ 4 bước kiểm tra trên trình duyệt và xác nhận tất cả đều khớp bảng đối chiếu, không có lỗi console hay lỗi mạng.
