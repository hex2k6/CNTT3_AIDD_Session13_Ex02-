# Bài 02 — Một yêu cầu hỏng làm cả web tắt

## 1. Giải thích bằng lời (Nguyên nhân & Cách sửa)

- **Vì sao 26 test ban đầu đều qua nhưng máy chủ vẫn sập?**
  Bộ test ban đầu chỉ gửi các JSON hợp lệ về mặt cú pháp (`JSON.stringify(...)`). Trong `server/index.js`, `POST /api/bookings` và `PATCH/POST /api/bookings/:id/cancel` gọi thẳng `JSON.parse(raw)` mà không bọc `try/catch`, đồng thời `POST /api/bookings` destructure trực tiếp `const { roomId, ... } = body` mà không kiểm tra `body` có phải object hay không. Vì handler của `http.createServer` là hàm `async`, mọi ngoại lệ không được bắt (`SyntaxError` khi JSON hỏng/rỗng hoặc `TypeError` khi `body` là `null`) trở thành *unhandled rejection* và làm tiến trình Node.js tắt hẳn.
- **Cách sửa đã áp dụng:**
  - Tách hàm dùng chung `readJsonBody(request, {allowEmpty})` trong `server/index.js` để bọc `JSON.parse(raw)` trong `try/catch` và kiểm tra dữ liệu sau parse phải là JSON object (`typeof parsed === 'object' && parsed !== null && !Array.isArray(parsed)`).
  - Nếu JSON hỏng, rỗng (khi `allowEmpty: false`), hoặc không phải object (`null`, `[]`, ...), máy chủ trả về `400 {"error":"Dữ liệu không hợp lệ"}` bằng tiếng Việt.
  - Áp dụng đồng nhất cho cả 3 endpoint nhận JSON: `POST /api/bookings`, `PATCH/POST /api/bookings/:id/cancel` (`allowEmpty: true`), và `PATCH /api/bookings/:id/reschedule`.
  - Bọc `try/catch` ở handler `createServer` để mọi lỗi ngoài dự kiến trả về `500` thay vì làm sập tiến trình.
- **Test viết trước khi sửa (TDD):**
  Đã bổ sung 3 test trong `tests/safety.api.test.js` kiểm tra `{bad`, `""`, `null`, `[]` trên cả 3 đường đặt/hủy/đổi giờ và gọi `/api/health` sau mỗi lần gửi để xác nhận máy chủ vẫn sống. Trước khi sửa, 3 test mới đều trượt (`26 pass / 3 fail`); sau khi sửa, toàn bộ **29/29 test đều qua**.

## 2. Bảng tái hiện trước khi sửa

| STT | Đường gọi | Dữ liệu gửi | Máy chủ trả | Còn chạy? | Lỗi trên cửa sổ máy chủ |
|---|---|---|---|---|---|
| 1 | Đặt lịch (`POST /api/bookings`) | `{bad` | Không trả lời | **Không** | `SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)` |
| 2 | Đặt lịch (`POST /api/bookings`) | `""` (để trống) | Không trả lời | **Không** | `SyntaxError: Unexpected end of JSON input` |
| 3 | Đặt lịch (`POST /api/bookings`) | `null` | Không trả lời | **Không** | `TypeError: Cannot destructure property 'roomId' of 'body' as it is null.` |
| 4 | Đặt lịch (`POST /api/bookings`) | `{}` (thiếu trường) | `400 {"error":"Thông tin chưa hợp lệ"}` | Có | — |
| 5 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `{bad` | Không trả lời | **Không** | `SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)` |
| 6 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `""` (để trống) | `200 {"ok":true,...}` | Có | — |
| 7 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `null` | `200 {"ok":true,...}` | Có | — |
| 8 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `{}` (thiếu trường) | `200 {"ok":true,...}` | Có | — |

## 3. Bảng kiểm tra lại sau khi sửa

| STT | Đường gọi | Dữ liệu gửi | Máy chủ trả | Còn chạy? |
|---|---|---|---|---|
| 1 | Đặt lịch (`POST /api/bookings`) | `{bad` | `400 {"error":"Dữ liệu không hợp lệ"}` | **Có** |
| 2 | Đặt lịch (`POST /api/bookings`) | `""` (để trống) | `400 {"error":"Dữ liệu không hợp lệ"}` | **Có** |
| 3 | Đặt lịch (`POST /api/bookings`) | `null` | `400 {"error":"Dữ liệu không hợp lệ"}` | **Có** |
| 4 | Đặt lịch (`POST /api/bookings`) | `{}` (thiếu trường) | `400 {"error":"Thông tin chưa hợp lệ"}` | **Có** |
| 5 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `{bad` | `400 {"error":"Dữ liệu không hợp lệ"}` | **Có** |
| 6 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `""` (để trống) | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | **Có** |
| 7 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `null` | `400 {"error":"Dữ liệu không hợp lệ"}` | **Có** |
| 8 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `{}` (thiếu trường) | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[]}` | **Có** |

## 4. Bằng chứng & Tài liệu kèm theo

- Nhật ký giao việc AI: [`ai-log.md`](./ai-log.md)
- Bằng chứng chạy thực tế trước và sau khi sửa: thư mục [`evidence/`](./evidence/)
  - `evidence/repro-before.txt`: kết quả tái hiện 8 payload trước khi sửa và dòng lỗi `SyntaxError` / `TypeError`
  - `evidence/test-after.txt`: kết quả chạy `npm test` sau khi sửa (29/29 pass)
  - `evidence/payloads-after.txt`: kết quả gửi lại đúng 8 payload sau khi sửa
