# Why is application stopped time output (_-XX:+PrintGCApplicationStoppedTime_) a standard recommended option? #

This option used to only include garbage collection time, was not accurate, and garbagecat ignored it. However, beginning in JDK7/8, it started including stopped time for the other JVM operations performed at safepoint (e.g. ThreadDump, HeapDumper, GetAllStackTrace, PrintThreads, PrintJNI, RevokeBias, Deoptimization, FindDeadlock). Therefore, it is now a required logging option to determine overall throughput and identify pause and throughput issues not related to garbage collection.

# Why does it take garbagecat a long time to run with large files? #

garbagecat is designed to parse gc logging using standard recommended production options with file rotation. There should not be a use case for parsing gc logging that is on the order of hundreds of MBs or larger in size. 

If you find you are analyzing huge gc log files (>25 mb), consider if log file rotation needs to be implemented, or the logging includes extraneous information.

Gc logging should be rotated/archived to protect disk space, the same as any other logging. It is not necessary to analyze huge periods of time to identify a gc issue. It can needlessly complicate analysis.

If you have a huge log file covering a long period of time, you can split the file to speed up analysis. For example, to split a file into ~25 mb sizes:

~~~
split -d -C 25000000 gc.log gc.log.
~~~

Then parse only the relevant data:

~~~
java -jar garbagecat.jar -t 50 gc.log.12
~~~

If the gc logging is verbose due to extraneous information, consider moving to standard logging options that do not include heavyweight logging events not suitable for production and/or do not contribute to gc analysis. Any logging event that implements [ThrowAwayEvent](https://github.com/mgm3746/garbagecat/blob/master/src/main/java/org/eclipselabs/garbagecat/domain/ThrowAwayEvent.java) is not used by garbagecat.

For example, you could use the following in _vim_  to remove ClassHistogram logging:
~~~
:g/^   \d:.*$/d
:g/^  \d\d:.*$/d
:g/^ \d\d\d:.*$/d
:g/^\d\d\d\d:.*$/d
:g/^\d\d\d\d\d:.*$/d
:g/^ num.*/d
:g/^Total.*/d
~~~

The following will remove Tenuring Distribution logging:

~~~
:g/^-.*$/d
:g/^Desired.*$/d
~~~

Best though is to implement logging options and file rotation so none of this is necessary, as there is always some risk that manually editing files could introduce issues.

