# Overview
The two utilities, awreport and awrdump, can be used to create awr reports in html or text format, or to create a dump (extract) of the awr repository. All that is required for them is the ability to connect to the database using an account with DBA privileges, typically named SYSTEM, ADMIN or PDBADMIN. They can therefore also be used with autonomous database.

The utilities are included in the full distribution of rwloadsim, and as stand-alone binaries. In both cases, you will need an Oracle client distribution as well such as [Instant Client](https://www.oracle.com/database/technologies/instant-client/linux-x86-64-downloads.html); Basic Light is sufficient. It is recommended that you choose the latest version available, which can be directly via [this link for Basic Lite](https://download.oracle.com/otn_software/linux/instantclient/instantclient-basiclite-linuxx64.zip).

# Installation
Please follow the instructions [for installing stand alone binaries](https://github.com/oracle/rwloadsim/wiki/Installing-stand-alone-binaries).

# Initial access to awr data
You will need to have username, password and connect string that allows you to access your database as a DBA. In the following, this will be written username/{password}@database_tp which could be making a connection via a downloaded wallet for an autonomous database. To see which awr repositories are available, use awreport with only credentials and no other options:
```
awreport -l username/{password}@database_tp

RWP*AWR Report Release 3.0.3.17 Development on Thu, 24 Nov 2022 10:35:20 UTC
Connected default database to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
       dbid con snap cnt instance list
----------- --- -------- -------------
  734638888  /      6506 1,2,3,4,5,6,7,8
 2286054548  P      6614 1,2,3,5,6,7,8
```
As the next step, list the snapshots per instance for a particular database by providing --dbid option:
```
awreport -l username/{password}@database_tp --dbid=2286054548

RWP*AWR Report Release 3.0.3.17 Development on Thu, 24 Nov 2022 10:35:20 UTC
Connected default database to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
i#  losnap  hisnap  snaps       losnap_end      hisnap_end
-- ------- ------- ------ ---------------- ---------------
 1   94164   97271   1750 2022.10.23T12:54 2022.11.24T10:16
 2   96906   96907      2 2022.11.20T12:46 2022.11.20T12:56
 3   96908   97271    364 2022.11.20T13:49 2022.11.24T10:16
 5   93965   94165    201 2022.10.21T12:59 2022.10.23T13:05
 6   94165   94183     19 2022.10.23T13:05 2022.10.23T18:06
 7   94172   95530   1354 2022.10.23T15:11 2022.11.06T12:06
 8   93965   96905   2924 2022.10.21T12:59 2022.11.20T11:54
```
The next steps depend on your goal: You can either create an awr report by finding some "interesting" snapshot or you can create a datapump dump extract of all data or data in a selected time range.
## Creating awr reports
To create an awr report, you first need to find the snapshots. If as an example your interest is what happened on instance 3 on 2022.11.21, execute the following to see all snapshots available:
```
awreport -l username/{password}@database_tp --dbid=2286054548 --instance=3 --fromtime=2022.11.21 --totime=2022.11.22

RWP*AWR Report Release 3.0.3.17 Development on Thu, 24 Nov 2022 10:35:20 UTC
Connected default database to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
i#     snap    snap_end_time   instance_start
--  ------- ---------------- ----------------
 3    96950 2022.11.21T00:02 2022.11.20T13:23
 3    96951 2022.11.21T00:13 2022.11.20T13:23
 3    96952 2022.11.21T00:16 2022.11.20T13:23
 3    96953 2022.11.21T00:23 2022.11.20T13:23
 3    96954 2022.11.21T00:26 2022.11.20T13:23
...
 3    97044 2022.11.21T23:29 2022.11.20T13:23
 3    97045 2022.11.21T23:32 2022.11.20T13:23
 3    97046 2022.11.21T23:58 2022.11.20T13:23
 3    97047 2022.11.22T00:00 2022.11.20T13:23
```
Finally create an actual awr report specifying two snapshots of interest:
```
awreport -l username/{password}@database_tp --dbid=2286054548 --instance=3 --snap-begin=97029 --snap-end=97031

RWP*AWR Report Release 3.0.3.17 Development on Thu, 24 Nov 2022 10:35:20 UTC
Connected default database to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Generating awr to ./2286054548_3_97029_97031.html
```
If you want to provide your own name for the file, use the --output-file option; if you want to put it in a different directory, use the --output-directory option.