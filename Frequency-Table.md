

* [Intro to VisiData: VisiData in 60 Seconds](https://jsvine.github.io/intro-to-visidata/the-big-picture/visidata-in-60-seconds/)
* [Intro to VisiData: Summarizing Data](https://jsvine.github.io/intro-to-visidata/basics/summarizing-data/)
* [Grouping data and descriptive statistics](http://visidata.org/docs/group/)
* [VisiData case study #2](https://youtu.be/j0qn8OIiV-w?list=PLxu7QdBkC7drrAGfYzatPGVHIpv4Et46W&t=141)

* [Design notes for cell errors](https://github.com/saulpw/visidata/blob/stable/dev/design/164-cellerrors.md)
* [visidata/freqtbl.py](https://github.com/saulpw/visidata/blob/stable/visidata/freqtbl.py) (source code)

# Frequency Table Reference

the below also applies to the [PivotSheet]

## binning

### discrete binning
- rows are placed in buckets based on display value contents
- types which are discretely binned:
    - any
    - string
### numeric binning
- separate error/null bins
### format str binning
- date

### bin display
### number of bins
### errors

## commands tables
- inline commands.tsv entries
   - global: zF gF F
   - FreqTable
      - ENTER/gENTER

- selection propagation
- freeze-sheet with g' to get an plain data sheet with the same data

## options table

- `disp_histogram`
- `disp_histlen`
- `histogram_bins`

## aggregators

# Internals

- source is the source sheet
- rowdef: FreqRow(pivot
  - .pivotrows = { aggvalue: list(values) }
- numeric bin keys
- nonKeyVisibleCols
- [PivotTable] Column.aggvalue
- addAggregateCols
- groupRows
