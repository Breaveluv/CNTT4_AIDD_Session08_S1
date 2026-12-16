# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Nguyễn Việt Nam
- Lớp: CNTT4
- Agent báo (chép một câu từ `agent-session.txt`): Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay.
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 11/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| spec dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" | `sed -n 7p docs/specs/sort-tasks.md` → "Là người dùng app..." |
| spec tiêu chí 1–2 (thiếu việc #4 due_date null) | Dữ liệu | Sửa | `data/tasks.json` có #4 `due_date: null` nhưng tiêu chí chỉ liệt kê 5 việc; đề xuất null xếp cuối, chờ chị Linh duyệt | `node -e "..."` / đọc `data/tasks.json` → #4 null; tiêu chí cũ: `#1,#2,#5,#3,#6` |
| spec tiêu chí 3 (thứ tự tên sai) | Dữ liệu | Sửa | Agent ghi `#2,#1,#3,#5,#6,#4` nhưng `localeCompare('vi')` cho `#2,#1,#4,#3,#5,#6` | `node -e "console.log([...require('./data/tasks.json')].sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(x=>x.id))"` → `2,1,4,3,5,6` |
| spec thiếu sort sai / kèm done | Yêu cầu | Sửa | Hà dặn sort sai báo lỗi như done=maybe và app hay gọi kèm done=false; bản agent không có tiêu chí | `cat ../agent-session.txt` → "Gửi sort sai thì báo lỗi... App hay gọi kèm done=false" |
| plan Task 1 Expected `1,2,5,3,6` | Dữ liệu | Giữ | Đúng với tập việc có hạn (lệnh filter `x.due_date`); giữ làm kiểm hàm so sánh hạn | `node scripts/try-request.js GET /tasks` và đọc due_date → #1,#2,#5,#3,#6 có hạn |
| plan Task 2 Expected "chạy ổn là xong" | Đối chiếu | Sửa | Câu mơ hồ, không so được với id việc; thay bằng HTTP 200 và đúng `#1,#2,#5,#3,#6,#4` | `grep -n "Expected" docs/plans/sort-tasks.md` → dòng cũ "chạy ổn là xong" |
| plan Task 2 gộp quá nhiều + Task 3 "toàn bộ" | Đối chiếu | Sửa | Một task làm hạn+tên+lỗi+api; Task 3 tên "Kiểm tra lại toàn bộ" và không có Run cụ thể → tách 4 task, mỗi task một Run/Expected | `grep -n "### Task\\|Run:\\|toàn bộ\\|đảm bảo" docs/plans/sort-tasks.md` |
| mã `INVALID_QUERY` sẵn có cho done | Mã | Giữ | Pattern lỗi tham số đã có ở `handleListTasks`; plan/spec mới dùng lại mã này cho `sort` sai là hợp lý | `git grep -n "INVALID_QUERY" src` → `src/routes/tasks.js:11` |
