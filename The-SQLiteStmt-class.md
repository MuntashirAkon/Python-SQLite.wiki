# The SQLiteStmt class
as of v0.1.0
## Introduction

Represents a prepared statement.
## Class synopsis
``` python
class SQLiteStmt:
    """ Properties """
    num_rows  # integer
    affected_rows  # integer
    param_count  # integer
    insert_id  # integer

    """ Methods """
    def __init__(self, conn, query=''):
        """
        :type conn: sqlite3.connect
        :type query: str
        """

    def prepare(self, query):
        """
        :type query: str
        :rtype: bool
        """

    def bind_param(self, types, *args):
        """
        :type types: str
        :type args: mixed
        :rtype: bool
        """

    def bind_result(self, *args):
        """
        :type args: list
        :rtype: bool
        """

    def execute(self):
        """
        :rtype: bool
        """

    def store_result(self):
        """
        :rtype: bool
        """

    def fetch(self):
        """
        :rtype: bool
        """

    def free_result(self):
        """
        :rtype: bool
        """

    def close(self):
        """
        :rtype: bool
        """
```
## Table of Contents

*     SQLiteStmt.\__init__() — Constructs a new SQLiteStmt object
*     SQLiteStmt.affected_rows — Returns the total number of rows changed, deleted, or inserted by the last executed statement
*     SQLiteStmt.bind_param() — Binds variables to a prepared statement as parameters
*     SQLiteStmt.bind_result() — Binds variables to a prepared statement for result storage
*     SQLiteStmt.close() — Closes a prepared statement
*     SQLiteStmt.execute() — Executes a prepared Query
*     SQLiteStmt.fetch() — Fetch results from a prepared statement into the bound variables
*     SQLiteStmt.free_result() — Frees stored result memory for the given statement handle
*     SQLiteStmt.insert_id — Get the ID generated from the previous INSERT operation
*     SQLiteStmt.num_rows — Return the number of rows in statements result set
*     SQLiteStmt.param_count — Returns the number of parameter for the given statement
*     SQLiteStmt.prepare() — Prepare an SQL statement for execution
*     SQLiteStmt.store_result() — Transfers a result set from a prepared statement