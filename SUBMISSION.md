# Bài nộp CNTT4 AIDD Session 08 — S1

Repository này gồm hai phần của bài lab:

- **Phần Bắt buộc (`todo-api`)**: nằm ở thư mục gốc. Đây là repo có lịch sử commit đầy đủ từ brainstorm, spec, plan tự viết, plan của agent đến bước so sánh.
- **Phần phản biện (`ai-critique/todo-sort`)**: toàn bộ tệp bài phản biện (`docs/specs/sort-tasks.md`, `docs/plans/sort-tasks.md`, `LOG.md`, mã và dữ liệu gốc) được commit trực tiếp trong thư mục `ai-critique/todo-sort/` trên nhánh `main` (không dùng git submodule) để đọc trực tiếp trên GitHub. Lịch sử commit riêng của repo phản biện vẫn được giữ nguyên trên nhánh `ai-critique` và trong `CNTT4_AIDD_Session08_Lab.zip`.
- `CNTT4_AIDD_Session08_Lab.zip`: bản ZIP bàn giao gồm cả hai repo con cùng metadata Git.
- `check.mjs`: bộ kiểm tra chính thức của lab.

## Clone

```bash
git clone https://github.com/Breaveluv/CNTT4_AIDD_Session08_S1.git
cd CNTT4_AIDD_Session08_S1
```

## Kiểm tra

```bash
# Phần Bắt buộc
node check.mjs .

# Phần Nâng cao
node check.mjs advanced .

# Phần phản biện (kiểm lịch sử commit trên nhánh ai-critique)
git clone -b ai-critique https://github.com/Breaveluv/CNTT4_AIDD_Session08_S1.git /tmp/todo-sort
node check.mjs critique /tmp/todo-sort

# Test mã hiện có của todo-api
npm run check
```

## Nhánh lịch sử

- `main`: bản bàn giao đầy đủ như mô tả trên.
- `todo-api`: lịch sử riêng, chỉ gồm phần Bắt buộc và Nâng cao.
- `ai-critique`: lịch sử riêng, gồm phần phản biện.
