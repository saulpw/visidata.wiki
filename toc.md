
# Reference API Documentation ToC

## Design

## Development
- style.md
- VisiData, Sheet, Column inherit from Extensible to spread out over functional modules
- central object: vd VisiData singleton
- plugins, loaders/savers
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

- deferredSheet

### metasheets


### canvas
    - scatterplot
    - 'map'

## other internal modules
- grouping
  - freqtbl and pivot
- pandas adapter

# usage concepts
  - cursor, movement "go-"
  - sheet stack, jump-, active sheet determines options context
  - prefixes: g z ESC

# II. Howtos
