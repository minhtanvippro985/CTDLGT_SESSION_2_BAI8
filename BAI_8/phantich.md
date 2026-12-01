Code lỗi :
- Tính thiếu trang , công thức làm tròn - (n_orders + size - 1) // size )
- Trang 1 lấy sai đơn start = page * size , bỏ qua 3 đơn mới nhất đi tới đơn 8004
phải bắt đầu từ đầu (1 - 1) * 3 = 0 đơn  , sửa thành (page - 1) * size
- Vào trang 0 , code cũ không kiểm tra nên 0 * 3 = 0 nên vô tình lấy 3 đơn mới nhất 
- orders[::-1] tạo ra danh sách đảo ngược , tốn bộ nhớ 