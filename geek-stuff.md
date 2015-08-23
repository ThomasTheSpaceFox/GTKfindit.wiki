geek stuff:

**GTKfindit** is designed to search for a string (including wildcards like * and ?) in a specified path and all sub-directories under it.

 it uses find to generate a list of sub-directories in the directory entered.
it then generates every possible filename and path combination of the search string entered, checking each one with a if then command coupled with a test -e check. if the generated filename and path exists it is sent to output (results.txt) and the value of counter.txt is read, then increased by one using bc, then written to. counter2.txt works in the same way except it is implemented to count the number of directories that contained results.

the end values of counter.txt and counter2.txt are used to print the number of results and the number of directories that results were located in.