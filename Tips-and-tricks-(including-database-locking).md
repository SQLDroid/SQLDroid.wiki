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

The SQLDroid driver can be set to retry locked transactions by setting the "timeout" parameter in the URL.  This is done by appending the string ?timeout=x to the URL string.  So, for example:


