Experimental

A compatibility layer is now available for SQLDroid that uses JNA to access the underlying C interface of SQLite and provide JDBC driver that should run on any platform supported by JNA.

Once the compatibility layer and the JNA jar are included, coding SQLDroid is the same on Android or other platforms.

The motivation for this is lack of support for Blobs in other SQLite JDBC drivers and problems with Date/Time fields in the Xerial JDBC driver.

Using JNA provides a rapid, reliable and widely support mechanism for accessing C code from Java.  However, there is a performance penalty for using JNA which may make SQLDroid unsuitable for very high performance applications.

