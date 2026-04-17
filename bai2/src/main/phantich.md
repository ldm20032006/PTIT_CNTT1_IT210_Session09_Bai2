### Phân tích logic

Đoạn `if (guestName == null)` là **vô dụng trong lần truy cập đầu tiên** vì nó **không bao giờ được thực thi**.

Nguyên nhân:
- Annotation `@CookieValue("guest_name")` mặc định có `required = true`
- Khi người dùng truy cập lần đầu, **chưa có cookie `guest_name`**
- Spring sẽ **ném exception (`MissingCookieValueException`) ngay trong bước binding**
- Request bị dừng (HTTP 400), **method `homePage` không được gọi**

Hệ quả:
- Biến `guestName` không bao giờ nhận giá trị `null` trong method
- Câu `if (guestName == null)` **không có cơ hội chạy** → trở thành **dead code**

Kết luận:
Muốn xử lý trường hợp khách lần đầu, cần cho phép cookie có thể thiếu:
