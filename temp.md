Performance degradation when upgrade psqlODBC

Hi,

I'm using psqlODBC version 09.00.0310 for my project.
Recently i upgrade to version 09.03.0400 and found that
it is very slow in processing my batch.

[environment]
Two node of PostgreSQL 9.1.19, 
in Streaming replication.

[results]
In version 09.00.0310: 11minute
In version 09.03.0400: 53minute

When my batch run in 09.03.0400, ps command repeatedly show
below process 

   UPDATE waiting for 0/xxx
   or 
   INSERT waiting for 0/xxx
   
Note that, my replication is working well,
and obove messages just display within a second.

I have confirmed release note.
I thought UseServerSidePrepare default change made
this perfomance problem but it did not. 
I don't know what change make it slower.

Is any big changes relate to performance between them?

Best regards,














------------------
Hi,

Should default for hot_standby parameter is "on" from PostgreSQL 10?

In PostgreSQL 10, -w option is default for "pg_ctl start", 
so in order to start standby we have to setting hot_standby to "on" 
or start standby with -W option.

Just a little bit but I attached the patch.

------------
diff --git a/src/backend/utils/misc/guc.c b/src/backend/utils/misc/guc.c
index a414fb2..587fbce 100644
--- a/src/backend/utils/misc/guc.c
+++ b/src/backend/utils/misc/guc.c
@@ -1571,7 +1571,7 @@ static struct config_bool ConfigureNamesBool[] =
 			NULL
 		},
 		&EnableHotStandby,
-		false,
+		true,
 		NULL, NULL, NULL
 	},
 
diff --git a/src/backend/utils/misc/postgresql.conf.sample b/src/backend/utils/misc/postgresql.conf.sample
index c02f7f3..0886aac 100644
--- a/src/backend/utils/misc/postgresql.conf.sample
+++ b/src/backend/utils/misc/postgresql.conf.sample
@@ -254,7 +254,7 @@
 
 # These settings are ignored on a master server.
 
-#hot_standby = off			# "on" allows queries during recovery
+hot_standby = on			# "off" allows queries during recovery
 					# (change requires restart)
 #max_standby_archive_delay = 30s	# max delay before canceling queries
 					# when reading WAL from archive;
