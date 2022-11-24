# Overview
The two utilities, awreport and awrdump, can be used to create awr reports in html or text format, or to create a dump (extract) of the awr repository. All that is required for them is the ability to connect to the database using an account with DBA privileges, typically named SYSTEM, ADMIN or PDBADMIN. They can therefore also be used with autonomous database.

The utilities are included in the full distribution of rwloadsim, and as stand-alone binaries. In both cases, you will need an Oracle client distribution as well such as [Instant Client](https://www.oracle.com/database/technologies/instant-client/linux-x86-64-downloads.html); Basic Light is sufficient. It is recommended that you choose the latest version available, which can be directly via [this link for Basic Lite](https://download.oracle.com/otn_software/linux/instantclient/instantclient-basiclite-linuxx64.zip).

# Installation
Please follow the instructions [for installing stand alone binaries](https://github.com/oracle/rwloadsim/wiki/Installing-stand-alone-binaries).

# Initial access to awr data
You will need to have username, password and connect string that allows you to access your database as a DBA. In the following, this will be written username/{password}@database_tp which could be making a connection via a downloaded wallet for an autonomous database.