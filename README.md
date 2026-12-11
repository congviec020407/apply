# DearChina 中国有约 – Học bổng Trung Quốc 2027

Ứng dụng web tĩnh hỗ trợ ứng viên Việt Nam tìm học bổng và du học Trung Quốc 2027:
tra cứu trường, kho học bổng (CSC, Giáo viên Hán ngữ, tỉnh, trường), lịch hạn nộp,
đánh giá hồ sơ, so sánh trường, máy tính chi phí và Nhật ký du học dạng Kanban.

## Cấu trúc

- `index.html` – toàn bộ giao diện và logic
- `data.json` – dữ liệu học bổng (`SCH`), trường (`UNI`), hạn nộp (`DL`), tỉnh (`PROV`), ngành (`MAJ`)…
- `img/` – logo, ảnh nền, mascot
- `pdf/` – pdf.js để đọc file PDF hồ sơ

## Chạy thử

```bash
python3 -m http.server 8000
```

Rồi mở http://localhost:8000.
