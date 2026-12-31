# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Chạy npm run server, gửi thử ít nhất bốn dữ liệu sai vào các đường đặt và hủy lịch: sai dạng, để trống, null, thiếu trường. Sau mỗi lần, kiểm máy chủ còn chạy không. Giao agent, dán nguyên dòng lỗi: viết test trượt trước, sau đó sửa mọi đường cùng kiểu lỗi. Gửi lại đúng các dữ liệu trong bảng.` | Agent tái hiện 8 trường hợp trên `POST /api/bookings` và `PATCH /api/bookings/1/cancel` (ghi nhận `SyntaxError` và `TypeError`), thêm 3 test mới vào `tests/safety.api.test.js` (chạy trượt `26 pass / 3 fail`), sau đó tách helper `readJsonBody` và bọc `try/catch` trong `server/index.js` để cả 3 đường đặt/hủy/đổi giờ đều trả `400` tiếng Việt và giữ máy chủ sống (`29/29 pass`). | Đọc diff ở `server/index.js` và `tests/safety.api.test.js`, chạy `npm test` (29/29 pass) và chạy script gửi lại đủ 8 payload trong bảng kèm kiểm tra `/api/health`. |
| 2 | `Toàn bộ các sản phẩm văn bản bắt buộc (bảng tái hiện, ai-log.md, thư mục evidence/, phần giải thích bằng lời) hoàn toàn không có trong repo... xem lai ex02` | Agent bổ sung `README.md` (giải thích nguyên nhân, bảng tái hiện trước/sau), `ai-log.md` theo mẫu `templates/ai-log.md`, và thư mục `evidence/` chứa log tái hiện trước khi sửa, log test và log kiểm tra 8 payload sau khi sửa. | Kiểm tra từng tệp tài liệu đối chiếu với output thực tế trong `evidence/` và chạy lại `npm test` trước khi push lên GitHub. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch / thiếu gì:** Ở lần nộp đầu tiên, agent hoàn thành phần kỹ thuật (viết test trượt trước, sửa code, test pass 29/29) và chỉ tóm tắt bảng tái hiện trong khung chat mà **quên tạo các tệp văn bản bắt buộc trong repo** (`README.md` có bảng tái hiện & giải thích bằng lời, `ai-log.md`, và thư mục `evidence/`).
- **Phát hiện bằng cách nào:** Đối chiếu lại repo đã push với rubric chấm bài và nhận xét đánh giá.
- **Đã xử lý và kiểm lại ra sao:** Bổ sung đầy đủ `README.md`, `ai-log.md`, và `evidence/` (`repro-before.txt`, `test-after.txt`, `payloads-after.txt`) vào repo `ex02/app`, chạy lại `npm test` xác nhận 29/29 test đều qua rồi commit và push lại lên GitHub.
