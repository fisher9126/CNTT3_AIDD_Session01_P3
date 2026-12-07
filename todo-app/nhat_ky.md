# Nhật ký phản biện báo cáo tuần

Commit đầu tiên `1b0b564` lưu nguyên trạng bản agent giao trước khi sửa. Không sửa tệp test. Bằng chứng lỗi được chạy trên bản này; bằng chứng sau sửa được chạy trước commit cuối.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/report.js` dòng 3 | Giữ | Mục tiêu báo cáo đúng yêu cầu của chị Linh; không mở rộng phạm vi. | `node thu_bao_cao.js` sau sửa in đủ tổng số, số xong, quá hạn, chưa có hạn và việc gần nhất. |
| `src/report.js` dòng 6–8 | Giữ | Giữ cách đếm việc đã xong và chưa có hạn, đồng thời tái sử dụng hàm `overdue` thay vì lặp logic. | Lệnh kiểm tra trực tiếp sau sửa cho kết quả `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`. |
| `src/report.js` dòng 9 bản agent giao (`tasks.sort(...)`) | Loại bỏ | Đây là đề xuất không nhận: sắp xếp trực tiếp danh sách gốc làm thay đổi thứ tự lịch sử; đồng thời gọi `localeCompare` trên hạn `null` khiến báo cáo lỗi. | Trước sửa, lệnh `node -e` với các việc có hạn cho thấy thứ tự đổi từ `T1,T2,T3` thành `T1,T3,T2`; `node thu_bao_cao.js` dừng với `TypeError: Cannot read properties of null (reading 'localeCompare')`. |
| `src/report.js` dòng 9–10 | Sửa | Chỉ chọn việc chưa xong có hạn từ hôm nay trở đi, rồi sắp xếp tập ứng viên tạo bởi `filter` để không sửa mảng gốc; giá trị `null` không còn đi vào `localeCompare`. | Sau sửa, `node thu_bao_cao.js` chạy hết và in `Trước: T1,T2,T3,T4` cùng `Sau: T1,T2,T3,T4`; kiểm tra trực tiếp xác nhận hạn `null`, việc đã xong và trường hợp không có việc phù hợp. |
| `src/filters.js` dòng 9 | Sửa | Việc đến hạn hôm nay chưa phải quá hạn; chỉ ngày trước hôm nay mới được tính. | Trước sửa, `npm test` có 2/4 test thất bại: bộ lọc trả `T1,T2` thay vì `T1`, tiêu đề đếm 2 thay vì 1. Sau sửa, `npm test` đạt 4/4. |
| `src/report.js` dòng 12 | Giữ | Giữ định dạng báo cáo có đủ các trường và cụm “Gần nhất” theo yêu cầu; lỗi nằm ở dữ liệu đầu vào và cách chọn việc, không nằm ở chuỗi kết quả. | `node thu_bao_cao.js` sau sửa in `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`. |

## Kiểm tra cuối

- `npm test`: 4 test đạt, 0 thất bại.
- `node thu_bao_cao.js`: chạy thành công; thứ tự danh sách trước và sau giống nhau.
- Kiểm tra trực tiếp bằng `node -e`: số liệu, hạn hôm nay, hạn `null`, loại việc đã xong, trường hợp không có việc phù hợp và không thay đổi danh sách đều đạt.
- `git diff --check`: không phát hiện lỗi khoảng trắng.
