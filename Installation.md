# Installation
## Dependencies
The only dependency `sqlite` module have is the python's `sqlite3` module which is included in the library by default. This module is built for python 3 or later version. It will NOT work on the previous versions.

## Installation
Install `sqlite` just like any other python modules.
- Download the [latest version](https://github.com/MuntashirAkon/Python-SQLite/releases/latest) or any other version of `sqlite` you like
- Unzip the file and open terminal/cmd (based on your platform)
- Run the command below (imagining your file located in `~/Downloads/sqlite` directory):
``` shell
$ python ~/Downloads/sqlite/setup.py install
```
If it returned the code `0`, you successfully installed `sqlite` module in your computer.
- To test the module, run the code below:
``` python
#!/usr/bin/python
from sqlite import SQLite

print(SQLite().server_version)
```
It should return a string representing the SQLite version you are using.

> Notice: The [v0.1.0 release](https://github.com/MuntashirAkon/Python-SQLite/releases/tag/v0.1.0) was not served with a `setup.py` file. In this case, you might want to create or [download one](https://github.com/MuntashirAkon/Python-SQLite/blob/v0.1.0/setup.py) and move it to the directory where the `sqlite` folder located and follow the above instructions.