# PHÂN TÍCH LỖI – HÀNG ĐỢI TỔNG ĐÀI TIKI

## 1. Chạy tay mã nguồn hiện tại

Ban đầu: `waiting = []`

| Thao tác              | waiting (trái → phải)      |
| --------------------- | -------------------------- |
| Khởi tạo              | `[]`                       |
| add(YC01)             | `[YC01]`                   |
| add(YC02)             | `[YC01, YC02]`             |
| add(YC03)             | `[YC01, YC02, YC03]`       |
| add_urgent(GAP1)      | `[YC01, YC02, YC03, GAP1]` |
| serve() → GAP1        | `[YC01, YC02, YC03]`       |
| serve() → YC03        | `[YC01, YC02]`             |
| serve() → YC02        | `[YC01]`                   |
| add(YC04)             | `[YC01, YC04]`             |
| serve() → YC04        | `[YC01]`                   |
| serve() → YC01        | `[]`                       |
| serve() lần tiếp theo | Gây IndexError             |

**Kết luận:** Hàng đang hoạt động như ADT Stack (ngăn xếp – LIFO), không phải Queue (hàng đợi – FIFO), vì sử dụng `append()` và `pop()`.

## 2. Vì sao GAP1 vẫn được phục vụ đầu tiên?

Mã hiện tại sử dụng `append()` trong cả `add()` và `add_urgent()`, nên GAP1 được thêm vào cuối hàng.

Sau đó `serve()` sử dụng `pop()` lấy phần tử cuối cùng. Vì vậy GAP1 được phục vụ đầu tiên chỉ do nó được thêm cuối cùng.

Nếu thêm một yêu cầu thường YC04 sau GAP1, YC04 cũng được thêm vào cuối hàng và sẽ được phục vụ trước GAP1.

## 3. Sửa serve() và add_urgent()

- `add_urgent(code)` sử dụng `appendleft(code)` để đưa yêu cầu gấp lên đầu hàng.
- `serve()` sử dụng `popleft()` để lấy yêu cầu ở đầu hàng.

Với hai yêu cầu gấp G1 rồi G2:

- G1 được thêm vào đầu hàng.
- G2 tiếp tục được thêm vào đầu hàng.
- G2 đứng trước G1 và được phục vụ trước.

Điều này đúng đặc tả: yêu cầu gấp đến sau được đứng trước yêu cầu gấp đến trước.

## 4. Xử lý hàng rỗng

Trước khi lấy phần tử, cần kiểm tra:

```python
if not self.waiting:
    return None
```

Không ghi `None` vào `recent` vì `None` không phải mã yêu cầu đã được phục vụ. Danh sách gần nhất chỉ lưu những yêu cầu thực sự được phục vụ thành công.

## 5. Phân tích recent

`recent` sử dụng `deque(maxlen=3)` và `appendleft()`.

Khi đã có đủ 3 mã, nếu thêm mã mới vào bên trái thì mã cũ nhất ở bên phải sẽ tự động bị loại bỏ.

Ví dụ:

- Trước: `[YC03, YC02, YC01]`
- Thêm YC04: `[YC04, YC03, YC02]`
- YC01 tự động bị loại bỏ.

Nếu đổi sang `append()`:

- Mã mới được thêm vào bên phải.
- Mã cũ nhất ở bên trái tự động bị loại bỏ.
- Khi đó `recent_list()` phải trả về `list(reversed(self.recent))` để bảo đảm mã mới nhất đứng trước.

## 6. Bốn bộ dữ liệu kiểm thử

### Test 1: Hàng rỗng

Đầu vào:

- Khởi tạo SupportDesk.
- Gọi serve().

Kết quả mong đợi:

- serve() trả về None.
- recent_list() trả về [].

### Test 2: Chỉ có yêu cầu gấp

Đầu vào:

- add_urgent("G1")
- add_urgent("G2")
- add("YC01")

Thứ tự phục vụ mong đợi:

- G2
- G1
- YC01

Danh sách gần nhất: `[YC01, G1, G2]`.

### Test 3: Phục vụ 5 lượt rồi xem gần nhất

Đầu vào:

- Thêm YC01, YC02, YC03, YC04, YC05.
- Phục vụ 5 lượt.

Kết quả phục vụ:

- YC01, YC02, YC03, YC04, YC05.

Danh sách gần nhất: `[YC05, YC04, YC03]`.

### Test 4: Xen kẽ thêm và phục vụ

Đầu vào:

- add(YC01)
- add(YC02)
- serve()
- add_urgent(G1)
- add(YC03)
- serve()
- serve()

Kết quả phục vụ:

- YC01
- G1
- YC02

Danh sách gần nhất: `[YC02, G1, YC01]`.

## 7. Độ phức tạp thuật toán

| Phương thức      | Thao tác                                 | Big-O |
| ---------------- | ---------------------------------------- | ----- |
| add(code)        | append()                                 | O(1)  |
| add_urgent(code) | appendleft()                             | O(1)  |
| serve()          | popleft()                                | O(1)  |
| recent_list()    | Chuyển deque tối đa 3 phần tử thành list | O(1)  |

Kết luận: Sử dụng deque giúp các thao tác thêm và lấy phần tử ở hai đầu hàng đợi có độ phức tạp O(1), phù hợp với hệ thống tổng đài có nhiều yêu cầu hỗ trợ.
