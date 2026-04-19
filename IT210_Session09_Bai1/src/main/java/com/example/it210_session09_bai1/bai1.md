# Phần 1 - Phân tích logic

* Khi thêm sản phẩm, giỏ hàng được lưu bằng `request.setAttribute()`

* Sau đó dùng `redirect:/checkout` → tạo **request mới**

* Sang trang `/checkout`, `request` cũ không còn → không lấy được giỏ hàng

## Kết luận

Giỏ hàng bị mất do:

* `HttpServletRequest` chỉ dùng trong 1 request
* `redirect` làm tạo request mới → mất dữ liệu
