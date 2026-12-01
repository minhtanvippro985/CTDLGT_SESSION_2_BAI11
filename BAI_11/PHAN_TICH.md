# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | int | int , giá giảm , làm tròn tối thiểu 1000 | Gía sau làm tròn nhỏ hơn 1000  |
| `apply_discount_in_place(prices, percent)` | list , int | None |Có thể làm prices bị sửa dở dang nếu lỗi phát sinh sau khi đã ghi đè một số phần tử |
| `discounted_copy(prices, percent)` | list , int | [] trả về list mới , list[int] chứa giá giảm theo thứ tự | ValueError("Phần trăm giảm phải từ 1 đến 90."), không sửa prices |
| `total_after_discount(prices, percent)` | list , int | int: tổng giá sau giảm của tất cả sản phẩm | ValueError("Phần trăm giảm phải từ 1 đến 90.")|

## 2. Công thức làm tròn xuống đến nghìn đồng

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | 220 150| 220 000 |
| 99.000 | 84 150 | 84 000  |
| 1.500 | 1 275 | 1 000|

## 3. Hình các list trong bộ nhớ sau mỗi hàm
Giả sử ban đầu prices trỏ tới danh sách gốc [259000, 99000, 1490000, 1500]
+ apply_discount -> [220000, 84000, 1266000, 1000]
+ discounted_copy -> price [259000, 99000, 1490000, 1500] , preview [220000, 84000, 1266000, 1000]
+ total_after_discount -> prices [259000, 99000, 1490000, 1500] , total 1571000
## 4. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1) | O(1) |
| `apply_discount_in_place` |O(n) | O(1) |
| `discounted_copy` | O(n) | O(n) |
| `total_after_discount` | O(n) | O(1) |

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè:

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không
+Mỗi lần kiểm tra chỉ tốn thời gian hằng số O(1), nên không làm thay đổi độ phức tạp
+ List có bị giảm giá dở không? , nếu percent không hợp lệ 