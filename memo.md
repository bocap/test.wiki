# [PostgreSQL]

## 1. recovery.conf example
    primary_conninfo = 'host=localhost port=9310' 
    restore_command = ':' 
    standby_mode = on 
    recovery_target_timeline = 'latest'

# [pgpool-ii] 

## 1. build memo 

`sudo ./configure --with-memcached=/usr/include/ CFLAGS='-g -O0 -ggdb -lmemcached -lpthread' --with-pgsql=/usr/local/pgsql/pg9310/`

### memcached start
`memcached -u memcached -d -m 60 -l 127.0.0.1`


## 2. 検証
    ・whitelist資料に追加 
    ・容量が超えた場合 
    ・oidファイルがbufferかどうか。 
    ・拡張プロトコールの確認。？？ 
    ・pool_cacheの仕様。 
    ・memqcache_oiddir共有メモリの時必要？ 
    ・性能 
    ・IMMU関数の確認。 
    ・再起動 
[watch dog] 