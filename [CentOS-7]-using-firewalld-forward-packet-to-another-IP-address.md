This article report testing about forward packet to another IP address in one server using firewalld.

# Background and Requirements
As our system's specification we want to reject connection to PostgreSQL from one node through specific IP Address.  
PostgreSQL have `listen_addresses` parameter to 
 
# Nodes structure  
* We have two nodes with PostgreSQL 9.6.3 installed.
  * Node2:
    * 2 ethernet interface  
    * PostgreSQL Server 9.6.3 (not much related)
    * postgresql.conf's listen_addresses is set like below:   
      `listen_addresses = '192.168.29.134,192.168.29.68,localhost'`
  * Node1:
    * 1 ethernet interface
    * PostgreSQL client  

# Testing   
## Allow PostgreSQL port in node 2  

We allow 9603 port like below.  
```bash
[postgres@localhost ~]$ sudo firewall-cmd --add-port=9603/tcp
success
[postgres@localhost ~]$ sudo firewall-cmd --list-all
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens37
  sources: 
  services: dhcpv6-client ssh
  ports: 9603/tcp
  protocols: 
  masquerade: no
  forward-ports: 
  sourceports: 
  icmp-blocks: 
  rich rules: 
```
## Confirm access to PostgreSQL Server in node 2      

* Access successfully to PostgreSQL server from node1 (`192.168.29.130`) to node2 (`192.168.29.134`) in port 9603.  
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

* Also, successfully accessed from my local PC (Windows 10).  
```sql
>psql -h 192.168.29.134 -p 9603
psql (10.4、サーバー 9.6.3)
"help" でヘルプを表示します。

postgres=#
postgres=# \q
```  

## Redirect setting in node2 through Firewalld   

We do not know much about setting rulls in Firewalld but like below, We done in redirect to another IP Address (we use broadcast IP here).  
> 
```bash
[root@localhost ~]# firewall-cmd --zone=public --permanent --query-masquerade
success
[root@localhost ~]# firewall-cmd --zone=public --permanent --add-masquerade
success
[root@localhost ~]# firewall-cmd --zone=public --permanent --add-rich-rule="rule family=\"ipv4\" source address=\"192.168.29.130\" forward-port port=\"9603\" protocol=\"tcp\" to-port=\"9603\" to-addr=\"255.255.255.255\""
success
[root@localhost ~]# firewall-cmd --reload
success
[root@localhost ~]# firewall-cmd --list-all
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens33 ens37
  sources: 
  services: dhcpv6-client ssh
  ports: 9603/tcp
  protocols: 
  masquerade: yes
  forward-ports: 
  sourceports: 
  icmp-blocks: 
  rich rules: 
        rule family="ipv4" source address="192.168.29.130" forward-port port="9603" protocol="tcp" to-port="9603" to-addr="255.255.255.255"
[root@localhost ~]#
```

## Test DB access again

* Failed from node1 to node2 
```sql
[postgres@localhost ~]$ date;PGCONNECT_TIMEOUT=5 psql -h 192.168.29.134;date
Fri Aug  3 09:43:24 JST 2018
psql: timeout expired
Fri Aug  3 09:43:29 JST 2018
[postgres@localhost ~]$ 
```

* But success from local PC  
```sql
C:\Users\Minh Anh>psql -h 192.168.29.134 -p 9603
psql (10.4、サーバー 9.6.3)
"help" でヘルプを表示します。

postgres=# \q

C:\Users\Minh Anh>
```
