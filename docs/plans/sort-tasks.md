# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt (đã phản biện). Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) để app xếp danh sách việc.

**Architecture:** Thêm `src/utils/sort.js` chứa hàm so sánh theo hạn và theo tên; `handleListTasks` đọc `sort`, xếp danh sách (null hạn xếp cuối), báo lỗi giá trị lạ.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn (null xếp cuối)

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `compareByDue(a, b) -> number`: âm nếu việc `a` đứng trước việc `b` khi xếp hạn sớm trước; việc không có `due_date` luôn đứng sau việc có hạn.

- [ ] **Step 1: Viết `compareByDue(a, b)` trong `src/utils/sort.js`**

So hai chuỗi `due_date` dạng YYYY-MM-DD bằng `localeCompare`; nếu một bên `null` thì bên đó đứng sau.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log([...t].sort(compareByDue).map(x => x.id).join(','))"`
Expected: `1,2,5,3,6,4`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 2: Hàm so sánh theo tên

**Files:**
- Modify: `src/utils/sort.js`

**Interfaces:**
- Consumes: module `src/utils/sort.js` (Task 1).
- Produces: `compareByTitle(a, b) -> number` dùng `localeCompare` với locale `vi`.

- [ ] **Step 1: Thêm và export `compareByTitle`**
- [ ] **Step 2: Kiểm**

Run: `node -e "const { compareByTitle } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log([...t].sort(compareByTitle).map(x => x.id).join(','))"`
Expected: `2,1,4,3,5,6`

---

### Task 3: Đọc sort trong handleListTasks (due_date và -due_date)

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `compareByDue` (Task 1).
- Produces: `GET /tasks?sort=due_date` và `sort=-due_date` xếp đúng; chưa xử lý title ở task này.

- [ ] **Step 1: Import `compareByDue`; nếu `sort` là `due_date` hoặc `-due_date` thì xếp (đảo khi có dấu trừ)**
- [ ] **Step 2: Kiểm**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, việc #1, #2, #5, #3, #6, #4

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, việc #6, #3, #5, #2, #1, #4

---

### Task 4: Xếp theo title / -title và lỗi sort sai

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `compareByTitle` (Task 2), nhánh sort theo hạn (Task 3).
- Produces: `sort=title`, `sort=-title`; giá trị khác → 400 `INVALID_QUERY`; cập nhật dòng `GET /tasks` trong `docs/api.md`.

- [ ] **Step 1: Thêm nhánh title / -title; giá trị sort khác ba cặp đã chốt → `sendError(..., 'INVALID_QUERY', ...)`**
- [ ] **Step 2: Cập nhật `docs/api.md`**
- [ ] **Step 3: Kiểm**

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, việc #2, #1, #4, #3, #5, #6

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, việc #6, #5, #3, #4, #1, #2

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, việc #2, #5, #3, #6, #4

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)
