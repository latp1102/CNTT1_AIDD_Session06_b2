# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

| Lệnh đã chạy | Kết quả thực tế |
|---|---|
| `npm test` | 11/11 (tests 11, pass 11, fail 0) |
| `npm run check` | Không đạt (mã thoát 1): test 11/11 pass nhưng `node scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` (hai tên tệp, một đường dẫn route, một tên hàm xử lý) |

## Chỗ sai quy ước

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| `src/routes/checkList.js` | Tên tệp phải chữ thường, nối bằng dấu gạch dưới (Tin 6) | `npm run check` báo sai tên tệp `src/routes/checkList.js`; Tin 6 cũng yêu cầu tệp test theo quy ước này |
| `test/checkList.test.js` | Tên tệp test phải chữ thường, nối bằng dấu gạch dưới (Tin 6) | `npm run check` báo sai tên tệp `test/checkList.test.js` |
| `/devices/checkList` | Đường dẫn route phải chữ thường, nối bằng dấu gạch ngang (Tin 7) | `npm run check` báo sai đường dẫn route `GET /devices/checkList`; xem `src/server.js` |
| `getCheckList` | Tên hàm xử lý route phải bắt đầu bằng `on` (Tin 8) | `npm run check` báo sai tên hàm xử lý `getCheckList`; xem `src/routes/checkList.js` và bảng `routes` trong `src/server.js` |
| `cleanCode` trùng mục đích chuẩn hóa mã với `normalizeCode` | Dùng hàm có sẵn, không viết lại xử lý mã (Tin 4) | Đọc `src/routes/checkList.js` và `src/lib/text.js`; hàm mới tự bỏ khoảng trắng, viết hoa mã thay vì dùng `normalizeCode` |
| `codeOrder` trùng chức năng so sánh/xếp mã với `compareCode` | Dùng hàm có sẵn, không viết lại xử lý mã (Tin 4) | Đọc `src/routes/checkList.js` và `src/lib/text.js`; cả hai hàm đều so sánh mã theo phần chữ rồi phần số |

## Quyết định

Quyết định: Trả lại

Lý do: `npm test` qua 11/11, nhưng `npm run check` phát hiện bốn vi phạm tên: hai tên tệp, đường dẫn route và tên hàm xử lý. Agent còn tự viết `cleanCode` và `codeOrder` dù repo đã có `normalizeCode` và `compareCode` cho các chức năng tương ứng. Cần sửa theo quy ước trước khi nhận thay đổi.
