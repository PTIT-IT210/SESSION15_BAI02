Phần 1 - Phân tích logic: Dựa vào cơ chế của Spring Data JPA, giải thích ngắn gọn tại
sao câu lệnh UPDATE trên không tác động được vào CSDL dù không báo lỗi biên dịch.

- Do khi thực hiện các câu lệnh sql thay đổi đến dữ liệu thì cần thmee @Modifying, nếu không có
@Modyfing cho các câu lệnh sql thực hiện insert, update, delete thì câu lệnh không báo lỗi biên dịch
nhưng không thể thực thi sql đó
