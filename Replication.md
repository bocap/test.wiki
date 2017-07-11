# Streaming Replication   
Bạn cần tạo một standby server để backup dữ liệu, load balance trên nhiều node để giảm tải tăng performance?, ... Chức năng replication sẽ đáp ứng nhu cầu đó của bạn.   
Replication là một trong chức năng không thể thiếu của một số RDBMS nói chung và PostgreSQL nói riêng. Ở PostgreSQL bạn có thể liên kiết với một số cluster soft như Pacemaker, hay pgpool-II để triển khai hệ thống High Availablity cho môi trường của bạn.
Nguyên lý Streaming Replication của PostgreSQL dựa trên việc chuyển WAL (Transaction log) từ node Master tới Standby, sau đó Standby phản ánh lại nội dung WAL vào dữ liệu.
Chức năng replication của PostgreSQL đầu tiên được thêm vào ở phiên bản 9.0. Sau nhiều cải tiến qua các phiên bản. Hiện tại replication nổi bật với chức năng logical replication trên phiên bản sắp tới PostgreSQL-10.
Quá trình phát triển chức năng replication được tóm tắt như bên dưới.


* Chức năng thiếu đồng bộ (Asynchronous).
Chức năng này gọi là thiếu đồng bộ. Vì dữ liệu cập nhật ở phía Master không được cập nhật tức thì ở Standby.

* Chức năng chưa đồng bộ (Asynchronous).
 
Chức năng Replication của PostgreSQL được giới thiệu đầu tiên trên phiên bản 9.0 với chức năng đơn thuần là không đồng bộ (Asynchronous). sau đó đến tiền đồng bộ được giới thiệu ở phiên bản 9.1, replication từ standby (cascade replication) được phát triển ở phiên bản 9.2