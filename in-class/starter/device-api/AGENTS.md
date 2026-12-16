# Quy ước dự án device-api

## Lệnh

- `npm run check`: chạy toàn bộ test và kiểm quy ước đặt tên
- `npm test`: chạy các tệp test trong `test/*.test.js`
- `node scripts/check_names.js`: kiểm riêng quy ước tên tệp, route và hàm xử lý
- `npm start`: chạy API tại cổng `3000` (xem thử `GET /devices`)

## Cấu trúc thư mục

- `src/server.js`: khởi tạo server `http`, khai báo bảng `routes` và `createServer`
- `src/routes/devices.js`: các hàm xử lý route cho `/devices`
- `src/store/device_store.js`: `readDevices`, `writeDevices` đọc/ghi dữ liệu thiết bị
- `src/lib/text.js`: `normalizeCode`, `compareCode`, `sameName` xử lý mã và tên
- `src/lib/reply.js`: `reply`, `replyError`, `readBody` xử lý JSON yêu cầu và phản hồi
- `data/devices.json`: sổ mượn thiết bị thật của nhóm (7 thiết bị)
- `scripts/check_names.js`: script kiểm tra tên tệp, đường dẫn route và hàm xử lý
- `test/start_server.js`: `startServer` chép dữ liệu ra thư mục tạm để chạy test

## Quy ước code

- Tên tệp mã nguồn và test: chữ thường, nối bằng dấu gạch dưới, ví dụ `device_store.js`, `devices.test.js`
- Đường dẫn route: chữ thường, nối bằng dấu gạch ngang, bắt đầu bằng `/`, ví dụ `/devices/:code/borrow`
- Hàm xử lý route: đặt tên `on` + việc (ví dụ `onListDevices`), khai báo trong bảng `routes` ở `src/server.js`
- Xử lý mã và tên: dùng `normalizeCode` (chuẩn hóa mã), `compareCode` (xếp mã, `LT-2` trước `LT-10`), `sameName` trong `src/lib/text.js`, không viết lại hàm mới
- Phản hồi JSON: gọi `reply` (`{ "ok": true, "data": ... }`) và `replyError` (`{ "ok": false, "code", "message" }`) trong `src/lib/reply.js`

## Không được làm

- Không sửa `data/devices.json` hoặc để code ghi vào tệp này khi chạy thử (đây là sổ mượn thật của nhóm; test đã chép ra thư mục tạm)
- Không sửa `scripts/check_names.js` để lách lỗi kiểm tên (luật chung của nhóm: sai tên thì sửa tên trong mã)
- Không cài thêm gói npm ngoài (dự án dùng Node thuần `node:http` và tệp JSON)
- Không tự ý `git commit` thay cho người giao việc (Nam đọc diff rồi mới tự commit)
