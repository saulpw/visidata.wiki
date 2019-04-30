
# Reference API Documentation ToC

## Design

- culture this has grown out of
    - textpunk connection
    - vim
        - keybindings in vimkeys.py
    - nethack
    - VisiCalc

- mnemonics

## Development
- style.md
- VisiData, Sheet, Column inherit from Extensible to spread out over functional modules
- central object: vd VisiData singleton
- plugins, loaders/savers
- versioning
- tests
- guide for packagers

## vdtui
- color
- mouse
- input
- tasks, Progress

## settings

- settings context

### commands
- longnames, keybindings, helpstr, commands.tsv
- execstr
  - compact; you can factor out most things from an execstr into a function, but you should pass in the cursor as argument(s) to the function if necessary.  (i.e. don't use cursorRow etc in a function called by a command).  the cmdlog uses this to know whether to record the current column or row.
- status, warning, ExpectedException
- errors
  - fail vs error: fail is for user 'mistakes'.  not a problem, just didn't work.  error is for internal or system errors?
- undo

### options, visidatarc
- plugins
- python
  - in execstr
  - column expr
  - context (vd, sheet, globals)

## batch mode, piping, converting
- cmdlog, replay

## sheets
BaseSheet -> Sheet -> SpecializedSheet
- Sheet should probably have been Table but it is too late now.  also there is something more truthy about these tabular "sheets".
- rows
    - as references
    - dup-sheet
    - dive-row
    - selection
- columns
    - getters/setters
    - types
    - getting values for savers
    - aggregators
    - nulls

- loaders/savers
- deferredSheet

- computation
  - freezing/caching

### metasheets

- sheets
- columns
- options
- visidata

### canvas
    - scatterplot
    - 'map'

## other internal modules
- search
- grouping
  - freqtbl and pivot
  - melt
- describe
- fill
- regex
- sort
- clipboard
- join
- pandas adapter
- motd

### themes/skins
- what would an emacs skin look like?

### plugin-helpers
- urlcache, to get data and cache it in .visidata, only refetching it every n days, and return a Path
- 


# usage concepts
  - cursor, movement "go-"
  - sheet stack, jump-, active sheet determines options context
  - prefixes: g z ESC

- command concepts
  - add
  - delete
  - copy
  - dive
  - open
  - save
  - reload
  - visibility


# II. Howtos
