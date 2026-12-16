# Spec: tìm kiếm và lọc GET /tasks

Ngày: 16/12/2026 · Người viết: agent (sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là thành viên nhóm dùng app Todo, mình muốn tìm theo một phần tên việc và lọc theo người phụ trách / trạng thái xong / khoảng hạn, để mở màn hình "Việc của nhóm" là thấy đúng việc cần xem (ví dụ việc của từng người có hạn trong tuần họp).

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi). Thứ tự việc giữ như danh sách hiện nay (theo số việc tăng dần trong kết quả lọc).
1. Không thêm tham số mới: `node scripts/try-request.js GET /tasks` → HTTP 200, việc #1, #2, #3, #4, #5, #6.
2. Tìm có dấu, chữ thường: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5.
3. Tìm không dấu, chữ thường: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5.
4. Tìm không dấu, chữ hoa (Caps Lock): `node scripts/try-request.js GET "/tasks?q=DANG NHAP"` → HTTP 200, việc #1, #5.
5. Khoảng trắng thừa đầu/cuối/giữa: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20nhap%20"` → HTTP 200, việc #1, #5.
6. Tham số tìm rỗng: `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, việc #1, #2, #3, #4, #5, #6.
7. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=xyzkhongco"` → HTTP 200, mảng rỗng `[]`.
8. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1, #5.
9. Kết hợp tìm và người phụ trách: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=3"` → HTTP 200, việc #1, #5.
10. Kết hợp tìm không dấu và trạng thái chưa xong: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"` → HTTP 200, việc #5.
11. Kết hợp người phụ trách và chưa xong: `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false"` → HTTP 200, việc #2, #3.
12. Lọc khoảng hạn (việc null không tính): `node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14"` → HTTP 200, việc #1, #2, #3, #5 (không có #4 vì `due_date` null).
13. Khoảng hạn không khớp ai: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-25"` → HTTP 200, mảng rỗng `[]`.
14. Chỉ `due_from`: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, việc #3, #6.
15. Chỉ `due_to`: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, việc #1, #2.
16. Kết hợp nhiều bộ lọc (tìm + hạn + chưa xong): `node scripts/try-request.js GET "/tasks?q=dang&done=false&due_from=2026-12-01&due_to=2026-12-31"` → HTTP 200, việc #5.
17. `assignee_id` rỗng được bỏ qua như chưa lọc: `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 200, việc #1, #2, #3, #4, #5, #6.
18. Tham số lạ (không hỗ trợ): `node scripts/try-request.js GET "/tasks?foo=1"` → HTTP 400, mã lỗi `INVALID_QUERY`.
19. Giữ phần cũ: `done=maybe` vẫn lỗi như hiện nay: `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY`.
20. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết (6/6).

## Ngoài phạm vi
- Tìm theo tên người phụ trách (để lần sau, lời chị Linh).
- Sắp xếp danh sách và chia trang (lời chị Linh).
- Đổi dạng phản hồi (vẫn là mảng việc đủ trường, lời Hà).
- Giao diện ô tìm / nút lọc trên app (việc của Hà).
- Sửa `data/tasks.json` hay viết mã trong buổi này (chỉ spec và plan).

## Tham số đã chốt
- `q` (string): tìm một phần trong `title`; so khớp không dấu, không phân biệt hoa thường; trim và gộp khoảng trắng thừa trước khi so; `q=` rỗng → không lọc theo tên.
- `assignee_id` (số thành viên): lọc đúng người; giá trị rỗng → bỏ qua.
- `done` (true/false): giữ hành vi hiện có; giá trị khác → 400 `INVALID_QUERY`.
- `due_from`, `due_to` (YYYY-MM-DD): việc có `due_date` nằm trong đoạn đóng [from, to]; thiếu một đầu thì chỉ ràng buộc đầu còn lại; việc `due_date = null` không thỏa khoảng hạn.
- Tham số query khác các tên trên → 400 `INVALID_QUERY`.
- Thứ tự kết quả: giữ thứ tự như danh sách hiện nay sau khi lọc.
