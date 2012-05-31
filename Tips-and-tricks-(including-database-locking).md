**Flags:**

Properties can be passed to the method:
DriverManager.getConnection(jdbcURL,props);

Two properties currently exist:

SQLDroidDriver.DATABASE_FLAGS
and
SQLDroidDriver.ADDITONAL_DATABASE_FLAGS

The values associated with these keys must be integers.

The SQLDroid driver will eventually call:
android.database.sqlite.SQLiteDatabase.openDatabase(String, android.database.sqlite.SQLiteDatabase.CursorFactory, int)

The last integer represents the flags used when opening the database.  If no properties are passed then the flags 

android.database.sqlite.SQLiteDatabase.CREATE_IF_NECESSARY | android.database.sqlite.SQLiteDatabase.OPEN_READWRITE

are used to open the database.  If ADDITONAL_DATABASE_FLAGS are passed they will be ORd with the default flags and used.  If DATABASE_FLAGS are passed they will replace the defaults.

**Locking:**

The SQLite database used in Android is compiled so as to allow only one thread to access a particular database at one time.  If an attempt is made to access the database by multiple thread an Exception is thrown.  In API 11 and higher the exception is android.database.sqlite.SQLiteDatabaseLockedException, in lower APIs it's just a android.database.sqlite.SQLiteException

The SQLDroid driver can be set to retry locked transactions by setting the "timeout" parameter in the URL.  This is done by appending the string ?timeout=x to the URL string.  x is the timeout in seconds.  So, for example:

jdbc:sqldroid:/com/example/myandroid/addressbook.db?timeout=30

will cause the driver to retry a database operation for up to 30 seconds.

**Duplicate URLs:**

If multiple connections are created referencing the same database, that is the same URL an error in the "setLocale" code (it seems that native_setLocale() does not use the same locks as the Java code) will cause locked exceptions opening the database.

So for example this code:

      Connection conn1 = DriverManager.getConnection(jdbcURL);
[...]  [Possibly on a different thread]        
        Connection conn2 = DriverManager.getConnection(jdbcURL);

will eventually have locking problems.

To avoid this problem, the flag android.database.sqlite.SQLiteDatabase.NO_LOCALIZED_COLLATORS can be passed to the driver.

For example:

        Properties removeLocale = new Properties();
        removeLocale.put(SQLDroidDriver.ADDITONAL_DATABASE_FLAGS, android.database.sqlite.SQLiteDatabase.NO_LOCALIZED_COLLATORS);
        Connection conn1 = DriverManager.getConnection(jdbcURL,removeLocale);
[...]  [Possibly on a different thread]        
        Connection conn2 = DriverManager.getConnection(jdbcURL,removeLocale);
 
Disabling localization may create issues with sort ordering in non-Latin Locales.