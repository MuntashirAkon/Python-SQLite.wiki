
# The SQLite class
as of v0.1.0
## Introduction

Represents a connection between Python3 and a SQLite3 database.
## Class synopsis
``` python
class SQLite:
    """ Properties """
    server_version  # string
    server_info # string

    """ Methods """
    def __init__(self, file=''):
        """
        :type file: str
        """

    def init(self):
        """
        :rtype: SQLite
        """

    def options(self, option, value):
        """
        :type option: str
        :type value: mixed
        :rtype: bool
        """

    def real_connect(self, file):
        """
        :type file: str
        :rtype: bool
        """

    def prepare(self, query):
        """
        :type query: str
        :rtype: SQLiteStmt
        """

    def query(self, query):
        """
        :type query: str
        :rtype: SQLiteStmt
        """

    def stmt_init(self):
        """
        :rtype: SQLiteStmt
        """

    def autocommit(self, mode=None):
        """
        :type mode: str or None
        :rtype: bool
        """

    def commit(self):
        """
        :rtype: bool
        """

    def close(self):
        """
        :rtype: bool
        """
```

## Table of Contents

*     SQLite.\__init__() — Open a new connection to the sqlite3
*     SQLite.autocommit() — Turns on or off auto-committing database modifications
*     SQLite.close() — Closes a previously opened database connection
*     SQLite.commit() — Commits the current transaction
*     SQLite.server_info — Returns the version of the SQLite as a tuple
*     SQLite.server_version — Returns the version of the SQLite as a string
*     SQLite.init() — Initializes SQLite and returns a resource for use with SQLite.real_connect()
*     SQLite.options() — Set options
*     SQLite.prepare() — Prepare an SQL statement for execution
*     SQLite.query() — Performs a query on the database
*     SQLite.real_connect() — Opens a connection to a SQLite Database
*     SQLite.stmt_init() — Initializes a statement and returns an object for use with SQLiteStmt.prepare()