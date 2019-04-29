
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
- status, warning, ExpectedException
- errors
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
