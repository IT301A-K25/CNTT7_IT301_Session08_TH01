# Phân tích và thiết kế: hàng chờ Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ | Chọn `1` (`str`) | Chuỗi `to_text()` và `Đang chờ: <n> khách` | Hàng rỗng: `None` và `Đang chờ: 0 khách` |
| 2. Lấy số | Chọn `2` (`str`) | `Đã cấp số <số>. Phía trước có <n> khách.` | Hàng rỗng trước đó: `Phía trước có 0 khách.` (sau khi gọi hết khách hoặc khách cuối bỏ về vẫn nối đúng vào `tail`) |
| 3. Gọi khách tiếp theo | Chọn `3` (`str`) | `Mời khách số <số> đến quầy.` | Bẫy 3 (hàng rỗng): `remove_first()` ném `IndexError`, chương trình bắt lỗi và in `Không còn khách trong hàng chờ.` |
| 4. Tra vị trí | Chọn `4` (`str`), nhập `Số thứ tự` (`str`, vd `vp003`) | `<SỐ> đang ở vị trí <k>, còn <k-1> khách phía trước.` | Bẫy 4: sai dạng -> `Lỗi: Số thứ tự phải có dạng VP và 3 chữ số`; không có -> `Lỗi: Không có số <SỐ> trong hàng chờ` |
| 5. Khách bỏ về | Chọn `5` (`str`), nhập `Số thứ tự` (`str`) | `Khách số <SỐ> đã rời hàng chờ.` | Bẫy 1 (khách cuối bỏ về): `tail` lùi về node trước; Bẫy 4: sai dạng / không có -> `Lỗi: ...` |
| 6. Thoát | Chọn `6` (`str`) | `Bưu cục đóng cửa. Hẹn gặp lại!` và kết thúc | Nhập ngoài `1-6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo hàng chờ mẫu `line = make_line()` gồm `VP001 -> VP002 -> VP003 -> VP004 -> None` (`issued = 4`).
2. Lặp vô hạn:
   - Gọi `show_menu()` in menu 1–6.
   - Đọc lựa chọn `choice = input("Chọn chức năng (1-6): ").strip()`.
   - Nếu `choice == "1"`: in `line.to_text()` và `Đang chờ: {line.count()} khách`.
   - Nếu `choice == "2"`: gọi `take_ticket(line)`, tính số khách phía trước `line.count() - 1`, in kết quả.
   - Nếu `choice == "3"`: gọi `call_next(line)` trong khối `try...except IndexError`; nếu rỗng thì in `Không còn khách trong hàng chờ.`.
   - Nếu `choice == "4"`: đọc `Số thứ tự`, gọi `position(line, text)` trong `try...except ValueError`; in vị trí hoặc `Lỗi: <thông báo>`.
   - Nếu `choice == "5"`: đọc `Số thứ tự`, gọi `leave(line, text)` trong `try...except ValueError`; in xác nhận hoặc `Lỗi: <thông báo>`.
   - Nếu `choice == "6"`: in `Bưu cục đóng cửa. Hẹn gặp lại!` và `break`.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.

## 3. Sơ đồ head, tail sau từng thao tác

- **Khởi tạo (`make_line()`)**:
  - `head -> [VP001] -> [VP002] -> [VP003] -> [VP004] -> None` (`tail` trỏ `[VP004]`, `issued = 4`)
- **Chọn `3` — Gọi khách tiếp theo (`VP001`)**:
  - `head` dịch sang `[VP002]`, `tail` giữ nguyên tại `[VP004]`.
  - `head -> [VP002] -> [VP003] -> [VP004] -> None` (`tail` trỏ `[VP004]`)
- **Chọn `2` — Lấy số (`VP005`)**:
  - `issued` tăng lên `5`, tạo node `[VP005]`, nối sau `tail` (`[VP004].next = [VP005]`), cập nhật `tail` sang `[VP005]`.
  - `head -> [VP002] -> [VP003] -> [VP004] -> [VP005] -> None` (`tail` trỏ `[VP005]`)
- **Chọn `5` — Khách cuối bỏ về (`VP005`, Bẫy 1)**:
  - Duyệt `prev` tới `[VP004]`, `current` tới `[VP005]`; gán `prev.next = None` và lùi `tail` về `[VP004]`.
  - `head -> [VP002] -> [VP003] -> [VP004] -> None` (`tail` trỏ `[VP004]`)
  - Nếu sau đó gọi `take_ticket`, `VP006` vẫn được nối đúng sau `[VP004]`.

## 4. Trường hợp biên

| Phương thức | Trường hợp | Trước | Sau / kết quả |
|---|---|---|---|
| `remove_first` | Danh sách rỗng | `head = None, tail = None` | Ném `IndexError("danh sách rỗng, không có phần tử để lấy")` |
| `remove_first` | Một node (`[VP001]`) | `head = [VP001], tail = [VP001]` | Trả `"VP001"`, `head = None, tail = None` |
| `remove_first` | Nhiều node | `head = [VP001] -> [VP002], tail = [VP002]` | Trả `"VP001"`, `head = [VP002], tail = [VP002]` |
| `remove` | Danh sách rỗng | `head = None, tail = None` | Trả `False`, không đổi |
| `remove` | Một node, trúng | `head = [VP001], tail = [VP001]` | Trả `True`, `head = None, tail = None` |
| `remove` | Nhiều node, trúng `head` | `head = [VP001] -> [VP002], tail = [VP002]` | Trả `True`, `head = [VP002], tail = [VP002]` |
| `remove` | Nhiều node, trúng `tail` | `head = [VP001] -> [VP002], tail = [VP002]` | Trả `True`, `head = [VP001] -> None, tail = [VP001]` |
| `remove` | Không có giá trị cần xóa | `head = [VP001] -> [VP002], tail = [VP002]` | Trả `False`, danh sách giữ nguyên |

## 5. Big-O

| Phương thức | Big-O | Lý do |
|---|---|---|
| `add_last` | $O(1)$ | Nối trực tiếp vào `self.tail` rồi cập nhật `self.tail`, không cần duyệt. |
| `remove_first` | $O(1)$ | Lấy và dịch `self.head` sang `self.head.next` trực tiếp. |
| `count` | $O(n)$ | Duyệt tuần tự từ `self.head` đến `None` để đếm $n$ node. |
| `find` | $O(n)$ | Duyệt từ `self.head` cho đến khi gặp `value` hoặc hết danh sách. |
| `remove` | $O(n)$ | Trường hợp xấu nhất phải duyệt tới cuối danh sách để tìm node cần xóa và cập nhật `prev.next` / `self.tail`. |
