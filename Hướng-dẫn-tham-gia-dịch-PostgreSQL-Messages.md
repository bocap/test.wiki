Hướng dẫn tham gia dịch messages của PostgreSQL qua tiếng Việt.
# Cách thức dịch    
1. Chuẩn bị môi trường soạn thảo.   
Chuẩn bị môi trường như bên dưới.
   1. OS: Windows    
   2. Tool soạn thảo: sử dụng tool [PoEdit](https://poedit.net/) để soạn thảo file po.   
   3. Quản lý phân công: sử dụng tool [trello](https://trello.com/)   
2. Cài đặt tool PoEdit    
3. Clone hoặc download đối tượng dịch   
Clone hoặc download branch (mỗi branch tương ứng cho một phiên bản PostgreSQL) tương ứng từ repository.    
branch cho phiên bản PostgreSQL 10: [https://github.com/PostgreSQL-Vietnam/pgtranslation/tree/PG10](https://github.com/PostgreSQL-Vietnam/pgtranslation/tree/PG10)
![pgvn messages repository](https://www.postgresql.vn/images/pg_translate1.jpg)
Đối tượng dịch là những file .po (hiện tại có 23 file) trong thư mục sau giải nén (hoặc clone) của bạn tải về.    
![Đối tượng file cần dịch](https://www.postgresql.vn/images/pg_translate2.jpg)
4. Đăng ký tài khoản trello    
Để nội dung dịch không trùng lặp nhau. Dự án quản lý phân công công việc bằng tool trello.    
Bạn đăng ký tài khoản trên: [https://trello.com/](https://trello.com/)    
Admin sẽ invite bạn vào dự án.

5. Sử dụng trello để đánh dấu file po muốn dịch   
Các task thực hiện dịch file po đã được liệt kê trong dự án trên trello.    
Bạn muốn dịch file nào thì chọn file đó trong mục "To Do". Chọn members là bạn rồi kéo qua bên "Doing" (Comment thêm nội dung tiến độ được vào thì tốt).
![Giao diện trello](https://www.postgresql.vn/images/pg_translate3.jpg)
6. Thực hiện dịch   
Sử dụng tool PoEdit để thực hiện dịch file po đã chọn trên mục 5.

7. Review
Thực hiện cross-review cho từng file po.
Sau khi hoàn thành file .po nào đó bạn nhờ member khác review. Thực hiện qua [mailing list](mailto:pgvn_translators@postgresql.vn) của nhóm hay qua trello.

7. upload file   
File dịch xong xin vui lòng commit vào branch tương ứng hoặc gửi qua [mailing list](mailto:pgvn_translators@postgresql.vn) của nhóm cho Admin

8. Liên hệ với PostgreSQL community
   Admin sẽ liên hệ với PostgreSQL community để merge file po vào PostgreSQL.

# Tham khảo
## Project được quản lý trên link github bên dưới:   

   [https://github.com/PostgreSQL-Vietnam/pgtranslation](https://github.com/PostgreSQL-Vietnam/pgtranslation)

   Mỗi branch quản lý một dự án dịch cho một phiên bản PostgreSQL.

## Hướng dẫn dịch từ community
   [Wiki page](https://wiki.postgresql.org/wiki/NLS)     
   [Manual](https://www.postgresql.org/docs/current/static/nls-translator.html)
