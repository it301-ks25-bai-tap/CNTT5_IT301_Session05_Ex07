# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên ["A", "B", "C"]

Ban đầu `_size = 3`, `_data = ['A', 'B', 'C']`. Chạy `pop(0)` trên mã hiện tại (`for j in range(0, 2)`):
- `j = 0`: `self._data[0] = self._data[1]` $\rightarrow$ `_data = ['B', 'B', 'C']`, `_size = 3`.
- `j = 1`: `self._data[1] = self._data[2]` $\rightarrow$ `_data = ['B', 'C', 'C']`, `_size = 3`.

**Các bước còn thiếu so với đặc tả:**
1. Thiếu giảm kích thước: `self._size -= 1`.
2. Thiếu xóa tham chiếu thừa ở ô cuối cũ: `self._data[self._size] = None`.

## 2. Vì sao "Chè" vẫn trong giỏ

- Khi gọi `basket.pop()` lần đầu (`index = -1`), `_normalize_index(-1)` đổi thành `index = 4`, nên `value` lấy đúng `self._data[4] == "Chè"`.
- Vòng dịch `range(4, 4)` không chạy lượt nào, và vì `pop` cũ không giảm `_size` (vẫn là `5`) cũng không đặt `_data[4] = None`, nên `items()` duyệt từ `0` đến `4` vẫn đọc lại `"Chè"` ở ô cuối.

## 3. Chạy tay remove("Trà đá") (mã hiện tại)

Sau hai lần `pop` trên mã cũ, `_size = 5` và `_data = ['Trà đá', 'Bánh mì', 'Trà đá', 'Chè', 'Chè']`.
Chạy `remove("Trà đá")` trên mã cũ (`for j in range(5)`):

| `j` | `_size` | `_data` sau vòng |
|---:|---:|---|
| `0` | `5` | Khớp tại `j=0`, gọi `pop(0)` $\rightarrow$ `['Bánh mì', 'Trà đá', 'Chè', 'Chè', 'Chè']` |
| `1` | `5` | Khớp tiếp tại `j=1` (vì `'Trà đá'` thứ 2 bị dồn lên ô `1`), gọi `pop(1)` $\rightarrow$ `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` |
| `2` | `5` | `'Chè' != 'Trà đá'`, không gọi `pop` $\rightarrow$ `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` |
| `3` | `5` | `'Chè' != 'Trà đá'`, không gọi `pop` $\rightarrow$ `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` |
| `4` | `5` | `'Chè' != 'Trà đá'`, không gọi `pop` $\rightarrow$ `['Bánh mì', 'Chè', 'Chè', 'Chè', 'Chè']` |

- **Vì sao vòng lặp không dừng sau lần khớp đầu:** Vì trong nhánh `if self._data[j] == value: self.pop(j)` thiếu `return` (hoặc `break`), nên vòng `for` tiếp tục chạy hết các chỉ số còn lại (và sau vòng lặp cũng thiếu `raise ValueError("không tìm thấy món")` khi không tìm thấy).

## 4. Hai món trùng liền nhau

Giả sử đã sửa đúng `pop` (có giảm `_size` và gán `None` ở ô cuối), nhưng `remove` vẫn **không dừng** sau lần khớp đầu trên giỏ 3 món `["Trà đá", "Trà đá", "Chè"]` (`_size = 3`):
- `range(self._size)` cố định dãy `0, 1, 2`.
- Tại `j = 0`: khớp `"Trà đá"` đầu, gọi `pop(0)` $\rightarrow$ ly `"Trà đá"` thứ 2 dồn lên ô `0`, `"Chè"` dồn lên ô `1`, `_size` còn `2`, `_data[2] = None`.
- Tại `j = 1`: chỉ số tăng sang `1` nên **bỏ sót** ly `"Trà đá"` thứ 2 đang nằm ở ô `0` và chỉ kiểm tra `"Chè"` (nếu phía sau có thêm `"Trà đá"` khác dồn vào ô `1` thì lại bị xóa nhầm).
- Tại `j = 2`: vượt quá `_size = 2` mới và so sánh nhầm vào ô rác `None` ở cuối mảng (nếu `value` là `None` còn văng `IndexError` khi gọi `pop(2)`).

## 5. checks, moves; Big-O

Với giỏ hàng có $n$ món:

| Món ở | `checks` | `moves` |
|---|---:|---:|
| đầu (`index = 0`) | `1` | `n - 1` |
| cuối (`index = n - 1`) | `n` | `0` |
| không có | `n` | `0` |

- **Big-O của `remove`:** Thời gian là **$O(n)$** trong mọi trường hợp (ở đầu thì dịch $n - 1$ phần tử, ở cuối hoặc không có thì duyệt $n$ lần kiểm tra), bộ nhớ phụ là **$O(1)$**.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Giỏ một món `Basket(["Phở"])`, `pop()` | Trả `"Phở"`, `items() == []`, `len == 0` | Đúng (`"Phở"`, `[]`, `0`) |
| `pop` trên giỏ rỗng `Basket([])` | Báo `IndexError` | Đúng (`IndexError`) |
| Hai món trùng liền nhau `Basket(["Phở", "Trà", "Trà", "Chè"])`, `remove("Trà")` | `['Phở', 'Trà', 'Chè']`, `checks == 2` | Đúng (`['Phở', 'Trà', 'Chè']`, `checks == 2`) |
| Bỏ món không có `Basket(["Phở"])`, `remove("Cơm")` | Báo `ValueError("không tìm thấy món")`, giỏ còn `['Phở']` | Đúng (`ValueError`, `['Phở']`) |
