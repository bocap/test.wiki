# Background & Requirements
PostgreSQL has some standards way to recover data when getting corruption like:  
* Using zero_damaged_pages,  ignore_system_indexes parameter
* Use ctid to recovery data when pg_clog is damaged

These methods can be used to recover data when the database server is started.
Including the case of can start database server or not,  this note gives a summary about recovery corrupt data in PostgreSQL.

In none standard way, we have some feature like,

* pg_filedump
  Display data from data file, even if when database server is down.
  > pg_filedump 10.0 ~  
* logical decoding
  Decoding and display data from WAL. In case of pg_clog's file was damaged, target data file was damaged.
  > PostgreSQL 9.4 ~

Following, devide these methods to two category online (recovery is needed a starting database to recovery), offline (when database server can not starts)
## Online data recovery
### logical decoding 


## Offline data recovery  
### pg_filedump  
A tool can display data file infomation even if database server is down.  
> It works on physical layer, so target data must be sync to disk by checkpointer or background writer processes.

Note that pg_filedump version 10 (we also use the others version of PostgreSQL so need to check whether it is fine with them or not) can decode record from the data file.
> In the past, I had just used pg_filedump version 9.4 which not support this feature.

when data not corrupted, it can be used like below:
1. install
```bash
postgres@db02:/usr/local/src$ cp pg_filedump-REL_10_1-280ce13 postgresql-10.4/contrib/ -rf
postgres@db02:/usr/local/src$ cd postgresql-10.4/contrib/pg_filedump-REL_10_1-280ce13
postgres@db02:/usr/local/src/postgresql-10.4/contrib/pg_filedump-REL_10_1-280ce13$ make install
gcc -Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Wendif-labels -Wmissing-format-attribute -Wformat-security -fno-strict-aliasing -fwrapv -fexcess-precision=standard -g -O0 -I. -I./ -I/usr/local/pgsql/pg1004/include/server -I/usr/local/pgsql/pg1004/include/internal -D_GNU_SOURCE -c -o pg_filedump.o pg_filedump.c
gcc -Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Wendif-labels -Wmissing-format-attribute -Wformat-security -fno-strict-aliasing -fwrapv -fexcess-precision=standard -g -O0 -I. -I./ -I/usr/local/pgsql/pg1004/include/server -I/usr/local/pgsql/pg1004/include/internal -D_GNU_SOURCE -c -o decode.o decode.c
gcc -Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Wendif-labels -Wmissing-format-attribute -Wformat-security -fno-strict-aliasing -fwrapv -fexcess-precision=standard -g -O0 -I. -I./ -I/usr/local/pgsql/pg1004/include/server -I/usr/local/pgsql/pg1004/include/internal -D_GNU_SOURCE -c -o stringinfo.o stringinfo.c
gcc -Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Wendif-labels -Wmissing-format-attribute -Wformat-security -fno-strict-aliasing -fwrapv -fexcess-precision=standard -g -O0 -I. -I./ -I/usr/local/pgsql/pg1004/include/server -I/usr/local/pgsql/pg1004/include/internal -D_GNU_SOURCE -c -o pg_lzcompress.o pg_lzcompress.c
gcc -Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Wendif-labels -Wmissing-format-attribute -Wformat-security -fno-strict-aliasing -fwrapv -fexcess-precision=standard -g -O0 pg_filedump.o decode.o stringinfo.o pg_lzcompress.o -L/usr/local/pgsql/pg1004/lib -Wl,--as-needed -Wl,-rpath,'/usr/local/pgsql/pg1004/lib',--enable-new-dtags -L/usr/local/pgsql/pg1004/lib -lpgcommon -lpgport -L/usr/local/pgsql/pg1004/lib -lpq -o pg_filedump
/usr/bin/mkdir -p '/usr/local/pgsql/pg1004/bin'
/usr/bin/install -c pg_filedump '/usr/local/pgsql/pg1004/bin'
```

2. creat testtbl
   create a table with all supported columns
```sql
CREATE TABLE testtbl 
  ( 
     c1  BIGINT, 
     c2  BIGSERIAL, 
     c3  BOOL, 
     c4  CHAR, 
     c5  CHAR(19), 
     c6  DATE, 
     c7  FLOAT, 
     c8  FLOAT4, 
     c9  FLOAT8, 
     c10 INT, 
     c11 JSON, 
     c12 MACADDR, 
     c13 NAME, 
     c14 OID, 
     c15 REAL, 
     c16 SERIAL, 
     c17 SMALLINT, 
     c18 SMALLSERIAL, 
     c19 TEXT, 
     c20 TIME, 
     c21 TIMESTAMP, 
     c22 TIMETZ, 
     c23 UUID, 
     c24 VARCHAR, 
     c25 VARCHAR(10), 
     c26 XID, 
     c27 XML 
  ); 

INSERT INTO testtbl 
SELECT Generate_series(1, 10), 
       Random() * 1000, 
       't', 
       'c', 
       'ccccccccccc', 
       Now() :: date, 
       8.88888, 
       4.4556, 
       8.88888, 
       Random() * 1000, 
       '{"a":1,"b":2}' :: json, 
       '00:1a:4a:16:01:66' :: macaddr, 
       'abc' :: name, 
       1234 :: oid, 
       12345.678, 
       123, 
       1234, 
       123, 
       Random() :: text, 
       Now() :: time, 
       Now(), 
       Now() :: timetz, 
       'a0eebc999c0b4ef8bb6d6bb9bd380a11' :: uuid, 
       'c', 
       'ccc', 
       '12345' :: xid, 
       'xml' ;

CHECKPOINT;
```

3. get the table file name
```sql
postgres=# select pg_relation_filepath('testtbl');
pg_relation_filepath
----------------------
base/13212/16429
(1 row)

postgres=#
```

4. confirm pgfile_dump
   Some data are not properly displayed. Will check it later

```bash
postgres@db02:/usr/local/src/postgresql-10.4$ pg_filedump -D bigint,bigserial,bool,char,char,date,float,float4,float8,int,json,macaddr,name,oid,real,serial,smallint,smallserial,text,time,timestamp,timetz,uuid,varchar,varchar,xid,xml $PGDATA/base/13212/16429

*******************************************************************
* PostgreSQL File/Block Formatted Dump Utility - Version 10.1
*
* File: /usr/local/pgsql/pg1004/data/base/13212/16429
* Options used: -D
*
* Dump created on: Tue Aug  7 18:39:55 2018
*******************************************************************

Block    0 ********************************************************
<Header> -----
Block Offset: 0x00000000         Offsets: Lower      64 (0x0040)
Block: Size 8192  Version    4            Upper    5312 (0x14c0)
LSN:  logid      0 recoff 0x016d3390      Special  8192 (0x2000)
Items:   10                      Free Space: 5248
Checksum: 0x0000  Prune XID: 0x00000000  Flags: 0x0000 ()
Length (including item array): 64

<Data> ------
Item   1 -- Length:  284  Offset: 7904 (0x1ee0)  Flags: NORMAL
Error: unable to decode a tuple, callback #19 returned -1. Partial data: 1      135     t               c       4567344-08-23   0.000000000000  0.000000000000  0.000000000000  1199842064      ▒!@F▒▒@\0\0\0\0 1b:c7:21:40:48:02       {"a":1,"b":2}        0       0.000000000000  0       0       0
Item   2 -- Length:  284  Offset: 7616 (0x1dc0)  Flags: NORMAL
Error: unable to decode a tuple, callback #19 returned -1. Partial data: 2      876     t               c       4567344-08-23   0.000000000000  0.000000000000  0.000000000000  1199842064      ▒!@F▒▒@\0\0\0\0 1b:c7:21:40:63:01       {"a":1,"b":2}        0       0.000000000000  0       0       0
Item   3 -- Length:  284  Offset: 7328 (0x1ca0)  Flags: NORMAL
Error: unable to decode a tuple, callback #19 returned -1. Partial data: 3      989     t               c       4567344-08-23   0.000000000000  0.000000000000  0.000000000000  1199842064      ▒!@F▒▒@\0\0\0\0 1b:c7:21:40:66:03       {"a":1,"b":2}        0       0.000000000000  0       0       0
Item   4 -- Length:  284  Offset: 7040 (0x1b80)  Flags: NORMAL
Error: unable to decode a tuple, callback #19 returned -1. Partial data: 4      32      t               c       4567344-08-23   0.000000000000  0.000000000000  0.000000000000  1199842064      ▒!@F▒▒@\0\0\0\0 1b:c7:21:40:27:02       {"a":1,"b":2}        0       0.000000000000  0       0       0
Item   5 -- Length:  284  Offset: 6752 (0x1a60)  Flags: NORMAL
Error: unable to decode a tuple, callback #19 returned -1. Partial data: 5      751     t               c       4567344-08-23   0.000000000000  0.000000000000  0.000000000000  1199842064      ▒!@F▒▒@\0\0\0\0 1b:c7:21:40:c8:03       {"a":1,"b":2}        0       0.000000000000  0       0       0
Item   6 -- Length:  284  Offset: 6464 (0x1940)  Flags: NORMAL
Error: unable to decode a tuple, callback #19 returned -1. Partial data: 6      505     t               c       4567344-08-23   0.000000000000  0.000000000000  0.000000000000  1199842064      ▒!@F▒▒@\0\0\0\0 1b:c7:21:40:aa:02       {"a":1,"b":2}        0       0.000000000000  0       0       0
Item   7 -- Length:  284  Offset: 6176 (0x1820)  Flags: NORMAL
Error: unable to decode a tuple, callback #19 returned -1. Partial data: 7      783     t               c       4567344-08-23   0.000000000000  0.000000000000  0.000000000000  1199842064      ▒!@F▒▒@\0\0\0\0 1b:c7:21:40:e7:02       {"a":1,"b":2}        0       0.000000000000  0       0       0
Item   8 -- Length:  284  Offset: 5888 (0x1700)  Flags: NORMAL
Error: unable to decode a tuple, callback #19 returned -1. Partial data: 8      941     t               c       4567344-08-23   0.000000000000  0.000000000000  0.000000000000  1199842064      ▒!@F▒▒@\0\0\0\0 1b:c7:21:40:a9:01       {"a":1,"b":2}        0       0.000000000000  0       0       0
Item   9 -- Length:  284  Offset: 5600 (0x15e0)  Flags: NORMAL
Error: unable to decode a tuple, callback #19 returned -1. Partial data: 9      848     t               c       4567344-08-23   0.000000000000  0.000000000000  0.000000000000  1199842064      ▒!@F▒▒@\0\0\0\0 1b:c7:21:40:02:00       {"a":1,"b":2}        0       0.000000000000  0       0       0
Item  10 -- Length:  284  Offset: 5312 (0x14c0)  Flags: NORMAL
Error: unable to decode a tuple, callback #19 returned -1. Partial data: 10     663     t               c       4567344-08-23   0.000000000000  0.000000000000  0.000000000000  1199842064      ▒!@F▒▒@\0\0\0\0 1b:c7:21:40:c3:03       {"a":1,"b":2}        0       0.000000000000  0       0       0
```