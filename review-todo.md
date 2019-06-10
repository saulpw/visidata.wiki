# for each module, consider

1. ideal place in the source
2. unit test or system test ideas
3. quirks it has
4. for each command:
    - is in commands.tsv?
    - if global, should be on a specific sheet?
    - where does it belong in the manpage?
    - are the features documented in the user documentation?
5. list all API functions?
  - note which ones have/need docstrings
6. note down thoughts from each line as they come up
  - things saul remembers about why specific details
  - put in appropriate place in toc
7. unclear things (probably do not comment now)
8. names that could/should be changed (do not change now)
9. part of which larger recipes?
10. move things to deprecated.py

# open questions
- should we separate keybindings from command definitions by longname?
  - pros: makes more skinnable; helpstr already moved
  - cons: grep less useful, maybe
  - depending on answer to question, we decide where to move contents of vimkeys.py
- rowtype and newRow -> do a survey on them and fix them
    - usage of them is 1/2 and 1/2 (this is coming home to roost because of deferredAdd)

# notes on api
- deprecate replayableOptions -> option(replay=True)

# visidata sources remaining to review

|pathname                         |lines               |
|---------------------------------|--------------------|
|visidata/vdtui/\_\_init\_\_\.py  |1124                |
|visidata/vdtui/\_sheet\.py       |720                 |
|visidata/vdtui/column\.py        |396                 |
|visidata/vdtui/color\.py         |114                 |
|visidata/vdtui/wrappers\.py      |98                  |
|visidata/vdtui/cliptext\.py      |71                  |
|visidata/vdtui/textsheet\.py     |42                  |
|visidata/vdtui/helpers\.py       |14                  |
|visidata/tests/test\_commands\.py|73                  |
|visidata/tests/test\_edittext\.py|64                  |
|visidata/man/parse\_options\.py  |71                  |
|visidata/canvas\.py              |681                 |
|visidata/cmdlog\.py              |396                 |
|visidata/data\.py                |358                 |
|visidata/input\.py               |349                 |
|visidata/asyncthread\.py         |321                 |
|visidata/metasheets\.py          |226                 |
|visidata/shell\.py               |258                 |
|visidata/pivot\.py               |231                 |
|visidata/pyobj\.py               |248                 |
|visidata/join\.py                |209                 |
|visidata/clipboard\.py           |187                 |
|visidata/path\.py                |243                 |
|visidata/selection\.py           |139                 |
|visidata/movement\.py            |131                 |
|visidata/graph\.py               |141                 |
|visidata/aggregators\.py         |131                 |
|visidata/freqtbl\.py             |82                  |
|visidata/\_types\.py             |107                 |
|visidata/regex\.py               |84                  |
|visidata/slide\.py               |46                  |
|visidata/describe\.py            |91                  |
|visidata/tidydata\.py            |82                  |
|visidata/plugins\.py             |93                  |
|visidata/sort\.py                |50                  |
|visidata/\_\_init\_\_\.py        |82                  |
|visidata/freeze\.py              |53                  |
|visidata/expr\.py                |45                  |
|visidata/zscroll\.py             |23                  |
|visidata/layout\.py              |30                  |
|visidata/namedlist\.py           |45                  |
|visidata/diff\.py                |25                  |
|visidata/urlcache\.py            |34                  |
|visidata/colors\.py              |21                  |
|visidata/utils\.py               |29                  |
|visidata/transpose\.py           |24                  |
|visidata/search\.py              |18                  |
|visidata/errors\.py              |11                  |
|visidata/motd\.py                |18                  |

## loaders

|pathname                         |lines               |
|---------------------------------|--------------------|
|visidata/loaders/pcap\.py        |411                 |
|visidata/loaders/tsv\.py         |171                 |
|visidata/loaders/sqlite\.py      |145                 |
|visidata/loaders/html\.py        |129                 |
|visidata/loaders/mbtiles\.py     |130                 |
|visidata/loaders/json\.py        |117                 |
|visidata/loaders/xlsx\.py        |104                 |
|visidata/loaders/csv\.py         |101                 |
|visidata/loaders/postgres\.py    |106                 |
|visidata/loaders/shp\.py         |97                  |
|visidata/loaders/png\.py         |98                  |
|visidata/loaders/ttf\.py         |91                  |
|visidata/loaders/graphviz\.py    |72                  |
|visidata/loaders/xml\.py         |75                  |
|visidata/loaders/\_pandas\.py    |63                  |
|visidata/loaders/hdf5\.py        |37                  |
|visidata/loaders/fixed\_width\.py|57                  |
|visidata/loaders/sas\.py         |45                  |
|visidata/loaders/markdown\.py    |33                  |
|visidata/loaders/zip\.py         |30                  |
|visidata/loaders/http\.py        |25                  |
|visidata/loaders/spss\.py        |21                  |
|visidata/loaders/yaml\.py        |17                  |
|visidata/loaders/npy\.py         |16                  |
|visidata/loaders/xlsb\.py        |15                  |
|visidata/loaders/\_\_init\_\_\.py|0                   |

## finished
|pathname                         |lines               |
|---------------------------------|--------------------|
|visidata/vimkeys\.py             |14                  |
|visidata/dev\.py                 |17                  |
