# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Nguyễn Việt Nam
- Lớp: CNTT4
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không dùng Antigravity; làm trên Cursor (hỏi đáp + viết tài liệu theo đúng lời giao brainstorm.txt / plan.txt)
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc AGENTS.md, docs/api.md, handleListTasks, data/tasks.json. Hỏi: "Hà và chị Linh cần tìm và lọc để làm gì trên app?" | Câu mở | Hà: App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong docs/api.md, tên tham số các bạn đặt, nhớ ghi vào bảng đó. | Lời Hà |
| 2 | "Ô tìm tìm theo trường nào, và có cần bỏ dấu / không phân biệt hoa thường không?" | Lựa chọn | Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. | Lời chị Linh |
| 3 | "Nút lọc gồm những gì? Kết hợp nhiều nút thì AND hay OR?" | Lựa chọn | Hà: Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn "từ ngày ... đến ngày ...". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. | Lời Hà |
| 4 | "Khi ô tìm rỗng hoặc không có kết quả, và khi gửi tham số lạ, server nên làm gì?" | Lựa chọn | Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. Không tìm thấy gì thì trả mảng rỗng. Gửi tham số mà server không hiểu thì báo lỗi giúp mình (đừng lờ đi như hôm trước). | Lời Hà |
| 5 | Ba cách: (1) thêm q, assignee_id, due_from, due_to vào GET /tasks; (2) endpoint mới /tasks/search; (3) app lọc phía client. Đề xuất cách 1. Chọn cách nào? | Cách làm | Cách 1. | Đồng ý đề xuất |
| 6 | Trình bày lại: tham số q (tìm title, không dấu, trim), assignee_id, done (đã có), due_from/due_to (bỏ việc due_date=null), tham số lạ → 400 INVALID_QUERY, không sort/phân trang. "Điều gì sai hoặc còn thiếu?" | Trình bày lại | Đúng rồi. Chị Linh: Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay. | Lời chị Linh |
| 7 | Đã ghi docs/specs/task-search-filter.md; dừng, chưa lập plan. | Khác | (chưa trả lời duyệt; chuyển sang chặng 3) | Mình quyết (duyệt sau khi check.mjs) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Tìm theo một phần tên việc; không dấu, không phân biệt hoa thường, bỏ khoảng trắng thừa (lời Hà, lời chị Linh).
- Tham số tìm tên là `q`; lọc thêm `assignee_id`, `due_from`, `due_to`; giữ `done` như hiện nay (đề xuất của agent mình đồng ý; Hà cho đặt tên tham số).
- Nhiều bộ lọc cùng lúc: kết quả phải thỏa hết (AND) (lời Hà).
- `q=` rỗng → trả cả danh sách; không có kết quả → `[]` (lời Hà).
- Việc `due_date = null` không nằm trong khoảng hạn (lời chị Linh).
- Tham số không hỗ trợ → HTTP 400 `INVALID_QUERY` (lời Hà).
- Chưa làm sắp xếp và chia trang; thứ tự giữ như hiện nay (lời chị Linh).
- Mở rộng `GET /tasks` thay vì endpoint mới (đề xuất của agent mình đồng ý).

## 3. Duyệt spec

- Tên tệp spec: docs/specs/task-search-filter.md
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 7/7 mục đạt.
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự sửa tay (AI-0): bổ sung tiêu chí khoảng trắng thừa `q=%20đăng%20nhập%20`, tiêu chí kết hợp `q`+`done`, và ghi rõ từng `#id` trên dữ liệu `data/tasks.json`.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: docs/plans/task-search-filter.md
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt.
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Bản đầu Task 2 gộp cả parse + filter + api.md; tách thành Task 2 (parse/chuẩn hoá), Task 3 (lọc trong handleListTasks), Task 4 (cập nhật docs/api.md + kiểm kết hợp). Mỗi task có Run/Expected cụ thể.
- Nâng cao: đã tự viết `docs/own-plan.md` (3 task) trước plan của agent, rồi so sánh trong `PLAN_COMPARISON.md`.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 7 | 0 | không |
| Plan | 2 | 0 | không |
