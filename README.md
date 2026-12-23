# E-Evaluation · Tổng quan và quy trình

Tài liệu thiết kế phân hệ đánh giá nhân sự (E-Evaluation): tổng quan, quy trình một kỳ đánh giá, bảy màn hình minh họa và bảng phân quyền.

## Cách xem

Mở `index.html` qua một máy chủ tĩnh (không mở trực tiếp bằng `file://`):

```
python -m http.server 8000
```

rồi vào `http://localhost:8000`. Các tab và nút trong từng khung bấm được.

## Cấu trúc

- `project/canvas.json`: danh sách trang và khung.
- `project/*.dc.html`: nội dung từng khung.
- `index.html`, `board.html`: trang xem.

Số liệu trong các màn hình là số liệu minh họa.
