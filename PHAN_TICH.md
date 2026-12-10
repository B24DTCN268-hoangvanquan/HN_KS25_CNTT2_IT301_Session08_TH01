# Phân tích và thiết kế: hàng chờ Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ | Không | `<to_text()>` và `Đang chờ: <n> khách` | Hàng rỗng: `None` và `Đang chờ: 0 khách` |
| 2. Lấy số | Không | `Đã cấp số <VPxxx>. Phía trước có <k> khách.` | Hàng rỗng: `Phía trước có 0 khách.` |
| 3. Gọi khách tiếp theo | Không | `Mời khách số <VPxxx> đến quầy.` | Hàng rỗng: `Không còn khách trong hàng chờ.` |
| 4. Tra vị trí | Số thứ tự (`str`, VD: `vp003`) | `<VPxxx> đang ở vị trí <p>, còn <p-1> khách phía trước.` | Sai dạng: `Lỗi: Số thứ tự phải có dạng VP và 3 chữ số`; không có: `Lỗi: Không có số <VPxxx> trong hàng chờ` |
| 5. Khách bỏ về | Số thứ tự (`str`) | `Khách số <VPxxx> đã rời hàng chờ.` | Sai dạng / không có: giống chức năng 4 |
| 6. Thoát / Menu sai | `6` hoặc `1..6` | `Bưu cục đóng cửa. Hẹn gặp lại!` | Sai menu: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

- Khởi tạo hàng chờ mẫu `line = make_line()` (có sẵn `VP001` đến `VP004`).
- Lặp menu `1..6` cho tới khi chọn `6`:
  - `1`: in `line.to_text()` và số khách đang chờ từ `line.count()`.
  - `2`: đếm số khách phía trước, gọi `take_ticket(line)` cấp số mới ở `tail`.
  - `3`: gọi `call_next(line)` lấy khách ở `head`, bắt `IndexError` nếu hàng trống.
  - `4`, `5`: chuẩn hóa chuỗi nhập vào và gọi `position()` hoặc `leave()`, bắt `ValueError` khi nhập sai.
  - `6`: in lời chào và thoát.

## 3. Sơ đồ head, tail sau từng thao tác

- Ban đầu (`make_line()`):
  `head -> VP001 -> VP002 -> VP003 -> VP004 -> None` (`tail = VP004`)
- Sau chức năng `3` (gọi khách `VP001`):
  `head -> VP002 -> VP003 -> VP004 -> None` (`tail = VP004`)
- Sau chức năng `2` (lấy số `VP005`):
  `head -> VP002 -> VP003 -> VP004 -> VP005 -> None` (`tail = VP005`)
- Sau chức năng `5` (khách cuối `VP005` bỏ về):
  `head -> VP002 -> VP003 -> VP004 -> None` (`tail` lùi về `VP004`)
- Sau khi lấy số tiếp (`VP006`):
  `head -> VP002 -> VP003 -> VP004 -> VP006 -> None` (`tail = VP006`)

## 4. Trường hợp biên

| Phương thức | Trường hợp | Trước | Sau / kết quả |
|---|---|---|---|
| `remove_first` | Danh sách rỗng | `head = None, tail = None` | Báo `IndexError("danh sách rỗng, không có phần tử để lấy")` |
| `remove_first` | Một node (`VP007`) | `head = tail = VP007` | Trả `"VP007"`, `head = None, tail = None` |
| `remove` | Danh sách rỗng / không có | `VP001 -> None` | Trả `False`, danh sách giữ nguyên |
| `remove` | Xóa trúng `head` | `VP001 -> VP002 -> None` | Trả `True`, `head = VP002` (nếu 1 node thì `head = tail = None`) |
| `remove` | Xóa trúng `tail` | `VP002 -> VP003 -> None` | Trả `True`, `VP002 -> None`, `tail = VP002` |

## 5. Big-O

| Phương thức | Big-O | Lý do |
|---|---|---|
| `add_last` | $O(1)$ | Nối thẳng sau `tail` và cập nhật `tail` |
| `remove_first` | $O(1)$ | Dời `head = head.next`, không duyệt |
| `count` | $O(n)$ | Duyệt từ `head` đến `None` qua $n$ node |
| `find` | $O(n)$ | Xấu nhất duyệt hết $n$ node |
| `remove` | $O(n)$ | Xấu nhất tìm tới node cuối (`tail`) mới xóa |