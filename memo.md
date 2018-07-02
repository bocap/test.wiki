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

雇用保険被保険者証

