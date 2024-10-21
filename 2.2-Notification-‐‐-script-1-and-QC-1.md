
## Summary of `notification_CDA_pt1.py`:
The scripts are well documented, but for those new to python this is a summary of everything the script does.
1. Import python libraries.
2. Define term variable
3. Get absolute path and read in data (edit the absolute path and file paths or file names here)
4. To print the column names of all the columns of all the read-in files, uncomment the print(keys()) line.
5. Add a `Purchased?` Column to acquisitions data based on which file it's in and append into one data frame named ‘acq’. (Edit this if all your aquisitions data is in one table/sheet)
6. `acq_past` is pulled from main CDA folder and is past term CDA titles, (script changes column names to match other acq records and remove purchase = no titles), and appends into the `acq` data frame
7. Fill blank term_cda with current term (only current term titles won't have a value because it's a column from the past terms file). `term_cda` is the term that a title was first used or purchased as part of the cda program, whereas `term` refers to the term a title was used in a course (so one title can have multiple `terms` as it is used and reused in multiple terms but only one `term_cda`)
8. Use an Outer join (merge) to merge in the full booklist.
9. Select only rows that have an acq record (by looking for rows where the DRM column isn’t blank) and save to `matching` data frame
10. Title QC:
	1. Add lower case title columns (normalize and put the columns next to each other)
	2. Iterate through each title and each word in each title and add a flag column that counts how many words are different -- this will help title matching QC
11. write to excel`[term]_merge_matching` this is the main output file.
12. Replace blank values in the all titles (df_main) data frame in the ‘Purchased?’ column with “no”,  if the `purchased?` column is empty it means there is no matching acq record so we do not own it and weren’t able to purchase it.
11. Script will print some stats.

## Quality Check 1:

1. [ ] In  `{term}_merge_matching.xlsx`
	1. [ ] There will be lots of unmatched acquisition rows for past terms (any title that was used in a past term but not in the current term will be included but will not have any booklist data in the booklist columns) – most of these rows can be deleted, but specifically check for unmatched  rows for the current term (look in the  `Term_cda` column for any unmatched rows from the current term, if there are unmatched rows, that means that a title you purchased for the current term didn't show up in the booklist, often that means the acquisitions team listed a different ISBN than the booklist, and you should manually check the booklist for the title and add it back to the spreadsheet) 
	2. [ ] Remove unmatched rows from previous terms
	3. [ ] Sort by title_flag and make sure titles match, paying special attention to title_flag > 0 (# of words different in ds vs cda titles)
		- this step may not be necessary for all institutions, but we've had issues in the past where a title matching process in Alma led to the wrong ISBN being associated with a title, so this step compares the title listed in the booklist to the title in the acquisitions list that is pulled from Alma and can help catch bad matches.
	1. [ ] Add a flag column to flag courses to remove (leave them in merge_matching to use for reporting)
	2. [ ] Highlight duplicate libSearch links and sort by links, so you only check each one once
		1.  [ ] Check every libSearch link: title and license -- if there's an issue remember to update all dupes if highlighted
		3. [ ] If there is a problem with a former term book: update purchased_not_purchased master list
	4. [ ] Instructors: make sure all instructor names and emails are filled in (no TBA instructors), and flag any instructors you want to email personally.
	8. [ ] Check notes from instructors (could have changed or caught a new course in comparison)
	9. [ ] Check for no eBook allowed = yes could come up in the full comparison
	12. [ ] Cannot have blank rows left (esp no blank instructor emails!!)
	13. [ ] Save to `CDA/notification_{term}/{term}_merge_matching` (without removing flagged rows)
2. [ ] Save copy to `CDA/notification_{term}/{term}_merge_matching_clean.xlsx`
	13. [ ] Delete flagged rows 
	14. [ ] all remaining rows will be included in automated emails, deleted rows will not be included.

## Update script 2
Updates to `notification_CDA_pt2.py` script
1. [ ] Update term to current term
2. [ ] Check that all file paths / file names are correct
3. [ ] Define column names with column names that match the columns in your table (update the text in quotes to match your column names if needed)
4. [ ] Update license text in `notification_CDA_pt2.py` to desired text. This text will appear in the License column in the table in each notification email (==see email example)
5. [ ] Update `limite_ex_search` list if needed. The first value is the value to search the 'DRM' column for if the title has a limited license (ie search for 'cop' because a limited license will have the text copy or copies in it and an unlimited license won't), the second value is a long explanation of a limited license and will appear in the body of emails if one or more books in that email has a limited license.
6. [ ] Update limit_ex_else variable if desired. This is the text that will display if 'cop' does not appear in DRM column (ie the explanation of unlimited licenses
7. [ ] update `license_search_list`  if needed. This list of lists is used to add the 'license text column' to the data frame using the `conditional_col` function. The first value in the first list is the unique text to search for in the DRM column that indicates a unique value, the second value is what will be added to the license text column, and the third True value indicates that the original DRM column text should be appended to the end of the second value. In the second list the first item is a unique value to search the DRM column for unlimited license titles and the second item is the text that will be added to the license text column.
