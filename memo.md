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
      cache ID = md5(database + query + hex(paramter) + user)
    ・pool_cacheの仕様。 
    ・memqcache_oiddir共有メモリの時必要？ 
      共有メモリの場合、oidファイルに8バイトのcacheIDを記載する。
      memchachedの場合、oidファイルに32バイトのhash key IDを記載する。
    ・性能 
    ・IMMU関数の確認。 
      "SELECT count(*) FROM pg_catalog.pg_proc AS p WHERE p.proname = '%s' AND p.provolatile = 'i'"
      で、確認して、i(immutable)場合は、キャッシュしない。
    ・再起動 


	drop table if exists t;
	create table t(id integer); 
	select * from t; 
	insert into t values(1);
	select * from t;



	drop table if exists t1;
	create table t1 (id integer); 
	insert into public.t1 values(1);
	select * from public.t1;
	insert into public.t1 values(2);
	select * from public.t1;

[watch dog] 

# [misc]
## [teraterm start command]
`"C:\Program Files\teraterm\ttermpro.exe" ssh2://postgres:postgres@ipaddress  /auth=password`
`"C:\Program Files\teraterm\ttermpro.exe" ssh2://ec2-user@IP /auth=publickey /keyfile="D:\Key_dir"`
## PostgreSQL option
export PGOPTIONS='-c geqo=off' 

## event log folder
%windir%\system32\winevt\Logs 

## enable unixODBC tracing
To enable unixODBC tracing, add this section to odbcinst.ini. Include the [ODBC] section heading.
[ODBC]
Trace = yes
TraceFile = trace_file_path

## alias
alias grep='grep --color=auto'
alias vi='vim'

## rpm
### extract
rpm2cpio myrpmfile.rpm | cpio -idmv
### list
rpm -qlpi myrpmfile.rpm

### temp file

★ 関数化しないと、tempfile一個

	[bocap@test]$ psql -c "select random from testtbl order by random" > /dev/null
	LOG:  temporary file: path "base/pgsql_tmp/pgsql_tmp28286.0", size 2850816
	LOG:  duration: 389.054 ms  statement: select random from testtbl order by random

★ 関数化すると、tempfile2個

	[bocap@test]$ psql -c "select test_cursor();" > /dev/null
	LOG:  temporary file: path "base/pgsql_tmp/pgsql_tmp28306.0", size 3244032
	CONTEXT:  PL/pgSQL function test_cursor() line 3 at RETURN QUERY
	LOG:  temporary file: path "base/pgsql_tmp/pgsql_tmp28306.1", size 2828062
	LOG:  duration: 421.426 ms  statement: select test_cursor();

★ 関数

	CREATE OR REPLACE FUNCTION public.test_cursor()
	 RETURNS TABLE(name text)
	 LANGUAGE plpgsql
	AS $function$
	begin
	return query execute '
	select random from testtbl order by random
	';
	end;
	$function$

### awk: remove fields in file

	awk '{$1=""; $2=""; $19=""; sub(" ", " "); print}' vmstat.log

### tde slideshare

http://www.slideshare.net/InsightTechnology/dbts-tokyo-2015-a26-postgresql-nec

### psqlodbc test

cp ../psqlodbc-09.05.0210/config* ./ -Rf
cp ../psqlodbc-09.05.0210/Makefile.* ./
rm test/ -rf
cp ../psqlodbc-Send/test ./ -Rf
./configure
make
cd test
make installcheck

2015-01-21	Heikki Linnakangas	Fix bug in determining the datatypes when binding.	commit | commitdiff | tree | snapshot
http://git.postgresql.org/gitweb/?p=psqlodbc.git;a=commitdiff;h=085e9324eb5a592f3b73f594311819cbf8dc5f2d

        /* Prepare a statement */
        //      rc = SQLPrepare(hstmt, (SQLCHAR *) "SELECT id, t FROM testtab1 WHERE id = ?", SQL_NTS);
        //      CHECK_STMT_RESULT(rc, "SQLPrepare failed", hstmt);
        rc = SQLExecDirect(hstmt, (SQLCHAR *) "create table testtbl(id bytea)", SQL_NTS);
        rc = SQLPrepare(hstmt, (SQLCHAR *) "insert into testtbl values (?)", SQL_NTS);
        CHECK_STMT_RESULT(rc, "SQLPrepare insert failed", hstmt);


gtk wkWiget
https://www.rpmfind.net/linux/rpm2html/search.php?query=wxGTK

http://ec2-54-250-123-200.ap-northeast-1.compute.amazonaws.com/q/2893

# PostgreSQL TW
英語
<https://github.com/ycku>

台湾語
<http://postgresql.tw/>

メールアドレス：
<ycku@postgresql.tw>

# Python
https://docs.python.org/3/tutorial/index.html

# english 
https://americanenglish.state.gov/files/ae/resource_files/b_dialogues_everyday_conversations_english_lo_0.pdf


# LVM.conf
```
devices {
    dir = "/dev"
    scan = [ "/dev" ]
    obtain_device_list_from_udev = 1
    preferred_names = [ "^/dev/mpath/", "^/dev/mapper/mpath", "^/dev/drbd/by-res/", "^/dev/[hsv]d" ]
    filter = [ "r|^/dev/cdrom|", "r|^/dev/mapper/.*-drbd_|"]
    cache_dir = "/etc/lvm/cache"
    cache_file_prefix = ""
    write_cache_state = 1
    sysfs_scan = 1
    multipath_component_detection = 1
    md_component_detection = 1
    md_chunk_alignment = 1
    data_alignment_detection = 1
    data_alignment = 0
    data_alignment_offset_detection = 1
    disable_after_error_count = 0
    require_restorefile_with_uuid = 1
    pv_min_size = 2048
    issue_discards = 0
}
allocation {

    maximise_cling = 1
    mirror_logs_require_separate_pvs = 0
    thin_pool_metadata_require_separate_pvs = 0
}
log {
    verbose = 0
    silent = 0
    syslog = 1
    overwrite = 0
    level = 0
    indent = 1
    command_names = 0
    prefix = "  "
}
backup {
    backup = 1
    backup_dir = "/boot/lvm/backup"
    archive = 1
    archive_dir = "/boot/lvm/archive"
    retain_min = 10
    retain_days = 30
}
shell {
    history_size = 100
}
global {
    umask = 077
    test = 0
    units = "h"
    si_unit_consistency = 1
    activation = 1
    proc = "/proc"
    locking_type = 1
    wait_for_locks = 1
    fallback_to_clustered_locking = 1
    fallback_to_local_locking = 1
    locking_dir = "/var/lock/lvm"
    prioritise_write_locks = 1
    abort_on_internal_errors = 0
    detect_internal_vg_cache_corruption = 0
    metadata_read_only = 0
    mirror_segtype_default = "mirror"
    use_lvmetad = 0
    thin_check_executable = "/usr/sbin/thin_check"
    thin_check_options = [ "-q" ]
}
activation {
    checks = 0
    udev_sync = 1
    udev_rules = 1
    verify_udev_operations = 0
    retry_deactivation = 1
    missing_stripe_filler = "error"
    use_linear_target = 1
    reserved_stack = 256
    reserved_memory = 8192
    process_priority = -18
    mirror_region_size = 512
    readahead = "auto"
    raid_fault_policy = "warn"
    mirror_log_fault_policy = "allocate"
    mirror_image_fault_policy = "remove"
    snapshot_autoextend_threshold = 100
    snapshot_autoextend_percent = 20
    thin_pool_autoextend_threshold = 100
    thin_pool_autoextend_percent = 20
    use_mlockall = 0
    monitoring = 1
    volume_list = [ "@osvg", "sysvg" ]
    polling_interval = 15
}
dmeventd {
    mirror_library = "libdevmapper-event-lvm2mirror.so"
    snapshot_library = "libdevmapper-event-lvm2snapshot.so"
    thin_library = "libdevmapper-event-lvm2thin.so"
}
```