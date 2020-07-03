HA (high availability) là một cấu trúc hệ thống không thể thiếu trong vận hành một database system.
Bài viết này sẽ giới thiệu một cấu trúc sử dụng pacemaker và DRDB để cấu trúc một PostgreSQL database cluster.

# Pacemaker
Pacemaker là một phần mềm mã nguồn mở dùng để quản lý HA cluster được sử dụng rất phổ biến trong các hệ thống hạ tầng IT. 
## Đặc điểm của pacemaker
Pacemaker được cấu thành từ 2 bộ phận chính corosync và pacemaker. Corosync thực hiện giám sát, giao tiếp giữa các node trong cluster, trong khi pacemaker quản lý điều khiển các hoạt động của resource agents trong cluster.
Resource agents là những agent được viết dưới dạng script (bash, perl, ..) xử lý giám sát các resource (như volume, VIP, filesystem,..) và được điều khiển bởi pacemaker.

Về tổng quan, pacemaker nổi bật với những tính năng bên dưới.

* Giám sát hệ thống và tự động phục hồi service khi có lỗi
* Hỗ trợ nhiều servers trong cùng một cluster
* Tính sử dụng cao (nhờ có thể chỉnh sửa resource agent)

# DRBD (Distributed Replicated Block Device) 
DRBD là một phần mềm phát triển bởi linbit dùng để đồng bộ dữ liệu giữa 2 node ở mức độ block dữ liệu. 
drbd được sử dụng phổ biến trong những hệ thống đơn giản và dữ liệu đồng bộ không lớn lắm. 
Một số đặc điểm về drbd.
* Điểm mạnh 
** Thiết lập ban đầu đơn giản 
** Dễ dàng kết hợp với cluster như pacemaker 
** Không cần hiệu chỉnh nhiều trong lúc vận hành
* Điểm yếu
** drbd chỉ cho phép đồng bộ dữ liệu giữa 2 node. 
** đồng bộ toàn bộ (drbd volume) dữ liệu khi split brain xảy ra. 
> Ở một số phương pháp đồng bộ khác như rsync, chỉ cần đồng bộ những files có thay đổi. Như vậy sẽ giảm thiểu nhiều thời gian đồng bộ dữ liệu từ primary node. Thời gian phục hồi secondary node ảnh hưởng tới tính HA của hệ thống (thêm nữa là drbd chỉ hỗ trợ cấu trúc HA).
** 

# Cấu hình 
Bên dưới mình trình bày một hướng dẫn cụ thể cấu hình một PostgreSQL cluster sử dụng pacemaker và DRBD. 
## Môi trường thực thi 
| # | Resources | phiên bản | Ghi Chú | 
| --- | --- | --- | --- |
| 1 | OS | CentOS 8 |  |
| 2 | PostgreSQL | 13 beta 2 | sử dụng bản build từ source | 
| 3 | Pacemaker | Sử dụng package từ CentOS yum repo | Sử dụng rerource agents: drbd, Filesystem, pgsql, IP |
| 4 | DRBD | 9.0 | sử dụng giao thức (mức độ đồng bộ) B (đồng bộ trên memory hay tiền đồng bộ). Bài viết này mình cấu hình DRBD trên LVM (phần mềm quản lý volume logic được sử dụng rất phổ biến. | 
## Các bước thực hiện 
### Cấu hình LVM và DRBD 





