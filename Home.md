### Welcome to the Python SQLite wiki!

Python SQLite is a module that is made for the developers who are get used to PHP's MySQLi syntax. There are two classes `SQLite` and `SQLiteStmt` which are identical to PHP's [mysqli](http://php.net/manual/en/class.mysqli.php) and [mysqli_stmt](http://php.net/manual/en/class.mysqli-stmt.php) class. But there are also some exceptions due to restrictions in Python. For example `SQLiteStmt.bind_result` will only take list variable(s) while `mysqli_stmt->bind_result` can take normal variable(s) as argument(s).

All the exceptions are noted both in code as comments and in this wiki.

This project is licensed under MIT License. A license file should be included when downloading files from this repository.