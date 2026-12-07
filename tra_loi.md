# Trả lời C1

- Dòng `const today = now.toISOString().slice(0, 10);`: `toISOString()` lấy ngày theo giờ UTC, không phải ngày theo giờ máy. Ví dụ ở múi giờ UTC+7, lúc 06:30 ngày 08/12, ngày UTC vẫn là 07/12 nên hàm lọc sai ngày.
- Dòng `return tasks.filter(t => t.due === today);`: Điều kiện chỉ kiểm tra hạn mà không kiểm tra việc đã xong hay chưa. Vì vậy T5 (đã xong) vẫn xuất hiện cùng T2 vào ngày 07/12 nếu ngày được xác định đúng.
