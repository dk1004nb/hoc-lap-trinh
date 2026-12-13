# Học lập trình

Ứng dụng web học lập trình từ kiến thức nền, dùng được trên cả điện thoại và máy tính.

**Bản chạy trực tuyến:** https://dk1004nb.github.io/hoc-lap-trinh/

## Có gì bên trong

- **25 bài học, 3 cấp độ**
  - Nền móng: biến, toán tử, if, vòng lặp, hàm, chuỗi, list, dict
  - Tư duy lập trình: đọc lỗi, file/JSON, thư viện, OOP, đệ quy, Big-O, sắp xếp, stack/queue
  - Nền tảng nghề: terminal, Git, SQL, HTTP/API, kiểm thử, async, lập trình an toàn, lập trình cùng AI
- **Mỗi bài** có một câu ý chính dễ nhớ, ví dụ code chạy ngay trong trình duyệt, câu hỏi nhanh, bài tập chấm tự động, gợi ý và lời giải.
- **Vượt ải**: 37 ải trong 7 vùng. Mỗi ải luyện một dạng câu lệnh (Python, SQL, terminal, Git), có bài học nhanh, 3 gợi ý và chấm sao.
- **Ôn tập**: thẻ ghi nhớ quay lại sau 1, 2, 4, 8, rồi 16 ngày.
- **Sân chơi**: viết và chạy Python tự do.

Python chạy ngay trong trình duyệt nhờ [Pyodide](https://pyodide.org), không cần cài đặt gì.

## Chạy trên máy (local)

**Cách nhanh nhất, không cần cài gì:** tải file [`hoc-lap-trinh.html`](hoc-lap-trinh.html) về máy rồi mở bằng Chrome hoặc Edge (nhấp đúp). File này đã chứa sẵn toàn bộ bài học và các ải.

**Chạy cả kho bằng máy chủ tĩnh** (cần Git và Python 3):

```bash
git clone https://github.com/dk1004nb/hoc-lap-trinh.git
cd hoc-lap-trinh
python -m http.server 8000
```

Sau đó mở http://localhost:8000 trên trình duyệt. Dừng máy chủ bằng `Ctrl + C`.

- Với cách này phải mở qua `http://localhost`: mở trực tiếp `index.html` (đường dẫn `file://`) thì trình duyệt chặn việc tải `lessons.json` và `game.json`. Muốn nhấp đúp để mở thì dùng `hoc-lap-trinh.html`.
- Trên Windows, nếu lệnh `python` không chạy được, thử `py -m http.server 8000`.
- Với cả hai cách, lần đầu bấm **Chạy** cần có mạng để tải Python (khoảng 10 MB) từ cdn.jsdelivr.net. Trình duyệt sẽ giữ lại bản đã tải cho những lần sau.

## Cấu trúc

| File | Nội dung |
|---|---|
| `index.html` | Toàn bộ giao diện và logic (HTML, CSS, JavaScript trong một file) |
| `hoc-lap-trinh.html` | Bản một file để mở trực tiếp trên máy: `index.html` có gói sẵn dữ liệu của ba file JSON |
| `lessons.json` | 25 bài học |
| `game.json` | 37 ải của chế độ Vượt ải |
| `updates.json` | Bản tin cập nhật kiến thức, chụp lại lúc xuất bản |

## Khác với bản chạy trên Claude

Bản này lưu tiến độ trong trình duyệt bạn đang dùng (localStorage). Ba tính năng sau chỉ có ở bản chạy trên claude.ai:

- Gia sư AI
- Đồng bộ tiến độ giữa điện thoại và máy tính
- Bản tin kiến thức tự cập nhật hằng tháng
