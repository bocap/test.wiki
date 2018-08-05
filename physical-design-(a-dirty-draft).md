# Tính toán phần cứng cho PostgreSQL server  
Những ước tính về phần cứng như bên dưới dựa trên kinh nghiệm của mình.  
Thực tế ở phase test bạn nên kiểm tra xem hệ thống bị bottle neck ở tài nguyên nào để scale up cho thích hợp.  

# Tài nguyên CPU  
PostgreSQL sử dụng mỗi backend process cho một kết nối.  
Khi có nhiều kết nối tới cùng một lúc thời gian phân chia xử lý của CPU cho mỗi process sẽ giảm đi. 
Vì vậy thông thường max_connections càng lớn thì nên đầu tư nhiều CPU sẽ có hiệu quả tốt.  

Theo kinh nghiệm của mình, ở các hệ thống OLTP thì CPU bị bottle neck nhiều. 
Mỗi DB Server có khoảng không quá 1000 truy cập đồng  thời là hợp lý. 

Nếu không thì phải nghĩ đến các phương án scale out (như sử dụng chức replication, postgres_fdw).

> 1000 chỉ là do kinh nghiệm của mình. Các hệ thống này ko có vấn đề nhiều về CPU neck. 

# Tài nguyên Memory  
Thông thường mỗi backend process chiếm khoảng 3MB bộ nhớ ở trạng thái idle.
>  nếu sử dụng connection pool soft thì có thể khác, tuỳ trạng thái pooling và cách pooling của soft).   
Ngoài ra còn một số tham số ảnh hưởng như shared_buffers, work_mem,... 

Ước tính số lượng memory cần thiết cho PostgreSQL như bên dưới.  
```
Memory = max_connections x (3MB + work_mem x max số lượng xử lý sort/hash + temp_bufers (nếu sử dụng temp table) + system catalog cached)
         + maintenance_work_mem x số lượng xử lý CREATE INDEX/VACUUM + shared_buffers + wal_buffers
```

### shared_buffers
Như community recommend thì nên sử dụng 25% memory của hệ thống cho shared_buffers, but trên OS none-Windows ta có thể thử đặt cao hơn để xem hiệu quả. 
> Trước phiên bản PostgreSQL 10. Trên môi trường Windows, community khuyến cáo sử dụng không quá 512MB cho shared_buffers do hệ thống bộ đệm của PostgreSQL tốt hơn. But từ phiên bản 10 dựa trên một số thực nghiệm, khuyến cáo đã được đưa lên 25% như của các hệ thống Linux.   

Lưu ý: thiết lập tham số này liên quan tới các tham số checkpoints. 

### work_mem  
work_mem là tham số chỉ định memory cho mỗi xử lý sort/hash bên trong PostgreSQL. Khi xử lý sử dụng memory lớn hơn work_mem, PostgreSQL sẽ tạo file tạm trên đĩa cứng và làm giảm I/O disk performance.   
> Nếu đủ work_mem để xử lý hash và sort trên memmory. PostgreSQL sẽ sử dụng thuật toán quick sort để sắp xếp dữ liệu. Nếu không đủ, PostgreSQL sẽ thực hiện merge sort trên đĩa cứng. Performance cũng bị ảnh hưởng do thay đổi về thuật toán này.
 
> Tip: Nếu có nhiều sử lý join hay order by bạn nên set tham số log_tempfiles (=0) để theo rõi log xem work_mem có đủ không. 


## Tài nguyên hdd  

Nếu bạn sử dụng RAID thì không cần can thiệp nhiều về cấu trúc hdd.  
Nếu không có những yêu cầu như phân vùng partition để sử dụng miror dữ liệu thông qua các soft như drdb.  

Nếu không sử dụng RAID bạn có thể thêm nhiều ổ cứng phân ly vùng dữ liệu table/index (sử dụng tablespace) và WAL (pg_xlog) dùng symbolic link, option khi initdb).

> lưu ý: nên tạo cấu hình tương ứng ở node standby nếu bạn sử dụng chức năng đồng bộ giữ liệu.   

### Về tính toán dung lượng.

Bạn có thể tính toán cụ thể dựa trên page layout  
https://www.postgresql.org/docs/current/static/storage-page-layout.html

Và datatype bạn sử dụng  
https://www.postgresql.org/docs/current/static/datatype.html

But, thực tế dung lượng file sẽ tăng theo vận hành do cơ chế xoá dữ liệu (cần vacuum) của PostgreSQL.

