
## Goal: filter the current term's booklist to:
- Remove titles that don't meet selection requirements.
- Flag titles that we've checked/attempted to purchase in the last year
- Flag titles with previously established access (ie titles that have been purchased or used in the CDA program in previous terms)
## Files Needed
- Booklist (list of all required books for the current term)
- List of titles used in library eBook purchasing program in previous terms (ie titles purchased and titles with existing access).
- NOTE: {} curly brackets indicate a variable that you must enter (usually term, which at UO is a 6 digit number) so for example `CDA/{term}_selection` would actually be `CDA/202401_selection`
## In excel, Power Bi, python or other preferred tool:
I do most of these steps in Power Bi automatically, but they could easily be added to a script or performed manually.
1. [ ] Start with booklist data. Columns should include: Term, Department, Course Number, CRN/course id, Instructor, Instructor email, Title, ISBN, Price, Publisher, Book Type (ie required, recommended, etc), Instructor Note.
2. [ ] Select all rows (cmd A) and format as a table.
3. [ ] Delete rows:
    1. [ ] Publishers: remove publishers that don't license to libraries.
    2. [ ] Book Type: required only 
    3. [ ] remove 'No ebook allowed
    4. [ ] Enrollment (25 students or more)  
4. [ ] Create a directory `CDA/{term}_selection` 
	1. Save book list as `ds_first_all_titles.xlsx` – this will be the input for `selection_first_pull.py` and an input for `selection_second_pull.py`  to remove all first pull titles. 

## Python
1. [ ] Change `term` in `selection_first_pull.py` to current term.
2. [ ] Files must be in `CDA/{term}selection` and the script must be in `CDA` folder.
	1. [ ] input files: list of all titles checked or used in previous terms: `CDA/all_titles_purchased_not_purchased.xlsx` and pre-filtered booklist: `CDA/{term}_selection/ds_first_all_titles.xlsx`
3. [ ] Run `selection_first_pull.py` 
	1. [ ] This will compare `CDA/purchased_not_purchased.xlsx` to the first-pull filtered book list and produce an output file  
	2. Script will produce an output file: `[term]_first_output.xlsx` . Columns will include:  all columns from the booklist table, plus columns from the `purchased_not_purchased` list:  `DRM, purchased?, Title_cda,` and `term_cda`
		1. titles that were purchased or attempted to be purchased will still be in the sheet -- they will have data in the purchased_not_purchased columns, rows without data in those columns have not been checked in the library ebooks purchasing program before.

## QC
Review list and remove titles that shouldn't be purchased (this is the process we use at UO but this will be different for every institution, and could be incorporated into a python script instead of performed manually)
1. [ ]  Add a flag column ('flag') instead of deleting rows add a note to remove.
2. [ ] Format as a table
3. QC checklist:
	1. [ ] Check for No Title 
	2. [ ] Check blank titles and blank ISBNS 
	4. [ ] Remove workbooks, hw systems
	5. Look for (these are words or characters that often appear in home work systems, update for your institution):
		1. [ ] InQuizitive
		2. [ ] Zaps
		3. [ ] +
		4. [ ] Kit
		5. [ ] Think python (OER)
	6. [ ] Check book type
	7. [ ] Check low enrollment courses
	8. [ ] Check notes from instructors 
	11. [ ] Check null/blank instructors 
	14. [ ] Check for blank max enrollment (pulled from banner, more up to date on course cancellation)
	15. [ ] flag titles from past terms
		1. [ ] For past term purchased = no titles that were checked over a year ago, flag for acquisitions but don't removel
4. [ ] Duplicate the sheet, in the duplicated sheet remove all flagged titles, unless they are past term titles checked over a year ago, then keep the flag but don't remove them.
5. [ ] Use 'remove duplicates' to remove duplicates on 'Title' and ISBN
6. [ ] Remove any columns not used be acquisitions 
7. [ ] Final checks
8. [ ] Send to acquisitions with any term specific updates and timelines.