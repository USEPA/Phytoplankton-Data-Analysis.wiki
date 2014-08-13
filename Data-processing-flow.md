Here are the key steps in processing the excel files.

fileSummary.R essentially does an inventory of all the excel ( xls or xlsx suffixes ) in the originalData directory.  Information such as the number of sheets, names of sheets, dimensions of tables, and file size down to the byte are recorded.  Files with identical properties down to the byte are considered identical and only one is processed.  Ultimately,  the short list of file names and sheet names are processes.  Batches were created of groups of files with common headers and dimensions.


The file helpfunctions.R contains several useful function.  The one worth noting is chunck_check which runs a series of checks on the data formatting before appending the recently processed data.   Additional tests can be added to this function as new types of errors occur.
 
Things to note about masterScript.R
* The field processed on the object OUT begins set to FALSE.  As files are processed or addressed, this is changed to TRUE.
* At the beginning of each subsequent script, unprocessed scripts are subset for further processing.  Because of this, it is highly recommended that these scripts referenced in masterScript be run in order.  Different sequences might work, but they haven't been checked.
* The field script - contains the script used to process each batch.  This helps in trouble shooting.  The field script may also contain a comment when a file or a batch of field are deliberately not processed.  For example, there are a few financial files contained in the directories.  In other cases, sheets contain redundant information.


At the end of each referenced script, algae or water quality data frames are appended to existing  csv files by using the argument write.table and append = TRUE.


The full algae files have been getting too large to commit to the repo, so we have been exchanging them by ftp.