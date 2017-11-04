# Lời mở đầu  
Chào các bạn, chắc hẳn lúc mới đầu sử dụng PostgreSQL bạn đã có lúc tự hỏi phải thiết lập cấu hình từ file cấu hình nào, PostgreSQL có những file cấu hình gì. Làm như thế nào để cấu hình,.. Bài viết này sẽ cố gắng đưa ra cách nhìn tổng quan về setting files, cách thiết lập, và một số point khi thiết lập.  

## PostgreSQL setting files  
Tới phiên bản PostgreSQL 10, PostgreSQL có những file settings như bên dưới. 
> PostgreSQL 10 có nhiều thay đổi về file name, parameter name,... But may mắn là tên file setting thì không có thay đổi.

```
DangnoMacBook-Pro:~ bocap$ ll $PGDATA | grep conf
-rw-------   1 bocap  wheel   4469 Nov  1 20:42 pg_hba.conf
-rw-------   1 bocap  wheel   1636 Sep 10 23:19 pg_ident.conf
-rw-------   1 bocap  wheel     88 Sep 10 23:19 postgresql.auto.conf
-rw-------   1 bocap  wheel  22321 Nov  1 20:45 postgresql.conf
DangnoMacBook-Pro:~ bocap$ 
```  

| File Setting  | Mục đích sử dụng | Cách phản ảnh sau config |
| ------------- |:----------------|:-------------------------| 
| pg_hba.conf   | File cấu hình xác thực cho PostgreSQL server. Chỉ những host được cấu hình cho phép từ file này mới được phép xác thực tới server. File này cũng cấu hình phương pháp xác thực tới server. Ví dụ: trust(không xác thực password), password(plain text password), md5(xác thực bằng password được hash md5), ident(sử dụng xác thực thông qua OS user), ...| reload |
| pg_ident.conf | File cấu hình mapping cho OS user với PostgreSQL trong trong phương pháp xác thực | reload |
| postgresql.auto.conf | Được thêm vào PostgreSQL 9.4, file này có nội dung được ghi vào khi thực hiện lệnh ALTER SYSTEM để thay đổi parameters. Khuyến cáo là không nên chỉnh sửa trực tiếp file này. | reload, restart |
| postgresql.conf | File cấu hình chính của PostgreSQL Server. | reload, restart |
| recovery.conf | sử dụng khi restore dữ liệu từ basebackup hoặc dùng trong cấu hình standby | restart |

Như trên có 2 cách phản ảnh parameters sau khi đã config(thay đổi giá trị paramter).  
Reload là cách làm cho các process đọc lại file config mà không làm ảnh hưởng tới Application.  
```
DangnoMacBook-Pro:~ bocap$ pg_ctl reload
server signaled
LOG:  received SIGHUP, reloading configuration files
LOG:  parameter "archive_command" removed from configuration file, reset to default
DangnoMacBook-Pro:~ bocap$ 
```
Restart là hình thức phản ảnh parameters bằng cách khởi động lại server. Cách này làm toàn bộ connections bị disconnect, nên phải khởi động lại Application. Nên nếu không cần thiết thì không dùng cách này.  
```
DangnoMacBook-Pro:~ bocap$ pg_ctl restart 
waiting for server to shut down....LOG:  received fast shutdown request
LOG:  aborting any active transactions
LOG:  autovacuum launcher shutting down
LOG:  shutting down
LOG:  database system is shut down
 done
server stopped
server starting
DangnoMacBook-Pro:~ bocap$ 
```

***
## pg_hba.conf  
File cấu hình này có thể thay đổi bằng cách reload mà không cần restart server.  

