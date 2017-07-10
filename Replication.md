# Replication
Chức năng replication (sao chép bản sao?) của PostgreSQL đầu tiên được giới thiệu ở phiên bản 9.0. Sau nhiều cải tiến qua các phiên bản. Hiện tại replication nổi bật với chức năng logical replication trên phiên bản sắp tới PostgreSQL-10.
Quá trình phát triển chức năng replication được tóm tắt như bên dưới.


* Chưa đồng bộ.
 
Chức năng Replication của PostgreSQL được giới thiệu đầu tiên trên phiên bản 9.0 với chức năng đơn thuần là không đồng bộ (Asynchronous). sau đó đến tiền đồng bộ được giới thiệu ở phiên bản 9.1, replication từ standby (cascade replication) được phát triển ở phiên bản 9.2