# Developer Quickstart Guide

most important things
- ability to add new commands
  - show examples of new commands you can add
- ability to add a new sheets
- ability to add a new data source
(Maybe each of these will have its own quick start)

## Adding new functionality

Extensions to VisiData can be added via Python code.  These extensions should be in files with a `.py` extension, and be passed on the command-line.  It is also possible to import the `visidata` module from a Python script to create a [custom VisiData application](vdapp).

### Add a new command

Commands are the primary interface for the user to control VisiData.  Users or developers can add new commands using the global `command()` function within a .py file. 

`command()` takes three arguments: the command sequence, the exec string, and the help string.

* *command sequence*: the sequence of keys pressed to trigger the action.

* *exec string*: a string containing valid python code that will be passed to exec

* *help string*: help text provided to users on the help sheet

For example, VisiData has a builtin command `shift-P` to get a random sample of rows from the current sheet:

```
command('P', 'vd.push(copy("_sample")).rows = random.sample(rows, int(input("random population size: ")))', 'push duplicate sheet with a random sample of <N> rows')
```

In this case the command sequence is just a regular ASCII `P`, but the command sequence could include one or more [prefixes](prefixes) and/or be a curses keyname (e.g. `KEY_HOME`).

This exec string is fairly straightforward but still deserves some explanation:

* The global VisiData singleton object is available as `vd` in the exec string (and `vd()` in other contexts).
* The `VisiData.push` method takes a Sheet object and pushes it onto the sheet stack, making it the currently visible sheet.  It returns the same Sheet, so that a member (in this case, `rows`) may be conveniently set without using a temporary variable.
* The current sheet is available as `sheet`.  However, the sheet is also passed as the locals dict to exec, so so all Sheet members and methods can be read and called without referencing `sheet` explicitly.  **Note: due to the semantics of the locals dict with exec, setting sheet members requires `sheet` to be passed explicitly.  That is, when a sheet member variable is on the LHS of an assignment, it must be referred to as `sheet.member` or the assignment will not stick.**
* The `Sheet.copy` member function takes a string, which is appended to the sheet name to make the new sheet's name.
* `random.sample` is a builtin Python function.  The `random` module is imported by VisiData (and thus available to all extensions automatically); other modules may be imported at the toplevel of the .py extension.
* [`input`]() is a global function that displays a prompt and gets a string of input from the user (on the bottom line).

## What can I do with commands

Anything is possible!  However, the exec string limits functionality to Python one-liners.  More complicated commands will require a custom sheet to implement longer Python functions.

There will eventually be a VisiData API reference.  In the meantime, please see the source code for examples of how to accomplish most tasks.

# Creating a new sheet

If you have more complicated needs, rather than using the existing sheets youcan create your own

All sheets inherit from Sheet. They call the constructor of Sheet to pass the name of the sheet and the sources (available as Sheet.source). They set up the columns and the commands and those should happen in the init.

There's a reload function. The reload function is what populates the rows on first load and also on reload (ctrl R).


## Defining a sheet-specific command
Use self.command w/in the init of the sheet.


## Column definition
Use self.columns = a list
There are a number of column types you can use. The base type is Column.

## Column class
- Takes a name.
- The only other essential component is a getter, which is a function that takes a row, and returns the value for that column.
- Optional args
  - pass type explicitly: int, float, date, string. Rows that are not explicitly types will be cast to string at display time.
  - setter: allows the row to be modified by the user using the sheet.editcell method. It takes the row and the value and sets the value at that column. If there's no setter you can't edit this column.
  - width: default width of the column, 0 for hidden

## Column creater classes
Visidata provides from utility classes to make it easier to create common types of columns. The most common are:

- ColumnAttr gets attributes from the row object
- ColumnItem uses getitm on a mapping object


-----

  -Push a sheet that you've designed
  -Creating and using options
  -Selecting

TODO:
-philosophical discussion of columns and rows in visidata