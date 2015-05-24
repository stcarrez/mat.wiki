# Memory Analysis Tool

MAT is a memory analysis tool that monitors calls to [malloc](http://man7.org/linux/manpages/man3/malloc.3.html), [realloc](http://man7.org/linux/man-pages/man3/realloc.3.html) and [free](http://man7.org/linux/man-pages/man3/free.3.html) calls.  It works with a small shared library `libmat.so` that is loaded into the program with the `LD_PRELOAD` dynamic linker feature.

## Memory Profiling
To profile the program memory, there are two environment variables that must be configured.
The first one **LD_PRELOAD** is used by the dynamic linker to load the libgpmat.so shared library.
The environment variable must be setup with the path of the libgmpat.so shared library.
For example:

> export LD_PRELOAD=/lib/libgpmat.so

The second environment variable to setup is **MAT_SERVER** which is used by the libgmpat.so shared
library to either write the memory profiling events to a file or send them to the matp server.
To write the profiling events to a file, use the following form for the environment variable:

> export MAT_SERVER=file://**prog-name**

Each time the program is executed, a separate file will be created and will contain the memory profiling
events of the program.  The file will use the form:

> **prog-name**-_pid_.mat

where _pid_ is the process id, hence making the profiling files uniques.
Memory profiling files may be really huge depending on the program being profiled (> 400 Mb).

Instead of writing memory profiling events to a file, it is possible to use the matp server and
send them through a TCP/IP connection.  The matp server must be started before the program being profiled.
It can run on the same host or another one.  The **MAT_SERVER** environment variable is setup as follows:

> export MAT_SERVER=tcp://**host**:**port**

where **host** is the hostname or IP address of the host where the **matp** server is running
and **port** is the TCP/IP port number.
