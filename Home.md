Welcome to the cda wiki! Below is a table of contents for the wiki and an overview of the entire library eBook process and all of the scripts in this repository. For a summary of what you can expect the scrips in this repository to help you with, please start by reading the overview. This workflow was designed at the University of Oregon and may not translate well to other institutions and situations, but hopefully it can be a helpful starting point to others doing similar work.

# Table of Contents:
* Overview of the Scripts (below)
* Selection (pre-purchasing booklist processing)
    * [First round of booklist data (first pull)](https://github.com/alliaservice/cda/wiki/1.1-Selection-%E2%80%90%E2%80%90--First-Pull)
    * [Second round of booklist data (second pull)](https://github.com/alliaservice/cda/wiki/1.2-Selection-%E2%80%90%E2%80%90-Second-Pull)
* Notification 
    * [2. 1 Before running scripts](https://github.com/alliaservice/cda/wiki/2.1-Notification-%E2%80%90%E2%80%90-Before-Scripts)
    * [2. 2 Script 1 and QC 1](https://github.com/alliaservice/cda/wiki/2.2-Notification-%E2%80%90%E2%80%90-script-1-and-QC-1)
    * [2.3 Script 2 and QC 2](https://github.com/alliaservice/cda/wiki/2.3-Notification-%E2%80%90%E2%80%90-script-2)
    * [2.4 Mail Merge / Power Automate](https://github.com/alliaservice/cda/wiki/2.4-Notification-%E2%80%90%E2%80%90-Mail-Merge-and-Power-Automate)
    * [2.5 Email Templates](https://github.com/alliaservice/cda/wiki/2.5-Notification-%E2%80%90%E2%80%90-email-template)
* [Reporting](https://github.com/alliaservice/cda/wiki/3.-Reporting)


# Overview of the scripts
## A note on file types
All of the input and output files for these scripts are excel files. Initially I used csv files for these processes, but I found that ISBN numbers sometimes degraded in csv files. Since ISBNs are used for joining in several scripts I switched to excel. Power Automate also prefers Excel files, and none of the files are large enough for it to be an issue.

## Selection
The selection process is specific to the type of data our bookstore provides. Our bookstore sends us the booklist twice leading up to the start of the term, so I perform the selection process twice.

### Selection workflow: 
1. Our campus bookstore sends me the booklist. Depending on the term, this happens 2-3 times, as faculty continue to report their materials. We usually get the first list at least 4 weeks before registration opens, and the second (more complete) list around 6-8 weeks before the start of the term.
2. I load the booklist data into a Power Bi dataset that also includes up to date course schedule and enrollment data that we pull from our campus institutional data repository. I format the data and do some initial filtering in Power Bi (this includes filtering out publishers that are unlikely to sell eBook licenses to libraries, and applying our enrollment criteria which is currently set to 15 or more students). This process isn't described in the more detailed documentation since it's very specific to my process, instead I share a list of filters that could be used in any spreadsheet tool.
3. I export that initial filtered list from Power BI to excel and use the `selection_first_pull.py` script to do some basic cleanup, and flag titles that have been included in CDA selection in past terms. This includes titles we've attempted to purchase but were unavailable, titles we purchased in previous terms, and titles we already had access to in previous terms.
4. I use the `selection_second_pull.py` script to do the same cleanup steps on the second and third rounds of book store data. However, this script also filters out all the titles that were already included in the first data pull so I don't send our acquisitions team duplicate titles.

## Notification

The notification process can be challenging because books are used in multiple courses, they're used multiple times by the same instructor, or multiple times by different instructors. And many instructors use multiple library eBooks in their courses. The goal is to send instructors one email that tells them about all of their books, without duplicating book information ([see an example email here](https://github.com/alliaservice/cda/wiki/2.5-Notification-%E2%80%90%E2%80%90-email-template)). After running the scrips in this repository, I use microsoft's Power Automate as a mail merge tool to send the emails. While this process could be done in Python or with the command line, I haven't had time to figure that out yet. 

Notification workflow: 

1. The acquisitions team sends me a spreadsheet that lists every title they purchased, and every title we had existing access to. 
2. I use the `notification_CDA_pt1` script to merge the acquisitions spreadsheet with the booklist and course information (the acquisitions spreadsheet doesn't include any of the course info from the booklist), and prepare a well formatted spreadsheet for manual QC review.
3. I do a manual review of the titles to ensure that the classes haven't been cancelled, the catalog links work, and the licenses are correct.
4. I use the `notification_CDA_pt_2` script to reformat and compile the booklist into two spreadsheets. The first sheet, `{term}_emails.xlsx`, has one row for every instructor that needs to be notified about an available library eBook. These sheet does not have accurate book information in it. The `{term}_books.xlsx` file has one row for every book used in a course section. If a book is used by multiple instructors, it is listed multiple times, once for each instructor.
5. I use Power Automate to automate sending the emails. I send one email for each instructor on the `emails` list and use the `books` list to generate a table of all the book(s) for that course. The email and book lists act like a mini relational database.

## Reporting

I run the reporting script after I finish the notification process, it's intended to format data to load into my Power Bi dataset to easily report on the program. I imagine it won't be very useful to others since it's a very simple script and it's intended to work with my unique Power Bi setup. All reporting is currently based on the booklist before QC, since titles removed during QC are usually removed because of a notification issue, not because they shouldn't be reported on.
