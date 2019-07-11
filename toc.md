Part 0: Getting Started
i. Lil demo
ii. Install
iii. jsvine's tutorial
iv. manpage/keyboards

# The Design of VisiData: Foundations 


Part 2: Architecture Overview (/design/overview)

Part 3: Design Goals (/design/goals)
i. Culture this has grown out of
    - textpunk connection
    - vim
    - nethack
    - VisiCalc
ii. Design goals
    - lightweight, portable
    - universal interface
    - for hackers and data engineers
    - easy workflow customization, experimentation, and prototyping
iii. Bold choices
    - terminal interface
    - horizontal style (commands are one-liners; greppable)
    - minimal code for maximal power
    - Python
iv. The Core Principle: Columns are Functions of Rows
    - Rows are opaque objects, uniquely referencing their row, containing the data in the row,  at least an index into ome other data structure.
    - Columns are functions, which know how to extract (or set) a value, given the sheet and the row..
    - Therefore, rows can be loaded in whatever format is most convenient or efficient.
        and Columns are extremely lightweight and composable.

Part 4: Sheets (/design/sheets)
i. Sources
ii. Cursor
iii. Columns
    - getters/setters
    - types
    - getting values for savers
    - aggregators
    - nulls
iv. Compute
    - freezing/caching

VisiData, Sheet, Column inherit from Extensible to spread out over functional modules
BaseSheet -> Sheet -> SpecializedSheet
- Sheet should probably have been Table but it is too late now. also there is something more truthy about these tabular "sheets".
- rows
    - as references
    - dup-sheet
    - dive-row

- deferredSheet

## metasheets
    - sheets
    - columns
    - options
    - visidata


Part 5: Display and Computation Engine (/design/engine)
- compute/formatting/drawing/coloring engine
- Sheet, Column objects
    - example usage
- function hierarchy: calcValue -> getValue (possibly memoized) -> getTypedValue -> getCell -> getDisplayValue
- DisplayWrapper
    - note
- formatting
- types
- colorizers

-- v2.0 will have a better and more generic display mechanism
    - 'draw' into DisplayWrapper, with semantic coloring (per character)
        - same recursive lookup for colors as with commands
        - and model colors after options (colors.write, colors[options.color_selected])
    - allow these to be passed through a pipeline (so regexSearch could highlight for example)
    - drop the precedence; cell overrides row overrides col overrides hdr
        - attributes (bold, underline, reverse) always used for header/column/row and not configurable
    - give all this power to the column

Part 6: Commands (/design/commands)
i. Python Integration
    - Command(keystroke, longname, execstr)
    - longnames, keybindings, helpstr, commands.tsv
    - globalCommand overrideable by sheet command
    - recursive lookup, to enable aliases
    - keystroke names from curses
    - execstr
        - compact; you can factor out most things from an execstr into a function, but you should pass in the cursor as argument(s) to the function if necessary. (i.e. don't use cursorRow etc in a function called by a command). the cmdlog uses this to know whether to record the current column or row.
        - scope, conventions
        - the global namespace (addGlobals(globals()), getGlobals())
    - undo
    - API
        - Sheet membes/properties
        - vd
iii. Status, warning, ExpectedException

Part 6: Exceptions
i. EscapeException
    - all try blocks with a catch-all except: clauses must also have a separate except
    EscapeException: clauses that re-raises, so that user can early-out slow operations
ii. error()
    - fail vs error: fail is for user 'mistakes'. not a problem, just didn't work. error is for internal or system errors?
iii. exceptionCaught()
iv. ^E previous [global] error traceback (g^E all prev error tracebacks; z^E for this cell caught during calcValue/typeConversion/formatValue)

Part 7: Command Log (/design/commandlog)
- batch mode, cmdlog, replay

Part 8: Loaders (/design/loaders)
- savers

Part 10: Status (/design/status)
- rstatus(curSheet)
- status can be objects
- status history sheet
    - view objects with (global) ^Y

Part 11: Row selection (/design/selected)
- Sheet.selectedRows and Sheet.isSelected(row)
- discussion of interface design: |\, desire for match by python expr (show workaround)
- implementation:
    - rows are not hashable and can't be looked up easily by content without linear (and expensive) search.
    - But id(obj) is a hashable integer which is guaranteed to be unique and constant for this object during its lifetime.
    - We store id(row) as the keys in a dict pointing to the row itself (is this convenience used?)
    - this makes selection/unselection and checking for selection, have the same cost as set add/remove/check
    - Sheet.selectedRows has to be computed bc `_selectedRows.values()`are not sorted in sheet order. This is O(n).
    - select/unselet/toggle all are now O(n log n), whereas they could have been O(n) if selection were in e.g. a parallel array, or an attribute on the row.

Part X: @asyncthread (/design/async)
- Progress contextmgr, .addProgress()
- sync(expectedThreads)
- (see VisiData for async exceptions, ^C, ^T)

Part X: Colorizers (/design/color)

Part X: Options (/design/options)
- OptionsObject
- OptionsSheet
- settings context

Part X: Builtin line editor (/design/editor)
- editText
    - hook: preedit() -> returns values
    - hook: postedit(value) -> sets value gotten from edit (but not if display=False

Part X: Other internal modules
- search
- fill
- regex 
- sort
- clipboard
- join
- pandas adapter
- motd
    - urlcache, to get data and cache it in .visidata, only refetching it every n days, and returning a Path


Part X: API Reference (/design/api)
  - confirm(), input() -> (should be) vd.input()
  - error()  function wrapper for raise Exception()
  - status() -> vd.status()
  - run() -> vd.run()

  - VisiData
    - vd.push, vd.replace, vd.remove sheets
    - vd.windowWidth, vd.windowHeight
    - vd.searchRegex(sheet, moveCursor=, reverse=)
      - .searchContext is global
    - vd.getkeystroke()
    - vd.refresh()
    - vd.editText(y, x, w, **editargs)
    - vd.addHook(hookname, hookfunc), .hooks
    - vd.threads
    - vd.status(), .statuses, .statusHistory
    - vd.input(), .lastInputs, .inInput
    - .keystrokes, .prefixWaiting
    - exceptionCaught, .lastErrors
    - .sheets
  - Sheet
    - .rows, .columns, .commands, .colorizers
    - __init__(name, *sources, **attrs)
    - nKeys
    - topRowIndex
    - cursorRowIndex
    - leftVisibleColIndex
    - rightVisibleColIndex

    - cursorVisibleColIndex, into visibleCols
    - cursorColIndex, into columns (computed, O(n))
    - cursorCol

    - keyCols
    - keyColNames
    - nonKeyVisibleCols
    - toggleKeyColumn(colidx)
    - reload
       - .loader so don't have to subclass everything
    - addRow, in case a subclass wants to track them all
    - addColumn, to set up Column.sheet and ._id (columns belong to sheets)
    - newRow: [blankRow] should be overridden for different Sheets; returns a new blank row
    - leftStatus (reconcile with right status interface)
    - recalc
    - searchColumnNameRegex
    - searchRegex
    - moveRegex
    - addColorizer

    - semantics of copy
    - (deepcopy same as copy)
    - visibleCols (computed in O(ncols); cached because was too expensive for datasets with many columns; cache must be cleared every frame)
    - nVisibleCols
    - visibleColNames (?)
    - nCols
    - nRows
    - cursorValue -> any
    - cursorTypedValue -> cursorCol.type
    - cursorDisplay -> str
    - cursorCell -> DisplayWrapper
    - nVisibleRows
    - visibleRows
    - cursorRow
    - progressPct
    - source/sources
    - name
    - exec_command
    - evalexpr

    - deleteSelected
    - isSelected
    - selectedRows
    - select
    - toggle
    - unselect
    - selectRow
    - unselectRow
    - selectByIdx (internal, used by |)
    - unselectByIdx

    - gatherBy(func(r)): yield rows for which func(r) is not false
    - moveVisibleCol
    - cursorDown
    - cursorRight
    - pageLeft
    - moveToNextRow
    - draw()
        - checkCursor (internal)
        - calcColLayout (internal)
        - drawColHeader (internal)
    - editCell
  - Column
    - __init__
    - copy/deepcopy
    - name vs id
    - format() and fmtstr
    - hidden
    - getValueRows
    - getValues
    - calcValue
    - gTV
    - gV
    - gC
    - gDV
    - setValue
    - setValues
    - setValuesFromExpr
    - getMaxWidth
    - toggleWidth
  - ColumnAttr
  - ColumnItem
  - SubrowColumn
  - ColumnEnum
  - ColumnExpr
    - LazyMap
    - LazyMapRow

  - Path
    - UrlPath
    - PathFd
    -
  - internal
    - clipstr
    - EnableCursor
    - SuspendCurses



. Specialized Sheets
- TextSheet
- ColumnsSheet
- SheetsSheet
- OptionsSheet
- CommandHelpSheet




## The Design of VisiData, Part 2: Derived Sheets {#TOC}

1. [Frequency Table and Pivot]()
    - grouping
2. Melt
3. [Aggregators](/design/aggregators)
4. [Describe]()
5. [Graph]()
    - canvas
6. [Map](/design/)
    - canvas

<!-- end of list -->

## The Design of VisiData, Part 3: Custom Applications {#TOC}

1. [How to make a sheet](/howto/sheet)
2. How to make a VisiData theme/skin

## Usage applications
- cursor movement "go-"
- sheet, stack, jump, active sheet determines options context
- prefix: g z ESC ALT

- command concepts
    - add
    - delete
    - copy
    - dive
    - open
    - save
    - reload
    - visibility




### misc that did not fit anywhere (yet)
visidatarc
piping, converting
plugins
central object:vd VisiData singleton

