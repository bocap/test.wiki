# VACUUM và chức năng autovacuum
Tại sao PostgreSQL cần VACUUM ?  
1. Dung lượng đĩa cứng có thể full   
 Khác với các RDBMS khác (như MySQL), khi người dùng chạy lệnh DELETE hay UPDATE, PostgreSQL không xoá dữ liệu cũ đi luôn mà chỉ đánh dấu "đó là dữ liệu đã bị xoá".  
Nên nếu liên tục INSERT/DELETE hoặc UPDATE dữ liệu mà không có cơ chế xoá dữ liệu dư thừa thì dung lượng ổ cứng tăng dẫn đến full.  

2. Lỗi (dữ liệu bị vô hiệu) khi Wraparound Transaction ID  
 PostgreSQL sử dụng 32 bit Transaction ID (XID) để quản lý transaction.
Mỗi một record dữ liệu đều có thông tin về XID. Khi dữ liệu được tham chiếu PostgreSQL sử dụng thông tin XID này so sánh với XID hiện tại để đánh giá dữ liệu này có hữu hiệu không. Dữ liệu đang tham chiếu có XID lớn hơn XID hiện tại là dữ liệu không hữu hiệu.
Khi sử dụng hết 32 bit XID (khoảng 4 tỷ transactions), để sử dụng tiếp XID sẽ được reset về ban đầu (0). Nếu không có cơ chế chỉnh lại XID trong data thì mỗi lần reset XID, dữ liệu hiện tại sẽ trống trơn (dữ liệu hiện tại luôn có XID lớn hơn XID đã reset (0)).

VACUUM có chức năng giải quyết những vấn đề như trên(1).  

> (1) transaction(Giao dịch cơ sở dữ liệu): Định nghĩa từ [wikipedia](https://vi.wikipedia.org/wiki/Giao_d%E1%BB%8Bch_c%C6%A1_s%E1%BB%9F_d%E1%BB%AF_li%E1%BB%87u): Giao dịch cơ sở dữ liệu (database transaction) là đơn vị tương tác của một hệ quản lý cơ sở dữ liệu hoặc các hệ tương tự, mỗi giao dịch được xử lý một cách nhất quán và tin cậy mà không phụ thuộc vào các giao dịch khác. Một hệ cơ sở dữ liệu lý tưởng sẽ phải bảo đảm toàn bộ các tính chất ACID cho mỗi giao dịch. Trên thực tế, các tính chất này thường được nới lỏng để giúp việc thực thi đạt hiệu quả hơn.    

## VACUUM thực hiện những công việc gì

* Lấy lại dữ liệu dư thừa để tái sử dụng  
* Cập nhật thông tin thống kê (statistics)  
* Giải quyết vấn đề dữ liệu bị vô hiệu khi Wraparound Transaction ID  

## Lấy lại dữ liệu dư thừa   
 Như trên, PostgreSQL chưa xoá dữ liệu cũ khi thực hiện thao tác DELETE/UPDATE. Khi VACUUM, những dữ liệu dư thừa đó sẽ được lấy lại và vị trí dư thừa sẽ được cập nhật lại trong bảng vị trí trống (Free Space Map(FSM)). Ngoài ra những block dữ liệu đã được VACUUM sẽ được đánh dấu là đã VACUUM trên bảng khả thị (Visibility Map(VM)), khi UPDATE/DELETE dữ bảng khả thị sẽ cập nhật lại trạng thái là cần VACUUM.   

> Free Space Map(FSM): Mỗi bảng dữ liệu (hoặc index) tồn tại tương ứng một FSM. FSM chứa thông tin các vị trí trống trong file dữ liệu. Khi dữ liệu mới được ghi PostgreSQL sẽ nhìn vị trí trống từ FSM trước, việc này giảm thiểu truy cập trực tiếp (sinh I/O disk) vào file dữ liệu. File FSM nằm cùng vị trí với file dữ liệu và có tên = file_dữ_liệu_fsm (như ví dụ dưới).   
> Visibility Map(VM): Mỗi bảng dữ liệu tồn tại tương ứng một visibility map (VM). Một block dữ liệu tương ứng với 1 bit trên VM. VACUUM xem trước thông tin VM của bảng dữ liệu, và chỉ thực hiện trên những block cần được VACUUM. File VM nằm cùng vị trí với file dữ liệu và có tên = file_dữ_liệu_vm (như ví dụ dưới).   

	testdb=# create table testtbl(id integer);
	CREATE TABLE
	testdb=# insert into testtbl select generate_series(1,100);
	INSERT 0 100
	testdb=# delete from testtbl where id < 90;
	DELETE 89
	testdb=# checkpoint;
	CHECKPOINT
	testdb=# \! ls -l $PGDATA/base/16384/24576*
	-rw-------  1 bocap  staff   8192 Jun 24 18:19 /Users/bocap/Downloads/pg94/data/base/16384/24576
	-rw-------  1 bocap  staff  24576 Jun 24 18:19 /Users/bocap/Downloads/pg94/data/base/16384/24576_fsm
	-rw-------  1 bocap  staff   8192 Jun 24 18:19 /Users/bocap/Downloads/pg94/data/base/16384/24576_vm


## Cập nhật lại thông tin thống kê   
Nhiều người lầm tưởng rằng chỉ có chức năng ANALYZE mới cập nhật lại thông tin thống kê dùng bởi planner, nhưng thực tế VACUUM cũng cập nhật thông tin này. Cụ thể là relpages và reltuples trong system catalog pg_class.
Do vậy nên có thể nói VACUUM cũng ảnh hưởng tới việc chọn plan thực thi.

```
postgres=# select relpages,reltuples from pg_class where relname = 'testtbl';
 relpages | reltuples 
----------+-----------
        0 |         0
(1 row)

postgres=# insert into testtbl select generate_series(1,10),random()::text;
INSERT 0 10
postgres=# select relpages,reltuples from pg_class where relname = 'testtbl';
 relpages | reltuples 
----------+-----------
        0 |         0
(1 row)

postgres=# vacuum testtbl;
VACUUM
postgres=# select relpages,reltuples from pg_class where relname = 'testtbl';
 relpages | reltuples 
----------+-----------
        1 |        10
(1 row)
```

## autovacuum

autovacuum là chức năng tự thực thi VACUUM hoặc ANALYZE khi cần thiết


 


 
 
 