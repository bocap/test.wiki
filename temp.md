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
