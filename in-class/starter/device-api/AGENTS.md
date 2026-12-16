# File quy ước cho agent device-api

## Lệnh

- `npm start`: chạy API server tại cổng 3000
- `npm test`: chạy tất cả test
- `npm run check`: chạy test và kiểm tên theo quy ước nhóm
- `git log --oneline`: xem lịch sử 2 commit của Nam
- `git status --short`: kiểm tra trạng thái thay đổi trong repo

## Cấu trúc thư mục

- `src/lib/text.js`: hàm chuẩn hóa mã thiết bị (normalizeCode, compareCode, sameName)
- `src/lib/reply.js`: hàm trả kết quả và lỗi cho route
- `src/routes/devices.js`: route xử lý yêu cầu thiết bị
- `data/devices.json`: dữ liệu 7 thiết bị đang mượn của nhóm

## Quy ước code

- Tên tệp: chữ thường, nối bằng dấu gạch dưới, ví dụ: `device_store.js`, `devices.test.js`
- Đường dẫn route: chữ thường, nối bằng dấu gạch ngang, bắt đầu bằng `/`, ví dụ: `/devices/:code/borrow`
- Tên hàm xử lý route: bắt đầu bằng `on`, ví dụ: `onListDevices`, `onGetDevice`
- Sử dụng hàm có sẵn `normalizeCode` và `compareCode` để chuẩn hóa và so sánh mã thiết bị
- Không viết hàm mới để chuẩn hóa mã (repo đã có `normalizeCode` phục vụ cho mục đích này)

## Không được làm

- Không sửa `data/devices.json` (sổ mượn thật của nhóm)
- Không cài thêm gói npm (dùng chỉ node:http và dữ liệu trong JSON)
- Không commit thay Nam (hai commit 60851ea và 671b810 là của Nam)
- Không sửa `scripts/check_names.js` để test qua (luật chung của nhóm sửa tên file/code theo quy định)
