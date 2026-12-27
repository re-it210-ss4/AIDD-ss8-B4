docs/specs/task-search-filter.md

# Tìm kiếm và lọc danh sách việc — Implementation Plan

**Goal:** Mở rộng `GET /tasks` nhận thêm các tham số `q`, `assignee_id`, `due_from`, `due_to` (cùng `done` đã có) theo đúng spec `docs/specs/task-search-filter.md`.

**Architecture:** Thêm hàm chuẩn hóa chữ `foldText` ở `src/utils/text.js`, hàm đọc/kiểm tham số `parseTaskFilter` và hàm lọc `filterTasks` ở `src/utils/task-filter.js`. Hàm `handleListTasks` trong `src/routes/tasks.js` chỉ gọi hai hàm này và trả lỗi qua `sendError` với mã có sẵn `INVALID_QUERY`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không cài gói npm ngoài.

---

### Task 1: Chuẩn hóa chữ tìm kiếm trong `src/utils/text.js`

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle` (`src/utils/input.js`, đang có).
- Produces: `foldText(text) -> string` (bỏ khoảng trắng thừa đầu/cuối/giữa, đổi chữ thường, bỏ dấu tiếng Việt, đổi `đ`/`Đ` thành `d`; rỗng hoặc không phải chuỗi thì trả `""`).

- [ ] **Step 1: Viết `foldText(text)` trong `src/utils/text.js`**
  - Gọi `cleanTitle` từ `./input` để kiểm tra chuỗi và gộp khoảng trắng thừa; nếu `null` thì trả `""`.
  - Chuyển sang chữ thường, dùng `.normalize('NFD').replace(/[\u0300-\u036f]/g, '')` và `.replace(/đ/g, 'd')`.
  - Xuất `{ foldText }`.
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(JSON.stringify([foldText('  ĐĂNG   Nhập '), foldText('Đặt phòng họp'), foldText('   '), foldText(null)]))"`
Expected: `["dang nhap","dat phong hop","",""]`

### Task 2: Đọc và kiểm hợp lệ tham số tìm, lọc trong `src/utils/task-filter.js`

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`), `foldText` (Task 1).
- Produces: `parseTaskFilter(query: URLSearchParams) -> { filter } | { error: string }`.

- [ ] **Step 1: Viết `parseTaskFilter(query)` trong `src/utils/task-filter.js`**
  - Chỉ chấp nhận 5 khóa: `q`, `done`, `assignee_id`, `due_from`, `due_to`. Khóa khác trả `{ error: 'Tham số truy vấn không được hỗ trợ.' }`.
  - `q`: nếu có và khác rỗng thì gán `filter.q = foldText(query.get('q'))`; nếu `q=` rỗng thì bỏ qua (không tìm).
  - `done`: dùng `parseFlag`; rỗng hoặc khác `true`/`false` trả lỗi.
  - `assignee_id`: dùng `parseId`; rỗng hoặc không phải số nguyên dương trả lỗi.
  - `due_from`, `due_to`: dùng `isValidDate`; rỗng hoặc không phải ngày thật `YYYY-MM-DD` trả lỗi; nếu cả hai có mặt và `due_from > due_to` trả lỗi.
  - Xuất `{ parseTaskFilter }`.
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { parseTaskFilter } = require('./src/utils/task-filter'); for (const s of ['q=', 'assignee_id=abc', 'assignee_id=', 'due_from=2026-02-30', 'due_from=2026-12-14&due_to=2026-12-10', 'assignee=3', 'done=maybe']) console.log(s, '->', parseTaskFilter(new URLSearchParams(s)).error ? 'INVALID_QUERY' : 'OK')"`
Expected: `q= -> OK`; 6 chuỗi sai còn lại (`assignee_id=abc`, `assignee_id=`, `due_from=2026-02-30`, `due_from=2026-12-14&due_to=2026-12-10`, `assignee=3`, `done=maybe`) đều in `INVALID_QUERY`.

### Task 3: Lọc danh sách việc bằng `filterTasks` trong `src/utils/task-filter.js`

**Files:**
- Modify: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `foldText` (Task 1), `parseTaskFilter` (Task 2).
- Produces: `filterTasks(tasks, filter) -> Task[]` (không làm đổi mảng gốc, giữ nguyên thứ tự theo số việc).

- [ ] **Step 1: Thêm `filterTasks(tasks, filter)` vào `src/utils/task-filter.js`**
  - Kết hợp mọi bộ lọc đang bật bằng điều kiện AND.
  - Nếu có `filter.q`: giữ việc mà `foldText(task.title).includes(filter.q)`.
  - Nếu có `filter.done`: giữ việc có `task.done === filter.done`.
  - Nếu có `filter.assigneeId`: giữ việc có `task.assignee_id === filter.assigneeId`.
  - Nếu có `filter.dueFrom` hoặc `filter.dueTo`: bỏ việc có `task.due_date === null`, giữ việc thỏa `due_date >= dueFrom` và `due_date <= dueTo`.
  - Xuất `{ parseTaskFilter, filterTasks }`.
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const tasks = require('./data/tasks.json'); const { parseTaskFilter, filterTasks } = require('./src/utils/task-filter'); const run = q => filterTasks(tasks, parseTaskFilter(new URLSearchParams(q)).filter).map(t => t.id); console.log(JSON.stringify({ q: run('q=dang nhap'), d: run('q=dat phong'), empty: run('q='), none: run('q=thanh toán'), combo: run('q=bao cao&assignee_id=2&done=false'), due: run('due_from=2026-12-10&due_to=2026-12-14'), dueTo: run('due_to=2026-12-31'), missingMember: run('assignee_id=9') }))"`
Expected: `{"q":[1,5],"d":[4],"empty":[1,2,3,4,5,6],"none":[],"combo":[3],"due":[2,3,5],"dueTo":[1,2,3,5,6],"missingMember":[]}`

### Task 4: Nối bộ lọc vào `handleListTasks` trong `src/routes/tasks.js`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseTaskFilter` (Task 2), `filterTasks` (Task 3), `sendJson` và `sendError` (`src/utils/http.js`), `readTasks` (`src/store.js`).
- Produces: route `GET /tasks` đáp ứng đủ 19 tiêu chí trong `docs/specs/task-search-filter.md`, trả lỗi HTTP 400 với mã có sẵn `INVALID_QUERY`.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js`**
  - Gọi `const { filter, error } = parseTaskFilter(query);`.
  - Nếu có `error`: trả `sendError(res, 400, 'INVALID_QUERY', error)`.
  - Nếu hợp lệ: trả `sendJson(res, 200, filterTasks(readTasks(), filter))`.
  - Giữ nguyên `handleGetTask`, `handleCreateTask`, `handleCompleteTask`.
- [ ] **Step 2: Kiểm toàn bộ 19 tiêu chí của spec bằng `scripts/try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, trả việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"`
Expected: HTTP 200, trả việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, trả việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: HTTP 200, trả việc #4.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "`
Expected: HTTP 200, trả việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?q=thanh toán"`
Expected: HTTP 200, `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: HTTP 200, trả việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"`
Expected: HTTP 200, trả việc #5.

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`
Expected: HTTP 200, trả việc #3.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, trả việc #2, #3, #5.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"`
Expected: HTTP 200, trả việc #1, #2, #3, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: HTTP 200, `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`
Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee=3"`
Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã `INVALID_QUERY`.

### Task 5: Cập nhật `docs/api.md` và kiểm tra hồi quy

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `handleListTasks` (Task 4).
- Produces: dòng `GET /tasks` trong `docs/api.md` ghi rõ đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và mã lỗi `INVALID_QUERY`.

- [ ] **Step 1: Cập nhật dòng `GET /tasks` trong `docs/api.md`**
- [ ] **Step 2: Kiểm tra danh sách mặc định, kiểm tên, test và dữ liệu thật**

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.` và toàn bộ test qua hết (0 fail).

Run: `git status --short data/`
Expected: không in gì (tệp dữ liệu thật `data/` giữ nguyên).

- [ ] **Step 3: Dừng để người giao việc đọc diff và tự quyết định (không tự thực hiện bước lưu lịch sử Git)**
