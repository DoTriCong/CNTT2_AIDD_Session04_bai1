# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: Đỗ Trí Công
Lớp: HN-K24-CNTT2

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | Agent phải đoán lệnh count làm gì (in ra gì) và định dạng output ra sao. |
| Bối cảnh | Chưa đạt | Agent phải đoán tệp chính là todo.js, dữ liệu nằm ở todos.json, và có những lệnh nào sẵn có. |
| Ràng buộc | Chưa đạt | Agent phải đoán cái gì không được đụng (không cài npm, không sửa lệnh cũ, không ghi đè todos.json). |
| Tiêu chí hoàn thành | Chưa đạt | Agent phải đoán lệnh gõ là gì và kết quả mong đợi cụ thể là gì. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` vào app Todo, in ra số việc chưa xong theo mẫu `Còn <số> việc chưa xong.`

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc có thuộc tính `done: false` (chưa xong) hoặc `done: true` (đã xong).

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Lệnh `count` chỉ đọc, không được ghi đè `todos.json`. Ba lệnh cũ giữ nguyên. Chỉ dùng mô-đun có sẵn của Node.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" và #2 "Gửi lịch demo" đều chưa xong: `node todo.js count` in đúng `Còn 2 việc chưa xong.`
- Đánh dấu xong việc #1: `node todo.js count` in đúng `Còn 1 việc chưa xong.`
- Chưa có việc nào: `node todo.js count` in đúng `Còn 0 việc chưa xong.`
- Sau khi chạy `node todo.js count`, nội dung `todos.json` không đổi.
- Ba lệnh cũ: `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` in đúng như trước.
```

## Tự kiểm trước khi nộp

- [ ] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Có đủ bốn nhãn, đúng thứ tự.
- [ ] Mục tiêu chỉ nói một việc.
- [ ] Ràng buộc nói rõ cái gì không được đụng tới.
- [ ] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
