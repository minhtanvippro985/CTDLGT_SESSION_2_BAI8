Code lỗi :
- Tính thiếu trang , công thức làm tròn - (n_orders + size - 1) // size )
- Trang 1 lấy sai đơn start = page * size , bỏ qua 3 đơn mới nhất đi tới đơn 8004
phải bắt đầu từ đầu (1 - 1) * 3 = 0 đơn  , sửa thành (page - 1) * size
- Vào trang 0 , code cũ không kiểm tra nên 0 * 3 = 0 nên vô tình lấy 3 đơn mới nhất 
- orders[::-1] tạo ra danh sách đảo ngược , tốn bộ nhớ


| Số đơn | `n_orders // size` | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |


2. Với trang 1 (page = 1, size = 3), mã hiện tại tính start = page * size = 1 * 3 = 3, nên bỏ qua 3 đơn mới nhất và bắt đầu từ DH8004
3. Với page = 0, công thức cũ tính start = 0 * 3 = 0 rồi cắt newest_first[0:3], nên vô tình trả về 3 đơn mới nhất thay vì báo trang không tồn tại.
* Trước khi lấy đơn, cần kiểm tra tính hợp lệ của tham số và biên trang:
  * page >= 1
  * size > 0`
  * (page - 1) * size < len(orders) (tức vị trí bắt đầu không vượt quá số đơn hiện có; nếu vi phạm thì trả về []).
  4. Với khách hàng có 50000 đơn, lát cắt `orders[::-1]` tạo ra một danh sách đảo ngược mới chứa thêm **`50.000` phần tử**


| Lượt | `i` | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | `'DH8004'` |
| 2 | 2 | `'DH8003'` |
| 3 | 1 | `'DH8002'` |

Kết quả thu được: `['DH8004', 'DH8003', 'DH8002']`.


| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | (n) |
| Sau khi sửa | O(n) | O(n) |
