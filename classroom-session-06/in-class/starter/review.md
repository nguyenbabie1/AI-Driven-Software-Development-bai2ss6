# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua). |
| `npm run check` | `# tests 11`, `# pass 11`, `# fail 0`; tiếp theo `node scripts/check_names.js` chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` (`Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`). |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa giữa chừng (camelCase), trái quy ước chữ thường nối bằng dấu `_`. | Tin nhắn 6 (và tin nhắn 11) | Chạy `npm run check` (hoặc `node scripts/check_names.js`), `git status --short`. |
| Tên tệp `test/checkList.test.js` viết hoa giữa chừng (camelCase), trái quy ước chữ thường nối bằng dấu `_`. | Tin nhắn 6 (và tin nhắn 11) | Chạy `npm run check` (hoặc `node scripts/check_names.js`), `git status --short`. |
| Đường dẫn route `GET /devices/checkList` viết hoa giữa chừng, trái quy ước chữ thường nối bằng dấu `-`. | Tin nhắn 7 | Chạy `npm run check`, chạy `git diff src/server.js`. |
| Tên hàm xử lý `getCheckList` không bắt đầu bằng `on` (đồng thời viết ở tệp mới `src/routes/checkList.js` thay vì đặt trong `src/routes/devices.js`). | Tin nhắn 8 | Chạy `npm run check`, đọc `src/routes/checkList.js` và `git diff src/server.js`. |
| Hàm `cleanCode` viết mới trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã với hàm `normalizeCode` đã có trong `src/lib/text.js`. | Tin nhắn 4 (cập nhật đường dẫn và tên hàm ở tin nhắn 10, commit `671b810`) | Đọc `src/routes/checkList.js`, `src/lib/text.js` và `git show 671b810`. |
| Hàm `codeOrder` viết mới trong `src/routes/checkList.js` trùng chức năng xếp mã với hàm `compareCode` đã có trong `src/lib/text.js`. | Tin nhắn 4 (cập nhật đường dẫn ở tin nhắn 10, commit `671b810`) | Đọc `src/routes/checkList.js` và `src/lib/text.js`. |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11 nhưng lệnh kiểm đầy đủ `npm run check` chưa đạt do 4 lỗi vi phạm quy ước đặt tên (tệp, đường dẫn route, tên hàm xử lý). Ngoài ra, agent tự viết lại hai hàm `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`.
