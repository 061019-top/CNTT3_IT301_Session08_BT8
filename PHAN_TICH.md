# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

- Sau `play_first()`, `current` trỏ tới node `ZM001`.
- Sau `next_song()`, `current` dời theo `next` sang node **`ZM002`**.
- Trong mã cũ, `prev_song()` viết nhầm `self.current = self.current.next` nên lại dời `current` theo liên kết **`next`** (tiến về phía sau) tới node **`ZM003`**, thay vì lùi về `ZM001`.

## 2. Dòng lệnh cần sửa trong prev_song

Trong `prev_song()`, cần sửa dòng gán `self.current = self.current.next` thành:

```python
self.current = self.current.prev
```

*(Sau khi đã kiểm tra `self.current is not None` và `self.current.prev is not None`.)*

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

- Khi `current` đang ở node cuối `ZM003`, con trỏ `current.next` có giá trị là **`None`**.
- Lần bấm `prev_song()` thứ hai ở mã cũ thực hiện `self.current = self.current.next`, làm cho `self.current` trở thành **`None`**.
- Ngay dòng tiếp theo, lệnh `return "Đang phát: " + self.current.value` truy cập thuộc tính `.value` trên `None`, nên Python báo **`AttributeError: 'NoneType' object has no attribute 'value'`**.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

- Khi lỗi xảy ra (hoặc khi đã gán `self.current = None`), con trỏ `current` đã bị ghi đè mất tham chiếu tới node cuối/đầu, nên **trình phát không còn biết bài đang phát là bài nào nữa** (mất dấu bài hát, màn hình bị treo khi người dùng bấm tiếp).
- Vì thế **bắt buộc phải kiểm tra biên trước khi dời `current`**: nếu `current.next is None` (khi bấm `next_song`) hoặc `current.prev is None` (khi bấm `prev_song`), hàm trả về thông báo biên ngay và **không sửa `self.current`**, giúp trình phát giữ nguyên bài đang phát.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

Giả sử đã kiểm tra `self.current is not None`:
- **Đang ở bài cuối:** `self.current.next is None`
- **Đang ở bài đầu:** `self.current.prev is None`

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

- Với trình phát mới mở (`new_player = Player()`), `self.current` có giá trị là **`None`** (chưa phát bài nào).
- Trong mã cũ, khi gọi `new_player.next_song()`, lệnh ở dòng `self.current = self.current.next` truy cập `.next` trên `None` nên báo **`AttributeError: 'NoneType' object has no attribute 'next'`**.

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

- **Mã hiện tại:** gán `self.current = self.head` (tức `None`), rồi thực hiện `return "Đang phát: " + self.current.value` $\implies$ báo lỗi **`AttributeError: 'NoneType' object has no attribute 'value'`**.
- **Cách sửa:** kiểm tra `if self.head is None:` trước khi gán `current` và trả về chuỗi `"Danh sách phát đang trống."`.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

- Với **danh sách liên kết đôi**, cả `next_song()` (đi theo `current.next`) và `prev_song()` (đi theo `current.prev`) chỉ cần **1 bước ($O(1)$)**, bất kể danh sách có 3 bài hay 3.000 bài.
- Nếu dùng **danh sách liên kết đơn** (chỉ có `next`, không có `prev`): nút "Bài trước" không thể lùi trực tiếp từ `current`; muốn tìm node đứng ngay trước `current` phải duyệt từ `head` cho tới khi gặp node có `node.next is current`. Thao tác này tốn tối đa **$n - 1$ bước ($O(n)$)** với danh sách $n$ bài (ví dụ tới ~3.000 bước nếu đang ở cuối danh sách 3.000 bài).

## Bảng trạng thái (sau khi sửa)

| Thao tác | `current` trước | `current` sau | Thông báo trả về |
|---|---|---|---|
| `play_first()` | `None` | `ZM001` | `"Đang phát: ZM001"` |
| `next_song()` | `ZM001` | `ZM002` | `"Đang phát: ZM002"` |
| `prev_song()` | `ZM002` | `ZM001` | `"Đang phát: ZM001"` |
| `prev_song()` | `ZM001` | `ZM001` *(giữ nguyên)* | `"Đã ở bài đầu, không thể lùi."` |
| `next_song()` ở `ZM003` | `ZM003` | `ZM003` *(giữ nguyên)* | `"Đã ở bài cuối, không thể chuyển tiếp."` |
