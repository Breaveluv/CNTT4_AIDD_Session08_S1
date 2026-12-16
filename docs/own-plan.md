# Plan tự viết: tìm kiếm và lọc GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Chuẩn hoá chuỗi tìm và whitelist tham số

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: không.
- Produces: `normalizeSearchText(text) -> string`; `ALLOWED_LIST_PARAMS` hoặc hàm `assertKnownParams(query)`.

- [ ] **Step 1: Thêm `normalizeSearchText` (trim, gộp khoảng trắng, bỏ dấu, chữ thường)**
- [ ] **Step 2: Thêm kiểm tên tham số chỉ gồm `q`, `assignee_id`, `done`, `due_from`, `due_to`**
- [ ] **Step 3: Kiểm**

Run: `node -e "const { normalizeSearchText } = require('./src/utils/input'); console.log(JSON.stringify(normalizeSearchText('  DANG  NHAP '))); console.log(JSON.stringify(normalizeSearchText('đăng nhập')))"`
Expected: `"dang nhap"` rồi `"dang nhap"`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

---

### Task 2: Lọc trong handleListTasks theo q, assignee_id, done, due_from, due_to

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText` và whitelist (Task 1).
- Produces: `GET /tasks?...` lọc AND; `q=""` và `assignee_id=""` bỏ qua; `due_date=null` không vào khoảng hạn.

- [ ] **Step 1: Đọc query, báo lỗi tham số lạ / `done` sai / ngày sai**
- [ ] **Step 2: Lọc tuần tự, giữ thứ tự gốc**
- [ ] **Step 3: Kiểm**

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

Run: `node scripts/try-request.js GET "/tasks?foo=1"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

---

### Task 3: Cập nhật docs/api.md và hồi quy

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: hành vi Task 2.
- Produces: dòng `GET /tasks` ghi `q`, `assignee_id`, `due_from`, `due_to`.

- [ ] **Step 1: Sửa bảng API**
- [ ] **Step 2: Kiểm**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, test qua hết (`pass 6`, `fail 0`)

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6
