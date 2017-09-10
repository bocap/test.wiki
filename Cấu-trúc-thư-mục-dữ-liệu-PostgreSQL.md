# Thư mục dữ liệu PostgreSQL
Để chạy 1 câu lệnh SQL, tạo bảng dữ liệu, hay lưu trữ dữ liệu PostgreSQL cũng như các RDBMS khác chúng ta cần 1 thư mục chứa dữ liệu, PostgreSQL gọi đó là database cluster. Sau khi cài đặt PostgreSQL, database cluster được tạo ra bởi lệnh initdb. Nếu cài đặt qua installer trên Windows, database cluster sẽ tự động được tạo ra trong quá trình cài đặt.

# Tạo thư mục dữ liệu
PostgreSQL tạo thư mục dữ liêu bởi câu lệnh initdb.
```
DangnoMacBook-Pro:postgres bocap$ initdb --no-locale -E utf8 -D /usr/local/pgsql/pg9600/data
The files belonging to this database system will be owned by user "dangminhanh".
This user must also own the server process.

The database cluster will be initialized with locale "C".
The default text search configuration will be set to "english".

Data page checksums are disabled.

fixing permissions on existing directory /usr/local/pgsql/pg9600/data ... ok
creating subdirectories ... ok
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting dynamic shared memory implementation ... posix
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok

WARNING: enabling "trust" authentication for local connections
You can change this by editing pg_hba.conf or using the option -A, or
--auth-local and --auth-host, the next time you run initdb.

Success. You can now start the database server using:

    pg_ctl -D /usr/local/pgsql/pg9600/data -l logfile start

DangnoMacBook-Pro:postgres bocap$ 
```

kiểm tra thư mục
```
DangnoMacBook-Pro:postgres dangminhanh$ ls -l /usr/local/pgsql/pg9600/data
total 88
-rw-------   1 dangminhanh  wheel      3 Sep 10 22:31 PG_VERSION
drwx------   5 dangminhanh  wheel    170 Sep 10 22:31 base
drwx------  61 dangminhanh  wheel   2074 Sep 10 22:31 global
drwx------   2 dangminhanh  wheel     68 Sep 10 22:31 pg_commit_ts
drwx------   2 dangminhanh  wheel     68 Sep 10 22:31 pg_dynshmem
-rw-------   1 dangminhanh  wheel   4513 Sep 10 22:31 pg_hba.conf
-rw-------   1 dangminhanh  wheel   1636 Sep 10 22:31 pg_ident.conf
drwx------   5 dangminhanh  wheel    170 Sep 10 22:31 pg_logical
drwx------   4 dangminhanh  wheel    136 Sep 10 22:31 pg_multixact
drwx------   3 dangminhanh  wheel    102 Sep 10 22:31 pg_notify
drwx------   2 dangminhanh  wheel     68 Sep 10 22:31 pg_replslot
drwx------   2 dangminhanh  wheel     68 Sep 10 22:31 pg_serial
drwx------   2 dangminhanh  wheel     68 Sep 10 22:31 pg_snapshots
drwx------   2 dangminhanh  wheel     68 Sep 10 22:31 pg_stat
drwx------   2 dangminhanh  wheel     68 Sep 10 22:31 pg_stat_tmp
drwx------   3 dangminhanh  wheel    102 Sep 10 22:31 pg_subtrans
drwx------   2 dangminhanh  wheel     68 Sep 10 22:31 pg_tblspc
drwx------   2 dangminhanh  wheel     68 Sep 10 22:31 pg_twophase
drwx------   4 dangminhanh  wheel    136 Sep 10 22:31 pg_wal
drwx------   3 dangminhanh  wheel    102 Sep 10 22:31 pg_xact
-rw-------   1 dangminhanh  wheel     88 Sep 10 22:31 postgresql.auto.conf
-rw-------   1 dangminhanh  wheel  22728 Sep 10 22:31 postgresql.conf
DangnoMacBook-Pro:postgres dangminhanh$ 
```

Khởi động server từ thư mục dữ liệu đã tạo.

