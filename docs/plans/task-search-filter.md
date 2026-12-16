# Plan: tìm kiếm và lọc GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

**Goal:** Mở rộng `GET /tasks` với `q`, `assignee_id`, `due_from`, `due_to`; giữ `done`; từ chối tham số lạ bằng 400 `INVALID_QUERY`.

**Architecture:** Thêm hàm chuẩn hoá chuỗi tìm trong `src/utils/input.js`; lọc trong `handleListTasks`; cập nhật dòng `GET /tasks` trong `docs/api.md`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

## Global Constraints

- Không sửa `data/`, test có sẵn, `scripts/`, `package.json`; không cài gói npm; không commit (người giao việc đọc diff rồi commit).
- Lỗi qua `sendError` với mã có sẵn (`INVALID_QUERY`); tham số snake_case.
- Xong mỗi task dừng để đọc diff trước khi sang task sau.

---

### Task 1: Hàm chuẩn hoá chuỗi tìm (bỏ dấu, hoa thường, khoảng trắng)

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: không (task đầu).
- Produces: `normalizeSearchText(text) -> string` — trim, gộp khoảng trắng, bỏ dấu, chữ thường; chuỗi rỗng sau chuẩn hoá vẫn là `""`.

- [ ] **Step 1: Thêm `normalizeSearchText` và export**
- [ ] **Step 2: Kiểm**

Run: `node -e "const { normalizeSearchText } = require('./src/utils/input'); console.log(JSON.stringify(normalizeSearchText('  DANG  NHAP '))); console.log(JSON.stringify(normalizeSearchText('đăng nhập'))); console.log(JSON.stringify(normalizeSearchText('')))"`
Expected: in ba dòng `"dang nhap"`, `"dang nhap"`, `""`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

---

### Task 2: Parse và kiểm tham số query của GET /tasks

**Files:**
- Modify: `src/utils/input.js` (hoặc thêm helper nhỏ trong cùng tệp)
- Modify: `src/routes/tasks.js` (chỉ phần đọc query, chưa lọc đầy đủ nếu muốn tách; khuyến nghị: hàm `parseListQuery(query)` trả object hoặc lỗi)

**Interfaces:**
- Consumes: không bắt buộc Task 1 (có thể gọi `normalizeSearchText` khi đã có).
- Produces: object `{ q, assignee_id, done, due_from, due_to }` hoặc lỗi `INVALID_QUERY` khi có tên tham số ngoài tập cho phép / giá trị `done` sai / ngày không hợp lệ.

- [ ] **Step 1: Whitelist tham số `q`, `assignee_id`, `done`, `due_from`, `due_to`; tên khác → 400**
- [ ] **Step 2: Kiểm tham số lạ và `done` sai**

Run: `node scripts/try-request.js GET "/tasks?foo=1"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6

---

### Task 3: Lọc danh sách theo q / assignee_id / done / due_from / due_to

**Files:**
- Modify: `src/routes/tasks.js` (`handleListTasks`)

**Interfaces:**
- Consumes: `normalizeSearchText` (Task 1), parse query (Task 2).
- Produces: `GET /tasks?...` trả mảng đã lọc, thứ tự giữ như danh sách gốc.

- [ ] **Step 1: Áp AND các bộ lọc; `q=""` và `assignee_id=""` bỏ qua; `due_date=null` không vào khoảng hạn**
- [ ] **Step 2: Kiểm các tiêu chí tìm / lọc chính**

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q=DANG NHAP"`
Expected: HTTP 200, việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20nhap%20"`
Expected: HTTP 200, việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6

Run: `node scripts/try-request.js GET "/tasks?q=xyzkhongco"`
Expected: HTTP 200, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: HTTP 200, việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=3"`
Expected: HTTP 200, việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"`
Expected: HTTP 200, việc #5

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false"`
Expected: HTTP 200, việc #2, #3

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14"`
Expected: HTTP 200, việc #1, #2, #3, #5

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-25"`
Expected: HTTP 200, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, việc #3, #6

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: HTTP 200, việc #1, #2

Run: `node scripts/try-request.js GET "/tasks?q=dang&done=false&due_from=2026-12-01&due_to=2026-12-31"`
Expected: HTTP 200, việc #5

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, việc #1, #5

---

### Task 4: Cập nhật docs/api.md và kiểm phần cũ

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: hành vi Task 2–3.
- Produces: dòng `GET /tasks` mô tả `q`, `assignee_id`, `due_from`, `due_to`, lỗi `INVALID_QUERY`.

- [ ] **Step 1: Sửa bảng API**
- [ ] **Step 2: Kiểm hồi quy**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, test qua hết (`pass 6`, `fail 0`)

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6
