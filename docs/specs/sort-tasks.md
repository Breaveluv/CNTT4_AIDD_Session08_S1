# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam (đã phản biện) · Trạng thái: chờ chị Linh duyệt chỗ null
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự.
1. Xếp theo hạn, hạn sớm trước (việc không có hạn xếp cuối — đề xuất, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc #1, #2, #5, #3, #6, #4.
2. Xếp theo hạn, hạn muộn trước (việc không có hạn vẫn xếp cuối — đề xuất, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc #6, #3, #5, #2, #1, #4.
3. Xếp theo tên A→Z (`localeCompare` locale `vi`): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc #2, #1, #4, #3, #5, #6.
4. Xếp theo tên Z→A: `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, việc #6, #5, #3, #4, #1, #2.
5. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, việc #1, #2, #3, #4, #5, #6 theo số việc.
6. Kết hợp `sort` với `done=false` (lời Hà): `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, việc #2, #5, #3, #6, #4.
7. `sort` sai giá trị → lỗi như `done=maybe` (lời Hà): `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, mã lỗi `INVALID_QUERY`.
8. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận: `due_date`, `-due_date`, `title`, `-title` (dấu trừ là xếp ngược, lời Hà).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).
- Việc `due_date = null`: xếp cuối khi xếp theo hạn (đề xuất của người phản biện, chờ chị Linh duyệt) — bản agent bỏ sót #4 trong tiêu chí 1–2.

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
