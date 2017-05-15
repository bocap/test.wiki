**Xin chào. Bài này mình xin giới thiệu về cài đặt PostgreSQL trên môi trường Linux(mình dùng quen RHEL nên các bài viết của mình dựa trên CentOS là chủ yếu) và Windows.**

# Cài đặt PostgreSQL trên môi trường Linux

Cài đặt PostgreSQL trên môi trường linux thông thường có 2 cách. Build từ source hoặc cài đặt qua packages(rpm) có sẵn từ community. Binary từ 2 cách cài đặt này có một vài điểm nhỏ khác nhau trong file setting sau khi tạo data cluster. Ví dụ như _logging_collector_(xuất log qua file) mặc định on trên rpm và off khi build. Cài đặt qua source thì dễ tùy chỉnh các options bằng cách _configure -> build_ lại.

## Cài đặt qua source

1.  Download source  
    Tất cả các phiên bản của PostgreSQL có thể download từ [trang chủ][1]. Chọn version bạn muốn dùng cho hệ thống của bạn. Khuyến cáo bạn nên chọn rivision mới nhất vì các chỉnh sửa giữa các revision hầu hết chỉ là bug fix.


2.  Cài đặt  
    Sau khi giải nén bạn chạy lệnh _./configure_ với các options tùy thích. Bạn có thể xem ý nghĩa các options qua lệnh ./configure --help. Tiếp đó bạn dùng lệnh make và make install để cài đặt. Chú ý user chạy lệnh make install phải có quyền write thư mục bạn muốn cài đặt (option --prefix). 

	```
	[postgres@localhost src]$ ls postgresql-9.6.2.tar.gz
	postgresql-9.6.2.tar.gz
	[postgres@localhost src]$ tar xfz postgresql-9.6.2.tar.gz
	[postgres@localhost src]$ cd postgresql-9.6.2/
	[postgres@localhost postgresql-9.6.2]$ sudo mkdir -p  /usr/local/pgsql/pg9602
	[sudo] password for postgres:
	[postgres@localhost postgresql-9.6.2]$ sudo chown postgres:postgres /usr/local/pgsql/pg9602
	[postgres@localhost postgresql-9.6.2]$ ./configure --prefix=/usr/local/pgsql/pg9602 --enable-debug \
        > /dev/null
	configure: WARNING:
	*** Without Bison you will not be able to build PostgreSQL from Git nor
	*** change any of the parser definition files.  You can obtain Bison from
	*** a GNU mirror site.  (If you are using the official distribution of
	*** PostgreSQL then you do not need to worry about this, because the Bison
	*** output is pre-generated.)
	configure: WARNING:
	*** Without Flex you will not be able to build PostgreSQL from Git nor
	*** change any of the scanner definition files.  You can obtain Flex from
	*** a GNU mirror site.  (If you are using the official distribution of
	*** PostgreSQL then you do not need to worry about this because the Flex
	*** output is pre-generated.)
	[postgres@localhost postgresql-9.6.2]$ make -j 4 > /dev/null
	[postgres@localhost postgresql-9.6.2]$ make install > /dev/null
	[postgres@localhost postgresql-9.6.2]$ ll /usr/local/pgsql/pg9602/
	total 16
	drwxrwxr-x. 2 postgres postgres 4096 Apr 12 23:05 bin
	drwxrwxr-x. 6 postgres postgres 4096 Apr 12 23:05 include
	drwxrwxr-x. 4 postgres postgres 4096 Apr 12 23:05 lib
	drwxrwxr-x. 6 postgres postgres 4096 Apr 12 23:05 share
	[postgres@localhost postgresql-9.6.2]$
	```  
    **Tùy chỉnh configure đã sử dụng:** 
 
    | Tùy chọn | ý nghĩa |  
    |:---|:---|  
    | --prefix | đường dẫn thư mục cài đặt | 
    | --enable-debug | cho phép debug | 

    **Lưu ý:** 
  * PostgreSQL không cho phép khởi động bằng user root, bạn nên cài đặt bằng user thường.
  * Nếu môi trường thiếu packages **readline-devel** và **zlib-devel**, lúc chạy _./configure_ sẽ có lỗi. Bạn nên cài 2 packages và configure lại.
  * Manual của PostgreSQL viết là sử dụng gmake thay vì make, nhưng môi trường Linux gmake được link tới make.
  
	 ```
     $ ll /usr/bin/gmake  
	 lrwxrwxrwx. 1 root root 4 Nov 20 09:41 /usr/bin/gmake -> make
	```
3. Tạo database cluster  
   Cài đặt xong PostgreSQL bạn có thể tạo database cluster (nơi chứa dữ liệu cho PostgreSQL) bằng lệnh initdb.
   ```
    [postgres@localhost postgresql-9.6.2]$ /usr/local/pgsql/pg9602/bin/initdb -D /usr/local/pgsql/pg9602/data \
    --no-locale -E utf8
	The files belonging to this database system will be owned by user "postgres".
	This user must also own the server process.

	The database cluster will be initialized with locale "C".
	The default text search configuration will be set to "english".

	Data page checksums are disabled.

	creating directory /usr/local/pgsql/pg9602/data ... ok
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

		/usr/local/pgsql/pg9602/bin/pg_ctl -D /usr/local/pgsql/pg9602/data -l logfile start

	[postgres@localhost postgresql-9.6.2]$ ll /usr/local/pgsql/pg9602/data
	total 48
	drwx------. 5 postgres postgres    38 Apr 12 23:43 base
	drwx------. 2 postgres postgres  4096 Apr 12 23:43 global
	drwx------. 2 postgres postgres    17 Apr 12 23:43 pg_clog
	drwx------. 2 postgres postgres     6 Apr 12 23:43 pg_commit_ts
	drwx------. 2 postgres postgres     6 Apr 12 23:43 pg_dynshmem
	-rw-------. 1 postgres postgres  4468 Apr 12 23:43 pg_hba.conf
	-rw-------. 1 postgres postgres  1636 Apr 12 23:43 pg_ident.conf
	drwx------. 4 postgres postgres    37 Apr 12 23:43 pg_logical
	drwx------. 4 postgres postgres    34 Apr 12 23:43 pg_multixact
	drwx------. 2 postgres postgres    17 Apr 12 23:43 pg_notify
	drwx------. 2 postgres postgres     6 Apr 12 23:43 pg_replslot
	drwx------. 2 postgres postgres     6 Apr 12 23:43 pg_serial
	drwx------. 2 postgres postgres     6 Apr 12 23:43 pg_snapshots
	drwx------. 2 postgres postgres     6 Apr 12 23:43 pg_stat
	drwx------. 2 postgres postgres     6 Apr 12 23:43 pg_stat_tmp
	drwx------. 2 postgres postgres    17 Apr 12 23:43 pg_subtrans
	drwx------. 2 postgres postgres     6 Apr 12 23:43 pg_tblspc
	drwx------. 2 postgres postgres     6 Apr 12 23:43 pg_twophase
	-rw-------. 1 postgres postgres     4 Apr 12 23:43 PG_VERSION
	drwx------. 3 postgres postgres    58 Apr 12 23:43 pg_xlog
	-rw-------. 1 postgres postgres    88 Apr 12 23:43 postgresql.auto.conf
	-rw-------. 1 postgres postgres 22204 Apr 12 23:43 postgresql.conf
	[postgres@localhost postgresql-9.6.2]$
   ```
    **Tùy chỉnh initdb đã sử dụng:** 
 
    | Tùy chọn | ý nghĩa |  
    |:---|:---|  
    | -D | đường dẫn thư mục database cluster | 
    | --no-locale | sử dụng locale C cho database cluster |
    | -E utf8 | sử dụng server encoding thông dụng utf8 | 

 [1]: https://www.postgresql.org/ftp/source/
 
## Cài đặt qua packages(rpm)
1. Download rpm  

# ls postgresql96*
postgresql96-9.6.3-1PGDG.rhel7.x86_64.rpm          postgresql96-libs-9.6.3-1PGDG.rhel7.x86_64.rpm
postgresql96-contrib-9.6.3-1PGDG.rhel7.x86_64.rpm  postgresql96-server-9.6.3-1PGDG.rhel7.x86_64.rpm
# LANG=C rpm -ivh postgresql96*
warning: postgresql96-9.6.3-1PGDG.rhel7.x86_64.rpm: Header V4 DSA/SHA1 Signature, key ID 442df0f8: NOKEY
error: Failed dependencies:
        libsystemd.so.0()(64bit) is needed by postgresql96-server-9.6.3-1PGDG.rhel7.x86_64
        libsystemd.so.0(LIBSYSTEMD_209)(64bit) is needed by postgresql96-server-9.6.3-1PGDG.rhel7.x86_64
 
2. Cài đặt rpm  
 
 
 