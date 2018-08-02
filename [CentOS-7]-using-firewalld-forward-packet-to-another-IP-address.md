This article report testing about forward packet to another IP address in one server using firewalld.

# Background and Requirements
## Background  
## Requirements  

# Nodes structure  
* We have 2 nodes with PostgreSQL 9.6.3 installed.
  * Node2:
    * 2 ethernet interface  
    * PostgreSQL Server 9.6.3
    * postgresql.conf's listen_addresses is set like below:
      `listen_addresses = '192.168.29.134,192.168.29.68,localhost'`
  * Node1:
    * 1 ethernet interface
    * PostgreSQL client  

# Testing   
## Access to PostgreSQL server from node1 to node2.  
```sql
[postgres@localhost ~]$ ifconfig | grep inet
        inet 192.168.29.130  netmask 255.255.255.0  broadcast 192.168.29.255
        inet6 fe80::460:8824:e65f:a129  prefixlen 64  scopeid 0x20<link>
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        inet 192.168.122.1  netmask 255.255.255.0  broadcast 192.168.122.255
[postgres@localhost ~]$ psql -h 192.168.29.134
psql (9.6.3)
Type "help" for help.

postgres=# \q
[postgres@localhost ~]$ 
```
