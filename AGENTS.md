# Quy ước dự án Đặt phòng họp

## 1. Nền tảng & Hạ tầng
- **Frontend:** Dùng React và Vite (cổng dev `5190`, proxy `/api` sang backend).
- **Backend API:** Chạy trên cổng `5191` (`http://localhost:5191`).

## 2. Giao diện (UI)
- **Màu chính:** `#b3121b` (biến CSS `--primary` trong `src/styles.css`).
- **Định dạng ngày:** Hiển thị dạng `"Thứ Hai, 14/12"` (`<Thứ>, dd/mm`).
- **Xác nhận thao tác:** Không dùng `window.confirm()` / `confirm()`; dùng nút xác nhận nội tuyến trên giao diện.

## 3. Dữ liệu & Hợp đồng API
- **Hủy lịch (Soft delete):** Không xóa dòng trong bảng `bookings`; cập nhật cột `cancelled_at` bằng thời điểm hủy (ISO 8601).
- **Trùng giờ đặt phòng:** Nếu cùng phòng (`room_id`), cùng ngày và giao khung giờ với lịch chưa hủy (`cancelled_at IS NULL`), API trả về mã HTTP `409`.
- **Toàn vẹn dữ liệu phòng:** Không được xóa phòng (`rooms`) đã từng có lịch đặt trong bảng `bookings` (kể cả lịch đã hủy).
