# Screen layout of VisiData

## For Users

[screenshot]

Here you can see:
* sheet name (bottom left)
* the *key columns* (highlighted in yellow)
* column headers in the header row (in bold at the top of the screen)
* the row cursor (inverse color line covering an entire row)
* the column cursor (bolded column with inverse color header)
* *additional column indicators*, little '<' and '>' in blue in the header row
* the last command (bottom almost right)
* number of rows in the sheet (bottom right)

## For Developers

* Here is a [column layout diagram](http://saulpw.github.io/visidata/column-layout.svg) showing the `leftVisibleColIndex`, `rightVisibleColIndex`, `cursorCol`, `keyCols`, and a subset of the `visibleCols`.