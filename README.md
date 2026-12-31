# Pour Decisions 2026

Trang recap cuối năm: chọn vài tấm hình, trả lời 4 câu, bình shaker lắc rồi rót ra 1 trong 8 ly cocktail 3D hợp với năm 2026 của bạn. Cụng ly xong thì biết luôn ly cạ cứng.

Làm cho điện thoại trước. Hình người chơi chọn chỉ nằm trên máy họ, không gửi đi đâu.

## Chạy thử

Không cần cài đặt hay build. Mở một máy chủ tĩnh trong thư mục này:

    python3 -m http.server 8000

rồi vào http://localhost:8000

## Sửa ở đâu

Tất cả nằm trong `index.html`:

- `LINE`: câu mô tả của 8 ly
- `QUIZ`: câu hỏi, đáp án và điểm
- `pair(...)`: các cặp cạ cứng
- `DRINKS`: hình dáng và màu từng ly

Thư mục `img` chứa chữ tên ly, title và nền.

Dùng three.js và font Mona Sans, tải từ jsDelivr.
