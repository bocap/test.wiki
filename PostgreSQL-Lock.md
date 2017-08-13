# Lock
 Cũng như các RDBMS khác. PostgreSQL cung cấp chức năng cho phép nhiều người dùng có thể truy cập và xử lý dữ liệu dữ liệu cùng một lúc mà không xảy ra xung đột. Tuỳ thuộc vào mức độ phân ly transaction (transaction isolation level) của PostgreSQL mà dữ liệu được nhìn thấy, xử lý như thế nào trong mỗi transaction. Để thực hiện các xử lý này mỗi khi xử lý một tài nguyên (ví dụ như bảng dữ liệu, dòng dữ liệu), phải có cơ chế lock tài nguyên này lại không cho tiến trình khác có thể can thiệp vào được.  
 PostgreSQL cung cấp nhiều kiểu lock để xử lý dữ liệu trong bảng như bên dưới. Ví dụ như khi bạn SELECT nội dung, đối tượng SELECT này (bảng dữ liệu) sẽ bị yêu cầu ACCESS SHARE lock, khi UPDATE dữ liệu đối tượng UPDATE, DELETE này (dòng dữ liệu) sẽ bị yêu cầu, sau khi lock thành công lock này sẽ tồn tại tới khi Transaction trong phiên làm việc đó kết thúc.  

## Các kiểu lock trên PostgreSQL
