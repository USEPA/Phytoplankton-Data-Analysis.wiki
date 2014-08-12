Here are the key steps in processing the excel files.

fileSummary.R essentially does an inventory of all the excel ( xls or xlsx suffixes ) in the originalData directory.  Information such as the number of sheets, names of sheets, dimensions of tables, and file size down to the byte are recorded.  Files with identical properties down to the byte are considered identical and only one is processed.  Ultimately,  the short list of file names and sheet names are processes.  Batches were created of groups of files with common headers and dimensions.


The file helpfunctions.R contains several useful function.  The one worth noting is chunck_check which runs a series of checks on the data formatting before appending the recently processed data.   Additional tests can be added to this function as new types of errors occur.
 


The full algae files have been getting too large to commit to the repo, so we have been exchanging them by ftp.