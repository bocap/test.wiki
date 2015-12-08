# [PostgreSQL]

## 1. recovery.conf example
`   primary_conninfo = 'host=localhost port=9310' 
    restore_command = ':' 
    standby_mode = on 
    recovery_target_timeline = 'latest' `

# [pgpool-ii] 

## 1. build memo 

`sudo ./configure --with-memcached=/usr/include/ CFLAGS='-g -O0 -ggdb -lmemcached -lpthread' --with-pgsql=/usr/local/pgsql/pg9310/`


## 2. 