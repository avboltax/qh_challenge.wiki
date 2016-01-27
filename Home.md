# Using the CSV Parser:

### Format your config file
The configuration file should be a simple JSON blob that specifes the desired actions in the format:
![](http://s23.postimg.org/prqqd82u3/Screen_Shot_2016_01_27_at_8_56_53_AM.png)
where:
*         "h" correlates to applying a hash to the columns specified (eg. [1, 5-7])
*         "i" correlates to applying the identity function to the columns specified 
*         "r" correlates to removing the columns specified
*         and sample can return either the list of specified rows OR a random set of rows, not both.

### Run the parser script with the following command line args
* The name of db table should be specified via the command line argument '--name'.
* The csv to parse should be specified via the command line argument '--csv'.
* The config file file should be specified via the command line argument '--config'.  If no config is specified, the csv will be be saved, as is, to the database. 

A sample execution might look like: `python parser.py --csv 'sample.csv' --name 'sample' --config 'config.json' --sample 'outfile.csv'`