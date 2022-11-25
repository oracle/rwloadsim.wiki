If your only interest is to execute some of the standard .rwl utilities such as ociping or awrdump, you can perform a very simple installation using a .tgz files with _Stand Alone_ binaries. These only allow calling those specific utilities and do not allow you to run the complete rwloadsim and therefore not to create any rwl scripts yourself. 

To install these stand alone binaries, follow these steps:

* Download and install the latest [Instant Client Basic Lite](https://www.oracle.com/database/technologies/instant-client/linux-x86-64-downloads.html)
* Download and install the latest stand alone distribution from [github rwloadsim releases](https://github.com/oracle/rwloadsim/releases); the file will be called something like generated-linux-x86_64-bin-3.0.4.tgz.

The former is a zip file, and after unzip, you need to set LD_LIBRARY_PATH and PATH such that they both include the unzip'ed directory.
The second is a .tgz file, which contains a set of stand alone binaries. It is suggested that you un-tar them into a directory on your PATH.