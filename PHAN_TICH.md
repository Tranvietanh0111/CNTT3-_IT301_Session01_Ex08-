# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 |	6//3=2  |2 |
| 7 |7//3=2 |3 |
| 0 | 0//3=0| 0|

Công thức làm tròn lên:(n_orders+size-1)//size

## 2. start của trang 1 và công thức đúng
mã hiện tại tính start = page x size = 1*3 = 3
đơn mới nhất DH8007 nằm ở vị trí 0
sửa thành start = (page - 1) x size.
## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
start = 0 x 3 = 0 là vtri đươn mới nhất nên newest_first[0:3] trả về ba đơn mới nhất
Trước khi lấy đơn phải kiểm tra page >= 1,trang 0 và số âm và trang quá số trang trả về list rỗng

## 4. Bộ nhớ phụ của orders[::-1]
orders[::-1] tạo một list mới có 50000 phần tử
Bộ nhớ phụ của get_page  là O(n)

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3| DH8004|
| 2 | 2| DH8003|
| 3 |1 | DH8002
first = n - 1 - (page - 1) * size
first = 7 - 1 - (2 - 1) * 3 = 3
last = max(3 - 3, -1) = 0, nên i chạy 3, 2, 1


## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa |O(n) |O(n) |
| Sau khi sửa | O(size)| O(size)|
