# Cấu trúc processes của PostgreSQL
Khác với một số RDBMS khác sử dụng thread để xử lý, PostgreSQL sử dụng mỗi process cho những chức năng riêng biệt. Sau khi khởi tạo database và khởi động server, PostgreSQL sẽ có những processes như bên dưới.

`[postgres@ip-172-31-31-242 ~]$ ps -ef | grep `head -1 $PGDATA/postmaster.pid  `
`postgres 17397     1  0 Apr11 pts/3    00:06:44 /usr/pgsql-9.6/bin/postgres  `
`postgres 17398 17397  0 Apr11 ?        00:00:33 postgres: logger process   `
`postgres 17400 17397  0 Apr11 ?        00:00:18 postgres: checkpointer process  `
`postgres 17401 17397  0 Apr11 ?        00:01:24 postgres: writer process   `
`postgres 17402 17397  0 Apr11 ?        00:01:31 postgres: wal writer process  `
`postgres 17403 17397  0 Apr11 ?        00:06:13 postgres: autovacuum launcher process  `
`postgres 17404 17397  0 Apr11 ?        00:11:30 postgres: stats collector process  `
`postgres  7205 17397  0 03:23 ?        00:00:00 postgres: postgres postgres [local] idle  `

Cấu trúc tổng quan của các Processes có thể hiểu như bên dưới.

![PostgreSQL processes](http://www.postgresql.vn/blog/images/pg_processes.jpg)

## Postmaster Process
 Là process khởi tạo đầu tiên sau khi server khởi động. Process này đảm nhiệm việc khởi động hoặc dừng các process khác nếu cần hoặc có yêu cầu.
 Sau khi khởi động Postmaster sẽ khởi động các processes thường trực như bên dưới để PostgreSQL server có thể hoạt động.
* logger process
* checkpointer process
* writer process
* wal writer process
* autovacuum launcher process (process này không khởi động khi parameter autovacuum = off)
* stats collector process
 Tiếp đó Postmaster sẽ thực hiện vòng lặp của mình, nếu có yêu cầu kết nối thoả mãn yêu cầu authenticate, hoặc khởi động các tiến trình thường trực khi bị lỗi.
 Khi có yêu cầu shutdown từ người dùng (pg_ctl stop), Postmaster sẽ gửi các signal tương ứng tới từng server processes.

## logger process  
 Process này đảm nhiệm việc ghi log của PostgreSQL.

## checkpointer process  
 Process này chủ yếu giữ vai trò thực hiện [checkpoint](http://www.postgresql.vn/blog/checkpoint) (đồng bộ dữ liệu từ bộ nhớ đệm xuống vùng lưu trữ) khi cần thiết.

## writer process  
 Hay còn gọi là background writer process, process này kết hợp với checkpointer process để đảm bảo việc ghi dữ liệu từ bộ đệm xuống vùng lưu trữ. Thông thường khi checkpoint không hoạt động, process này sẽ ghi từng chút một dữ liệu xuống vùng lưu trữ. Để hiểu thêm về background writer process xin vui lòng tham khảo ở manual [tại đây](https://www.postgresql.org/docs/current/static/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-BACKGROUND-WRITER).

## wal writer process  
 Đảm nhiệm việc đồng bộ WAL từ bộ nhớ đệm xuống vùng lưu trữ. Thông thường WAL sẽ được ghi từ bộ đệm xuống vùng lưu trữ khi transaction được commit. Nếu dữ liệu đệm của WAL trên bộ nhớ đệm vượt quá parameter [wal_buffers](https://www.postgresql.org/docs/current/static/runtime-config-wal.html#GUC-WAL-BUFFERS) dữ liệu WAL trên vùng nhớ đệm sẽ tự động ghi xuống vùng lưu trữ dữ liệu thông qua process này.

## autovacuum launcher process

 

