# python-to-create-a-SQLite-database-connection-to-a-database-that-resides-in-the-memory.
import sqlite3

try:
   
    conn = sqlite3.connect(':memory:')
    cursor = conn.cursor()
    print("\nMemory database created and connected to SQLite.")

    cursor.execute("SELECT sqlite_version();")
    record = cursor.fetchall()
    print("\nSQLite Database Version is:", record[0][0])

    cursor.close()
    conn.close()

except sqlite3.Error as error:
    print("\nError while connecting to SQLite:", error)

finally:
    if conn:
        conn.close()
        print("\nThe SQLite connection is closed.")

Output:

Memory database created and connected to SQLite.

SQLite Database Version is: 3.50.4

The SQLite connection is closed.
