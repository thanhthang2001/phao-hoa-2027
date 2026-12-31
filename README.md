# Pháo hoa đếm ngược chúc mừng năm mới 2027

Trang web pháo hoa đếm ngược tới giao thừa 2027, kèm lời chúc năm mới và bài hát "Tết Bình An" nhúng sẵn trong file `index.html` (phát được cả khi không có internet, tiếng pháo hoa nhỏ làm nền dưới nhạc).

## Xem trang

Bật GitHub Pages cho repository này: **Settings → Pages → Source: Deploy from a branch → Branch: main → / (root) → Save**.

Sau khoảng 1–2 phút, trang sẽ chạy tại: https://thanhthang2001.github.io/phao-hoa-2027/

## Ghi chú

- Toàn bộ trang nằm trong một file `index.html` duy nhất, nhạc được mã hoá base64 nhúng trong file (tìm `data:application/octet-stream;base64` trong mã).
- Âm lượng nhạc: tìm `0.88`. Hệ số giảm tiếng pháo hoa khi nhạc phát: tìm `0.18`.
- Nhạc cần người xem bấm "Phát nhạc" một lần mới phát tiếng, do trình duyệt chặn tự phát.
