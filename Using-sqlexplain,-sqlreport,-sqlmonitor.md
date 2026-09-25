# Background
There are many cases, where it is necessary to inspect sql execution plans or sql reports. This is typically done executing queries in SQL*Plus, where nicely formatting the output may be difficult. Similarly, you often need to make some experiments before getting the syntax correct. After installing rwloadsim, you have access to three utilities, sqlexplain, sqlreport and sqlmonitor, that make this quite simple. Provided credentials to connect as a user with necessary privileges (typically DBA or other with access to the awr repository and/or v$) and a sql_id, they write the output to stdout (for sqlexplain producing explain plan) or to a html file for sqlreport and sqlmonitor.

Rather than giving an actual sql_id, all three can find it either from a session id or from a process number (assuming access to the database server) possibly in combination with an instance number. 
The sql_id will then be retrieved from (g)v$session or (g)v$process.
# sqlexplain

The sqlexplain utility takes a sql_id as input and writes an explain plan to stdout. Using the --help option, it shows the options:
```
RWP*SQL Explain Release 3.2.0.17 Development on Thu, 24 Apr 2025 13:56:10 UTC
Create a sql explain plan by calling dbms_xplan.display_cursor
-l usr/pwd@con           : required option to give database logon
sqlid                    : if provided, use that sqlid
--child-no=child#        : provide cursor_child_no, default null
--format='format text'   : provide format, default 'last, all, allstats'
--sesssionid=sid         : query v$session for the sqlid
--instance=inst#         : query gv$session
--spid=T                 : join to (g)v$process where spid=T
--awr                    : use display_awr in stead of display_cursor
```
The -l option is required and provides username, password and connect string; if the password is not supplied, sqlexplain will prompt for it. You also need to provide one sql_id, and the explain plan will be generated from the contents of various v$ views. If you provide the --awr option, the contents of the awr repository is used in stead.  A sample call (with abridged output) is:
```
sqlexplain -l username{password}@//hostname/service b90qhmm2t4bwu

RWP*SQL Explain Release 3.2.0.1 Production on Tue, 10 Dec 2024 14:15:12 UTC
Connected default database to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
SQL_ID  b90qhmm2t4bwu, child number 0
-------------------------------------
select count(*) from products
 
Plan hash value: 2823379118
 
--------------------------------------------------------------------------------------
| Id  | Operation                     | Name        | E-Rows | Cost (%CPU)| E-Time   |
--------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT              |             |        |     2 (100)|          |
|   1 |  SORT AGGREGATE               |             |      1 |            |          |
|   2 |   INDEX STORAGE FAST FULL SCAN| PRODUCTS_PK |  10000 |     2   (0)| 00:00:01 |
--------------------------------------------------------------------------------------
```
Rather than providing sql_id, you can provide --sessionid and possibly --instance in which case the sql_id will be taken from v$session respectively gv$session. If you have access to the database server, where you can see the process number of the database server process, you can use --spid to get the session id from v$process. These two options also exist in sqlreport and sqlmonitor.

# sqlreport
The sqlreport utility creates a sql report by calling dbms_sql_tune.report_sql_detail and writes the report to a html file which by default is named after the sql_id. Using the --help option, it shows the options:
```
RWP*SQL Report Release 3.2.0.17 Development on Thu, 24 Apr 2025 13:54:07 UTC
Create a sql report by calling dbms_sqltune.report_sql_detail
-l usr/pwd@con           : required option to give database logon
sqlid                    : provide sqlid unless next option(s) are used
--sessionid=N            : get sqlid from v$session where sid=N
--instance=N             : use gv$session in stead of v$session
--spid=T                 : join to (g)v$process where spid=T
--output-file=filename   : write to filename in stead of sqlid.html
--output-suffix=text     : append text after sqlid in file name
--output-directory=
   directory             : put file in directory in stead of current
```
The -l option and sql_id are required and you typically need to make sure the generated output file is made available to be seen via a browser. A sample call is the following, where it is assumed that the directory /var/www/html/sqlreports exists and is exposed via a http daemon:
```
sqlreport -l username{password}@//hostname/service 8cwr9vd6bssf9 --output-directory=/var/www/html/sqlreports

RWP*SQL Report Release 3.2.0.1 Production on Tue, 10 Dec 2024 14:23:17 UTC
Connected default database to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Wrote 56KiB to /var/www/html/sqlreports/8cwr9vd6bssf9.html
```
# sqlmonitor
The sqlmonitor utility is similar to sqlreport, except it generates html output from calling dbms_sql_monitor.report_sql_monitor. Using the --help option:
```
RWP*SQL Monitor Release 3.2.0.17 Development on Thu, 24 Apr 2025 13:55:34 UTC
Create a sql monitor by calling dbms_sql_monitor.report_sql_monitor
-l usr/pwd@con           : required option to give database logon
sqlid                    : provide sqlid unless next option(s) are used
--sessionid=N            : get sqlid from v$session where sid=N
--instance=N             : use gv$session in stead of v$session
--spid=T                 : join to (g)v$process where spid=T
--sql-exec-id=N          : provide sql_exec_id
--sql-exec-start=
   YYYY.MM.DDTHH24:MI:SS : provide sql_exec_start
--sql-plan-hash-value=N  : provide sql_plan_hash_value
--con-name=con-name      : provide con_name
--output-file=filename   : write to filename in stead of sqlid.html
--output-suffix=text     : append text after sqlid in file name
--output-directory=
   directory             : put file in directory in stead of current
```
you can see that you can potentially control which of many actual sql monitor reports you want included. Otherwise, it is called like the sqlreport utility is.
# Download
The utilities are included in both [the full download](https://github.com/oracle/rwloadsim/wiki/Installation-on-Linux) of rwloadsim, and as stand alone [generated executables](https://github.com/oracle/rwloadsim/wiki/Installing-generated-stand-alone-binaries). It is recommended that you use the full installation, and the utilities do not require a repository database.
# Reference manual
The reference manual to the utilities are available in the full download using rwlman or online at
* https://oracle.github.io/rwloadsim/refman/sqlexplain.html
* https://oracle.github.io/rwloadsim/refman/sqlreport.html
* https://oracle.github.io/rwloadsim/refman/sqlmonitor.html