# Bài nộp CNTT4 AIDD Session 08 — S1

Repository này gồm hai phần của bài lab:

- **Phần Bắt buộc (`todo-api`)**: nằm ở thư mục gốc. Đây là repo có lịch sử commit đầy đủ từ brainstorm, spec, plan tự viết, plan của agent đến bước so sánh.
- **Phần phản biện (`ai-critique/todo-sort`)**: là submodule, được ghim tại commit `cbb0a7b` để giữ nguyên lịch sử commit của bài phản biện.
- `CNTT4_AIDD_Session08_Lab.zip`: bản ZIP bàn giao gồm cả hai repo con cùng metadata Git.
- `check.mjs`: bộ kiểm tra chính thức của lab.

## Clone

```bash
git clone --recurse-submodules https://github.com/Breaveluv/CNTT4_AIDD_Session08_S1.git
cd CNTT4_AIDD_Session08_S1
```

Nếu đã clone trước đó mà chưa tải submodule:

```bash
git submodule update --init --recursive
```

## Kiểm tra

```bash
# Phần Bắt buộc
node check.mjs .

# Phần Nâng cao
node check.mjs advanced .

# Phần phản biện
node check.mjs critique ai-critique/todo-sort

# Test mã hiện có của todo-api
npm run check
```

## Nhánh lịch sử

- `main`: bản bàn giao đầy đủ như mô tả trên.
- `todo-api`: lịch sử riêng, chỉ gồm phần Bắt buộc và Nâng cao.
- `ai-critique`: lịch sử riêng, gồm phần phản biện.
