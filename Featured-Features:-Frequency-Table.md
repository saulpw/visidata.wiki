* https://jsvine.github.io/intro-to-visidata/the-big-picture/visidata-in-60-seconds/
* https://jsvine.github.io/intro-to-visidata/basics/summarizing-data/
* http://visidata.org/docs/group/
* [VisiData case study #2](https://youtu.be/j0qn8OIiV-w?list=PLxu7QdBkC7drrAGfYzatPGVHIpv4Et46W&t=141)
* From [Design notes for cell errors](https://github.com/saulpw/visidata/blob/stable/dev/design/164-cellerrors.md): 
- F (freq-column) on column with errors shows only one error per type (errors are grouped by string repr)
- freq key columns for error bins have error note
- error messages should be displayed in freq sheet values for those bins (to differentiate error types)

- z^E (error-cell) on F key for error shows at least stringified error (ideally would show stacktrace)
- ENTER (dive-row) on F error row goes to list of source rows with that error, named _errors
- type and format errors should display similarly to how they display on source sheets
test by making a column with both errors and non-ints an int column, and Freqing it
- Freq/Pivot group should be by visible format string, not typed value
nulls on typed columns are shown as null on the freq/pivot sheet (not textified 'None' nor error)