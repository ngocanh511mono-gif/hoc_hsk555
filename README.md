# HSK5 Học Mỗi Ngày

Trang web tự học HSK 5 theo *Giáo trình chuẩn HSK 5 – Tập 1* (18 bài): từ vựng, thẻ ghi nhớ, ngữ pháp, từ đi kèm, từ chủ đề mở rộng, tập viết chữ Hán, bài đọc theo từng bài (gạch chân câu có từ mới/cấu trúc, pinyin, bản dịch), luyện tập theo dạng đề, thi thử mini và nhắc ôn từ.

## Chạy trên GitHub Pages
1. Đẩy toàn bộ thư mục này lên một repo.
2. Vào **Settings → Pages**, chọn nhánh `main`, thư mục `/ (root)`, bấm **Save**.
3. Sau 1–2 phút trang có địa chỉ `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

## Các file
| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ giao diện, dữ liệu bài học và mã chạy |
| `strokes.json` | Dữ liệu nét chữ cho 880 chữ Hán (dùng ở mục Tập viết) |
| `hanzi-writer.min.js` | Thư viện vẽ và chấm nét chữ (Hanzi Writer 3.7.2) |
| `pinyin-pro.js` | Thư viện hiện pinyin trong mục Bài đọc (pinyin-pro 3.26.0) |

Các file phải nằm cùng một thư mục. Mở `index.html` trực tiếp bằng cách bấm đúp vẫn học được, nhưng mục **Tập viết** chỉ chạy khi trang được phục vụ qua web (GitHub Pages, hoặc chạy `python3 -m http.server` trong thư mục này rồi mở `http://localhost:8000`).

## Lưu ý
- Tiến độ học lưu trong trình duyệt (localStorage) của từng máy.
- Phát âm dùng giọng đọc tiếng Trung có sẵn trên thiết bị.

## Giấy phép bên thứ ba
- Hanzi Writer — MIT License (`LICENSE-hanzi-writer.txt`).
- pinyin-pro — MIT License (`LICENSE-pinyin-pro.txt`).
- Dữ liệu nét chữ hanzi-writer-data, dựa trên Make Me a Hanzi — Arphic Public License (`LICENSE-hanzi-writer-data.txt`).
