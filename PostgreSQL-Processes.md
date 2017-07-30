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

