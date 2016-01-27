# How my solution could be different in a real world system

In a real world system I would make far fewer assumptions about the correctness of the data being input, and would be able to handle cases with faulty CSVs. Further, I would allow for more flexibility in the specification of the configuration.  Users would be able to perform operations based on column names instead of merely by index.  Additionally, I would use a more robust and secure database, and potentially a more appropriate hashing algorithm, dependent on additional information about the data being processed.   I would also have a more complex system for storing data.  Instead of one table per csv, I would perhaps have tables based on columns or other data metrics.

Also since, the pandas translation of a dataframe to a sqlite3 requires the datatype of columns to be convertible to a string, I wasn't able to ensure the appropriate typecasting, but I would expand on that in a real world application.
