# Table of contents of these wiki pages

* [What IS the RWP*Load Simulator?](https://github.com/oracle/rwloadsim/wiki/What-IS-the-RWP*Load-Simulator%3F). A very short introduction to what the RWP*Load Simulator is - both as a scripting tool and to actually simulate load.
* [Installation on Linux](https://github.com/oracle/rwloadsim/wiki/Installation-on-Linux). Details about how to install rwloadsim on Linux.
* [Installation on Microsoft Windows](https://github.com/oracle/rwloadsim/wiki/Installation-on-Microsoft-Windows). Details about how to install rwloadsim on Microsoft Windows.
* [Installing generated stand alone binaries](https://github.com/oracle/rwloadsim/wiki/Installing-generated-stand-alone-binaries). This page explains how you can make a simplified install of only generated binaries of a subset of utilities.
* [Measuring Oracle Net Latency](https://github.com/oracle/rwloadsim/wiki/Measuring-Oracle-Net-Latency) Explains how to use the utilities such as ociping to measure Oracle Net roundtrip times.
* [Measuring Oracle Net Throughput](https://github.com/oracle/rwloadsim/wiki/Measuring-Oracle-Net-Throughput). Discuss how the netthrougput tool can be used to estimate the throughput from your Oracle Database to your application server.
* [Using awrreport, awrdump and other tools](https://github.com/oracle/rwloadsim/wiki/Using-awrreport,-awrdump,-ashplot). Discuss the various utilities to generate awr reports, awr dumps (including upload to an Oracle Cloud Infrastructure bucket), create ASH plots, etc.
* [Using sqlexplain, sqlreport, sqlmonitor](https://github.com/oracle/rwloadsim/wiki/Using-sqlexplain,-sqlreport,-sqlmonitor). Show how these utilities can simplify creation of explain plan, sql reports, etc.
* [Using ocp to copy files to/from a database](https://github.com/oracle/rwloadsim/wiki/OCP-%E2%80%90-The-scp-for-a-database). Show how to use ocp - the scp for a database - to copy files between a database directory and either your local system or a cloud bucket.
* [Using rwloadsim for scripting](https://github.com/oracle/rwloadsim/wiki/Using-rwloadsim-for-scripting). A general discussion about how you can use rwloadsim as a scripting tool for _your_ environment.

# Users' guide and reference manual:

* [Users Guide](https://oracle.github.io/rwloadsim/)
* [Reference Manual](https://oracle.github.io/rwloadsim/refman/)

# Source code access

Please _do not_ use the branch called master, which is _not_ being updated. Always use the branch that is named after the latest production release. Currently, this is [3.2.1](https://github.com/oracle/rwloadsim/tree/3.2.1).
