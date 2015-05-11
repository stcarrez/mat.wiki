
## NAME

mat - Memory Analysis Tool

## SYNOPSIS

*mat* [ -i ] [-s path] [ -b
_ip[:port]_ ] [ -ns ] [
_mat-event-file_ ]


## DESCRIPTION

_mat_ is a memory analysis tool intended to help understand what areas of a program
use the most memory.  The tool works with a small shared library
_libmat.so_ that must be loaded by the program for the analysis. The shared library catches a number of
memory allocation operations such as
.BR malloc ,
*realloc* and
*free* and informs
_mat_ about the memory allocation.  It then writes or sends probe events which contain
enough information for
_mat_ to tell what, when, where and by whom the memory allocation was done.

The memory analysis can be done when the program has finished or while the program is still running
or debugged through
.BR gdb (1).
In the first case, the
_libmat.so_ library will have to write the information to a file that is later read by
_mat_ for analysis.  In the second case, the
_libmat.so_ library will send the information to the
_mat_ server through a TCP/IP connection.  The
_mat_ server and the
_libmat.so_ client can run on different hosts and they can use different architectures.

The
_mat_ tool offers a number of commands to analyze the memory used.


## OPTIONS

The following options are recognized by _mat_:

*-i* Enable the interactive mode.

*-s [path]* Define one or several search paths to load symbols for the shared libraries.

*-b [ip:]port* 
Define the TCP/IP port and local address to bind.

*-ns* 
Disable the automatic symbols loading.

## SETUP

Before starting the program to analyze, two environment variables must be set.

The first environment variable to set is
_LD_PRELOAD_ which tells the linker to force the loading of a shared library at the startup of
a program.  This variable should indicate the absolute path where the
_libmat.so_ shared library is installed on your system.

```
export LD_PRELOAD=/usr/lib/libmat.so
```

The second environment variable is used by the
_libmat.so_ shared library to configure the destination of probe events that the library generates.
The probe events can be written to a file that is later read by
_mat_ for analysis.  The
_MAT_SERVER_ environment variable indicates the path of the file where the probe events will be written
during execution.

```
export MAT_SERVER=file://my-record
```

The probe events can be redirected to a TCP/IP connection that
_mat_ is listening.  In that case, the
_MAT_SERVER_ environment variable indicates the TCP/IP host and port.  The
_mat_ tool must be started before the program under analysis.

```
export MAT_SERVER=tcp://192.168.0.12:4096
```

## EXPRESSIONS

Several commands provided by
_mat_ allow to specify a filter to select the events to take into account.
First the event type is filtered easily by using one of the event types
.BR malloc ,
.BR realloc ,
or
.BR free .
The memory allocation can further be filtered by the size or the address.
.P
You can use logical operators such as
.BR and ,
.BR or ,
and
*not* to create complex selection.

### Filtering on the event type

malloc
Report only
*malloc* events.

realloc
Report only
*realloc* events.

free
Report only
*free* events.

nofree
Report memory allocation events that don't have an associated
_free_ event.  The alias
*leak* can also be used (although this is not a memory leak detection).

### Filtering on the event ID
When
_mat_ reads events, it allocates a unique increasing number for each event.
Several
_mat_ commands report the event ID or a range of event IDs so that you can
easily create filters on them.

event < \fInumber\fP

event <= \fInumber\fP
Report events whose ID is less than the given number.

event > \fInumber\fP

event >= \fInumber\fP
Report events whose ID is greater than the given number.

event = \fInumber\fP
Report events whose ID is equal to the given number.

\fIlow\fP .. \fIhigh\fP

event = \fIlow\fP .. \fIhigh\fP
Report events whose ID is in the range range [\fIlow\fP .. \fIhigh\fP].

### Filtering on the address

has \fIaddress\fP
Report events whose associated memory slot contains the given address.  This filter is useful
if you want to know the events that allocated or freed some memory address.  The address may
be within the memory slot (it does not need to be the exact malloc or free address).

addr < \fIaddress\fP

addr <= \fIaddress\fP
Report events whose allocation address is less than the given address.  The address being
checked is the address returned by
_malloc_ or
_realloc_ or the address given to the
_free_ function.

addr > \fIaddress\fP

addr >= \fIaddress\fP
Report events whose allocation address is greater than the given address.

addr = \fIaddress\fP
Report events whose address is equal to the given address.

### Filtering on the size

size < \fInumber\fP

size <= \fInumber\fP
Report events whose size is less than the given number.

size > \fInumber\fP

size >= \fInumber\fP
Report events whose size is greater than the given number.

size = \fInumber\fP
Report events whose size is equal to the given number.

size = \fIlow\fP .. \fIhigh\fP
Report events whose size is in the range range [\fIlow\fP .. \fIhigh\fP].

### Filtering on the time
Each event recorded by
_libmat.so_ is associated with a timestamp that was obtained with
.IR gettimeofday (2).
_mat_ will use relative time from the program start so that you know when some event occured in time,
relative to the start.  The relative time is always printed and defined in seconds with fractional
digits (such as \fI3.14\fP).

after \fItime\fP
Report only events that occured after the relative time.

before \fItime\fP
Report only events that occured before the relative time.

from \fItime\fP to \fItime\fP
Report only events that occured within the given time range.

### Filtering on the stack frame
For each event,
_mat_ knows the stack frame and thread that triggered the event.
You can filter events by looking at the stack frame and keep only the events
in the function or area of code you are interested in.

by \fIsymbol\fP

by direct \fIsymbol\fP
Report only events whose stack frame contains calls to the given symbol.  When the
*direct* keyword is added, only the stack frame at level 1 is looked, which means
that the function must directly call one of the
.IR malloc ,
_realloc_ or
_free_ operations.  The
*by* filter uses the symbol table and debugging information so that it is necessary
to build your program with
.IR -g .

in \fIname\fP

in direct \fIname\fP
The
*in* filter is similar to the
*by* filter but it uses the name of a memory region detected by
.IR mat .
The name of the memory region is either the program name or the name of a shared library.
Such filter is useful if you want to exclude or take into account all the memory allocation
made by a shared library.

## COMMANDS

The interactive mode of
_mat_ provides the following commands:

event \fIid\fP
The
*event* command prints the full description of an event with the complete stack frame.

events \fI[-c] [-l]\fP \fI[filter]\fP
The
*events* command lists the events which are matched by the filter.
The
*-c* option prints only the number of events matched by the filter.
The
*-l* option prints a more detailed description of events.
For each event, it indicates
the event nnumber, the relative time, the event type (
.IR malloc ,
.IR realloc ,
.IR free ),
the event size and event related addresses.  The event stack frame is not printed.
This command is useful to identify the interesting events that have been collected.
Having the event number, the
_event_ command is then used to get more information.

sizes \fI[-c] [-l]\fP \fI[filter]\fP
The
*sizes* command analyzes the events identified by the filter and reports the different sizes grouped by
event type (
_malloc_ or
.IR realloc ).
For each allocation size, it indicates the number of allocation made, the size of the allocation
and the first and last event number.  This commands helps in looking at the allocations sizes
that are the most used by the program.  The event number range reported can be used to further
print the detailed event information with the
_event_ command.

frames level \fI[-c] [-l]\fP \fI[filter]\fP
The
*frames* command reports the functions that have made a memory allocation directly or indirectly.

maps
The
*maps* command prints the memory regions that were identified by
.IR libmat.so .
This command is useful to know the shared libraries that have been loaded by the program.
For each region, it indicates the address ranges, the access mode of the region (
_rwx_ flags), and the path of the shared library.  The memory regions are used internally by
_mat_ to load the symbols from the shared libraries and resolv their symbol names.

slots \fI[-c] [-l]\fP \fI[filter]\fP
The
*slots* command reports the memory slots that are allocated and that match the filter expression.

symbol path
The
*symbol* command loads the symbol information from the given path.  The program should be compiled
with
*-g* to obtain information about source file and line number.

threads
The
*threads* command reports the list of threads with the memory that they allocated.

exit
The
*exit* command terminates the analysis.

open mat-file
The
*open* command loads the file generated by
_libmat.so_ 
## SEE ALSO

_gcc(1)_, _gdb(1)_, _ld.so(8)_, _matl(1)_, _valgrind(1)_

## AUTHOR

Written by Stephane Carrez.
