# Phân tích lỗi: nút Quay lại, Tiến tới

## 1. Chạy tay kịch bản với mã hiện tại

Quy ước: phần tử bên phải của mỗi ngăn xếp là đỉnh (phần tử sẽ được `pop()` trước).

| Thao tác | Trang đang xem | Ngăn quay lại (`_back`) | Ngăn tiến tới (`_forward`) |
|---|---|---|---|
| Khởi tạo | Trang chủ | `[]` | `[]` |
| `visit("Điện thoại")` | Điện thoại | `[Trang chủ]` | `[]` |
| `visit("iPhone 15")` | iPhone 15 | `[Trang chủ, Điện thoại]` | `[]` |
| `visit("Ốp lưng")` | Ốp lưng | `[Trang chủ, Điện thoại, iPhone 15]` | `[]` |
| `back()` lần 1 | iPhone 15 | `[Trang chủ, Điện thoại]` | `[Ốp lưng]` |
| `back()` lần 2 | Điện thoại | `[Trang chủ]` | `[Ốp lưng, iPhone 15]` |
| `forward()` (mã cũ) | iPhone 15 | `[Trang chủ]` | `[Ốp lưng]` |
| `back()` (mã cũ) | Trang chủ | `[]` | `[Ốp lưng, iPhone 15]` |
| `visit("Sạc dự phòng")` (mã cũ) | Sạc dự phòng | `[Trang chủ]` | `[Ốp lưng, iPhone 15]` |
| `forward()` (mã cũ) | iPhone 15 | `[Trang chủ]` | `[Ốp lưng]` |

**Vì sao dòng thứ tư sai?** Sau khi `forward()` chuyển từ Điện thoại đến iPhone 15, mã cũ chỉ lấy iPhone 15 khỏi `_forward` mà không đưa Điện thoại vào `_back`. Vì vậy lần `back()` tiếp theo lấy Trang chủ, thay vì Điện thoại.

Vòng lặp `back()` bốn lần tiếp tục gọi `pop()` trên `_back` rỗng. Lần gọi đó phát sinh `IndexError: pop from empty list`, làm chương trình dừng trước khi in dòng cuối.

## 2. Sửa `forward()` và chạy tay lại dòng thứ tư

Cách sửa: chỉ khi `_forward` còn phần tử, đưa trang hiện tại vào `_back`, sau đó lấy trang trên đỉnh `_forward` làm trang hiện tại.

Sau hai lần `back()`, trạng thái là: current = Điện thoại, `_back = [Trang chủ]`, `_forward = [Ốp lưng, iPhone 15]`.

- `forward()`: đưa Điện thoại vào `_back`, lấy iPhone 15 khỏi `_forward`.
- Trạng thái mới: current = iPhone 15, `_back = [Trang chủ, Điện thoại]`, `_forward = [Ốp lưng]`.
- `back()` tiếp theo đưa iPhone 15 vào `_forward`, lấy Điện thoại khỏi `_back`.
- Kết quả đúng: current = Điện thoại.

## 3. Sửa `visit()`

Khi mở một trang mới, lịch sử tiến tới cũ không còn hợp lệ vì người dùng đã rẽ sang một nhánh duyệt mới. Do đó `visit(page)` phải gọi `_forward.clear()` sau khi lưu trang hiện tại vào `_back` và trước khi cập nhật trang hiện tại.

Nếu không xóa `_forward`, sau khi mở Sạc dự phòng, nút Tiến tới vẫn lấy được iPhone 15 từ lịch sử cũ. Sau khi sửa, `_forward` rỗng nên `forward()` giữ nguyên trang Sạc dự phòng.

## 4. Sửa `back()`

Kiểm tra `_back` trước khi gọi `pop()`. Nếu ngăn quay lại rỗng, trả về `_current` ngay và không thay đổi bất kỳ ngăn xếp nào. Nếu còn trang, đưa trang hiện tại vào `_forward`, lấy trang trên đỉnh `_back` và trả về trang mới.

Nhờ vậy, bấm Quay lại tại Trang chủ không gây `IndexError` và trang hiện tại vẫn là Trang chủ.

## 5. So sánh với `DescriptionEditor` ở bài hoàn tác

| `ProductBrowser` | `DescriptionEditor` (hoàn tác/làm lại) |
|---|---|
| `visit(page)` – mở trang mới | Thực hiện/chốt một chỉnh sửa mới |
| `_back` – lịch sử các trang trước | Ngăn xếp các trạng thái/chỉnh sửa có thể hoàn tác |
| `_forward` – lịch sử các trang đã rời đi khi quay lại | Ngăn xếp các trạng thái có thể làm lại |
| `back()` – quay về trang trước | `undo()` – hoàn tác thao tác gần nhất |
| `forward()` – đi tới trang đã rời | `redo()` – làm lại thao tác vừa hoàn tác |
| Mở trang mới thì xóa `_forward` | Chỉnh sửa mới thì xóa lịch sử redo |

Cả hai đều dùng hai ngăn xếp để quản lý lịch sử. Mỗi lần chuyển trạng thái, trạng thái hiện tại được chuyển sang ngăn đối diện trước khi lấy trạng thái mới. Một thao tác mới làm mất hiệu lực lịch sử làm lại.

## 6. Bốn bộ dữ liệu thử

| Bộ thử | Chuỗi thao tác | Kết quả mong đợi |
|---|---|---|
| 1. Quay lại khi chưa mở trang nào | Khởi tạo `Home`; gọi `back()` | Trả về `Home`; không lỗi; hai ngăn xếp không đổi |
| 2. Tiến tới khi chưa quay lại | Khởi tạo `Home`; `visit("A")`; gọi `forward()` | Trả về `A`; không lỗi; không thay đổi lịch sử |
| 3. Quay lại hết rồi tiến tới hết | `visit("A")`, `visit("B")`; gọi `back()` ba lần; gọi `forward()` ba lần | Back lần lượt: `A`, `Home`, `Home`. Forward lần lượt: `A`, `B`, `B` |
| 4. Mở trang mới xen giữa | `visit("A")`, `visit("B")`, `back()`, `visit("X")`, `forward()`, `back()` | Sau `back()`: `A`; sau `visit("X")`: `X` và xóa lịch sử tiến tới; `forward()` vẫn là `X`; `back()` trở về `A` |

## 7. Độ phức tạp Big-O

Gọi `n` là số phần tử trong ngăn tiến tới tại thời điểm gọi `visit()`.

| Phương thức | Độ phức tạp | Giải thích |
|---|---|---|
| `visit(page)` | `O(n)` trong trường hợp xấu nhất | `append()` vào `_back` là `O(1)` trung bình; `_forward.clear()` cần giải phóng các phần tử đang có nên là `O(n)` theo số phần tử bị xóa. Nếu `_forward` rỗng thì thao tác là `O(1)` trung bình. |
| `back()` | `O(1)` trung bình | Kiểm tra rỗng, `append()` và `pop()` ở cuối list đều `O(1)` trung bình. |
| `forward()` | `O(1)` trung bình | Kiểm tra rỗng, `append()` và `pop()` ở cuối list đều `O(1)` trung bình. |

Bộ nhớ phụ trợ là `O(b + f)`, với `b` và `f` lần lượt là số trang trong hai ngăn quay lại và tiến tới.
