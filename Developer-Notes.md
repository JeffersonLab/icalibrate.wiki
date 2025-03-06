## Java Swing and Netbeans Matisse Form Builder
The Java Swing GUI was developed using the Netbeans Matisse form builder.  There are *.form files in the source that can be read by the builder tool to ease maintenance.   However, since Netbeans was passed to the Apache Software Foundation in 2016 it appears the form builder has no longer been included in new versions.   In order to use it one would need to use Netbeans 8.2 (2016) with Java 8.

## JLab Deployment
This desktop app is primarily run from the control room, which consists of both RHEL9 and RHEL7 hosts as of this writing.   Because RHEL7 defaults to Java 8 in many cases, a wrapper script is used to launch the app remotely on a RHEL9 machine. See: https://github.com/JeffersonLab/icalibrate/blob/main/doc/launch.sh