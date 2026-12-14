# Quy ước dự án device-api

## Lệnh

- Chạy API (mặc định http://localhost:3000/devices): `npm start`
- Chạy toàn bộ test: `npm test`
- Chạy kiểm đầy đủ (test và kiểm tên theo quy ước): `npm run check`
- Chỉ kiểm quy ước đặt tên: `node scripts/check_names.js`

## Cấu trúc thư mục

- `src/server.js`: khởi tạo HTTP server (`createServer`) và bảng khai báo `routes`.
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm dùng chung cho mã thiết bị và tên người (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON và đọc thân yêu cầu (`reply`, `replyError`, `readBody`).
- `scripts/check_names.js`: script kiểm quy ước tên tệp, đường dẫn route và tên hàm xử lý.
- `data/devices.json`: sổ mượn thiết bị thật của nhóm.
- `test/start_server.js`: mở API trên bản sao dữ liệu tạm cho `test/devices.test.js` và `test/text.test.js`.

## Quy ước code

- Tên tệp chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js` (không dùng camelCase hay dấu gạch ngang).
- Đường dẫn route chữ thường, nối bằng dấu gạch ngang `-`, ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng); khai báo trong bảng `routes` của `src/server.js`, đặt đường dẫn cố định trước đường dẫn có `:code`.
- Hàm xử lý route viết trong `src/routes/devices.js`, đặt tên bắt đầu bằng `on`, ví dụ `onListDevices`.
- Chuẩn hóa mã, xếp mã và so tên người phải gọi hàm có sẵn trong `src/lib/text.js`: `normalizeCode`, `compareCode`, `sameName` (không viết hàm mới trùng chức năng).
- Trả kết quả gọi `reply` (`{ "ok": true, "data": ... }`), trả lỗi gọi `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.

## Không được làm

- Không sửa tay hoặc để code thử ghi vào `data/devices.json`: đây là sổ mượn thật của nhóm (test đã tự chép dữ liệu ra thư mục tạm qua `test/start_server.js`).
- Không sửa `scripts/check_names.js` cho qua lỗi: đây là luật chung của nhóm, sai tên thì sửa mã nguồn.
- Không cài thêm gói npm: dự án dùng Node thuần (`node:http`, `node:fs`, `node:test`).
- Không tự `git commit`: Nam đọc diff kiểm tra xong mới commit.
