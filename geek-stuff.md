geek stuff:

**GTKfindit** is designed to search for a string (including wildcards like * and ?) in a specified path and all sub-directories under it.

GTKfindit uses `find` to search for files and sub-directories which match the string, under the specified directory.

at the beginning of search2.sh info on the search as well as the start time is written to results.txt

then find is run with the directory specified in `find.direct.txt` (stored as `$DIRECT`)

and the (-name) search string specified in `find.it.txt` (stored as `$FINDIT`)  like so:

`find "$DIRECT" -name "$FINDIT" >> results.txt`

then some search info is printed  along with the end time of the search.