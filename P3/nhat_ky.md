# Nhật ký rà soát báo cáo tuần (`todo-app`)

- Commit bản agent giao: `2e3c1d4` (`chore: commit ban agent giao truoc khi ra soat`)
- Commit bản đã sửa: `8e7b2f3` (`fix: sua dieu kien qua han va tranh dot bien mang khi lap bao cao tuan`)

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/filters.js` dòng 9 | Sửa | Dùng `t.due <= today` khiến việc đến hạn đúng hôm nay (`T2`, `due: '2026-12-07'`) bị tính nhầm là quá hạn; cần kiểm tra `t.due && t.due < today`. | Trước sửa, `npm test` fail 2/4 (`filters.test.js:7` ra `'T1,T2'` thay vì `'T1'`; `render.test.js:6` ra `'Việc của nhóm · 2 quá hạn'`). Sau sửa, `npm test` pass 4/4. |
| `src/report.js` dòng 9-10 | Sửa | `tasks.sort((a, b) => a.due.localeCompare(b.due))` vừa lỗi khi `T4` có `due: null`, vừa đột biến mảng `tasks` gốc (vi phạm yêu cầu màn hình lịch sử giữ danh sách gốc). Đã đổi sang lọc `tasks.filter(t => !t.done && t.due && t.due >= today)` trước rồi mới `.sort(...)` và lấy `candidates[0]`. | Trước sửa, `node thu_bao_cao.js` lỗi tại `src/report.js:9`: `TypeError: Cannot read properties of null (reading 'localeCompare')`. Sau sửa, `node thu_bao_cao.js` in `Trước: T1,T2,T3,T4`, `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`, `Sau: T1,T2,T3,T4`. |
| `src/report.js` dòng 5-8 | Giữ | Dùng `todayLocal(now)` theo giờ địa phương, đếm `done`, tái sử dụng `overdue(tasks, now)` và đếm `noDue` bằng `.filter()` không đột biến mảng gốc. | Sau khi sửa `overdue`, `node thu_bao_cao.js` trả về đúng `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1`. |
| `src/report.js` dòng 11-12 | Giữ | Có fallback `'không có'` khi không có việc sắp tới và định dạng đủ 5 thông tin chị Linh yêu cầu. | `node thu_bao_cao.js` và `node src/app.js` đều in đúng chuỗi `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`. |
| `src/app.js` dòng 1-6 | Giữ | Gọi `renderTitle(tasks, now)` và `weeklyReport(tasks, now)` gọn, không có phần ngoài phạm vi. | `node src/app.js` thoát mã 0, in `Việc của nhóm · 1 quá hạn` và dòng báo cáo tuần. |
| `src/render.js` dòng 1-6, `src/tasks.js` dòng 1-10 | Giữ | `renderTitle` dùng `overdue`, `markDone` dùng `list.map` giữ nguyên danh sách gốc; các tệp test không bị sửa. | `npm test` pass 4/4 (`filters.test.js`, `render.test.js`, `tasks.test.js`). |
