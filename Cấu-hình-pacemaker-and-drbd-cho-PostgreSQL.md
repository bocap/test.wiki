HA (high availability) là một cấu trúc hệ thống không thể thiếu trong vận hành một database system.
Bài viết này sẽ giới thiệu một cấu trúc sử dụng pacemaker và DRDB để cấu trúc một PostgreSQL database cluster.

# Pacemaker
Pacemaker là một phần mềm mã nguồn mở dùng để quản lý HA cluster được sử dụng rất phổ biến trong các hệ thống hạ tầng IT.
## Đặc điểm của pacemaker
Pacemaker được cấu thành từ 2 bộ phận chính corosync và pacemaker. Corosync thực hiện giám sát, giao tiếp giữa các node trong cluster, trong khi pacemaker quản lý điều khiển các hoạt động của resource agents trong cluster.
Resource agents là những agent được viết dưới dạng script (bash, perl, ..) xử lý
* Giám sát hệ thống và tự động phục hồi service khi có lỗi
* Hỗ trợ nhiều servers trong cùng một cluster
* Tính sử dụng cao (nhờ có thể chỉnh sửa resource agent)

# DRBD
