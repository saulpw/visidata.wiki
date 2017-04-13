# Developer Quickstart Guide

most important things
- ability to add new commands
  - show examples of new commands you can add
- ability to add a new sheets
- ability to add a new data source
(Maybe each of these will have its own quick start)

## Adding new functionality

Extensions to VisiData can be added via Python code in .py files passed on the command-line.

# Add a new command

Commands are the primary interface for the user to control visidata.  Users or developers can add new commands using the global `command()` function within a .py file. 


The command takes three arguemnts: the command sequence, the exec string, and the help string.

* command sequence: sequence of keys pressed to trigger this action. in this case it's just a capital P but it could include the [prefixes](explanation of some prefix) or be a keyname (ex `KEY_HOME`)(or both)

* command sequence: a string containing valid python code that will be passed to exec

* help string: help text provided to users on the help page


For example, visidata registers get a random sample of rows from the current sheet:

```
command('P', 'vd.push(copy("_sample")).rows = random.sample(rows, int(input("random population size: ")))', 'push duplicate sheet with a random sample of <N> rows')
```


exec string: vd.push takes a sheet object and pushes it onto the sheet stack, making it the current visible sheet. when you call copy, you're calling on the current sheet. Everything is in the context of the current sheet. you can also say sheet.copy (use sheet to refer to the current sheet explicitly). In this case the copy is on the sheet, so it's basically called sheet.copy and passing a parameter. push returns the sheet so you can do .rows, which sets the rows on the sheet. we're setting it to a random sample of the existing sheet.rows. random.sample is a python function. random is already imported. if you want to use something that's already imported you need to follow [these instructions]. finally, we're calling input, which is a global function that provides a prompt and gets a string of input from the bottom line.

What can I do with commands

You can do anything! but you may have to make a sheet to make more complicated commands expose their functions.
There's an API that helps you use commands - you need to look at the reference to do it
Visidata exposes an API for navigating within and between sheets and manipulating data and sheets. See the source code for examples.

---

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