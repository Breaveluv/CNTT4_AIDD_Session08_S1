# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 18/18 | 18/18 |
| Số dòng của plan | 111 | 141 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Số task (3 vs 4): agent tách nhỏ hơn | Tự viết Task 1 gộp chuẩn hoá + whitelist; agent tách Task 1 (normalize) và Task 2 (parse/whitelist) | Plan agent dễ dừng đọc diff giữa hai bước utils; plan tự viết ngắn hơn nhưng Task 1 làm hai việc trong một lần kiểm `npm run check`. |
| Độ dài / chi tiết kiểm (111 vs 141 dòng) | Agent Task 3 liệt kê nhiều lệnh `try-request` riêng; tự viết Task 2 cũng đủ phủ nhưng ít bước Files hơn | Cùng độ phủ 18/18 tiêu chí; agent dài hơn vì có mục Goal/Architecture và tách cập nhật `docs/api.md` thành Task 4 riêng (tự viết gộp ở Task 3). |

## 3. Kết luận

Từ 3 đến 5 câu, mỗi câu một gạch đầu dòng và dẫn ít nhất một con số trong bảng mục 1. Có một câu nói lần sau mình tự viết plan sẽ làm khác điều gì.

- Cả hai plan đều 0 task kiểm mơ hồ và 0 tham chiếu sai thứ tự, nên máy chấp nhận cả hai.
- Độ phủ tiêu chí bằng nhau ở mức 18/18, dù số task khác (3 vs 4).
- Plan agent dài hơn 30 dòng (141 so với 111) chủ yếu vì tách parse whitelist và cập nhật API thành task riêng.
- Plan tự viết gọn hơn với 3 task nhưng Task 1 vẫn hơi rộng (chuẩn hoá + whitelist cùng lúc).
- Lần sau mình tự viết plan sẽ tách whitelist tham số thành task riêng như plan agent (4 task) để mỗi lần `Run` chỉ kiểm một việc.
