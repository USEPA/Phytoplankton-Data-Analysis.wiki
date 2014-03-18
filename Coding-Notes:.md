## Use of ND
Results are sometimes listed as ND with the U qualifier.  More commonly, the U qualifier is listed with result being  reported as < detection limit.  I propose listing a ND result as -777.  The user will have to be aware when this done.  Also - we are not checking to see if the reported value is in fact the same as the detection limit.
In instances where data are reported as ND with the U qualifier AND a detection limit (DL), could we report the result as 1/2 the DL rather than -777?  So far there are only 8 such cases.

## Dual Censored data

For at least one analyte, results are sensored high and low.  For example, ">0.2, < 5.0".  For these type of results which so far have only appeared in water quality data, there are two additional fields results_num2 and qual2.  These contain the second qualifier as well as the second result.  Overwhelmingly, these fields are filled with NA.

## Missing date or time

When time or date is not available the the 24 digit sample ID is created using 9999 or 99999999.  This could created analysis problems.

## Individual vs Total Biovolume
In this file "Drew data/d/EFR phyto 8-23-2011 (2).xls" individual biovolume is extracted based on the assumption that one can calculate total biovolume.
Jake--It would be preferable to import "Total biovolume" into data frame.

## Units
Are both cells per liter and cells per mL used.  Verify.
Jake--yes, both units are used.  Hopefully they are indicated in the Excel files.

### depth reported as "comb" set to 999

### replicates

After the algae data was compiled, it was checked for replicates.  Artificial id's were created by pasting ID and taxa ( to form id1) as well as ID, tax, cell density and biovolume (to form id3).   The latter id (id3) should identify unique records.  When the four-component ID returned more than one record, only one was retained in the final database.  When after these records were removed records were counted by id3.  When there were more than one record per id, they were checked.  When records came from the same sheet, they were labeled as replicates ("R").  There were several hundred which came from multiple files.  These were labeled with a "Q".  Technically, they have different cell densities and biovolumes, so they might be replicates. However; many of the values were similar - making me suspect that the different values might just be due to roundoff errors propagated by copying formulas in spreadsheets.  These might be further investigated.  