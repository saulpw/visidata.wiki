# VisiData Screen Layout

## For users

![screenshot](visidata-interface.png)

Here you can see:

* A. Column headers in the header row (bolded)
* B. Key columns (highlighted in yellow)
* C. *additional column indicators*, little '<' and '>' in blue in the header row, indicate more columns offscreen
* D. Column cursor (bolded column with inverse color header)
* E. The ellipsis indicates an incomplete cell
* F. The row cursor (inverse color line covering an entire row)
* G. Selected rows are indicated in green
* H. The name of the current (visible) sheet is in the lower left.
* I. The current cell is the intersection of the current row and the current column.
* J. Last keystrokes pressed
* K. Number of rows in the sheet


## For developers

![Column layout diagram](column-layout.png)

* the `leftVisibleColIndex`
* `rightVisibleColIndex`
* `cursorCol`
* `keyCols`
* a slice of the onscreen `visibleCols`

