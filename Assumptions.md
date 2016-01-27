# Main Assumptions for the Quartet Health Challenge

1. CSV and Config files will be properly formatted, open-able, and contain readable data
1. sha256 is an acceptable and necessarily secure hashing algorithm
1. Columns and rows are accessed by index and not by name
1. identity function is negligible, because the data would be unchanged and thus need not be accounted for
1. sampling rows need only occur by index or by random percentage
1. no operations will need to be performed on columns or rows that don't exist (ie. performing hash on column 8 when input csv contains only 3 columns)
1. program can be run from command line
1. the input csv contains only strings or ints