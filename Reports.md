## Reports ##
This section gives an overview of reporting with MongoDB.

[Overview](https://github.com/ifrguy/NHWG-MIMS/wiki/Reports#overview)<br/>
[Report Construction](https://github.com/ifrguy/NHWG-MIMS/wiki/Reports#report-construction)<br/>
[Report Example](https://github.com/ifrguy/NHWG-MIMS/wiki/Reports#report-example)<br/>

***
### Overview ###

Using the power of the MongoDB many useful reports can produced, and
even data sets for other purposes.  MongoDB's native language is
Javascript, and its native data representation is BSON (Binary JSON).
For those used to pulling data from a database with SQL this will be a
bit of a shock.  MongoDB has no native SQL engine.  There are SQL
interpreters that can sit in front of MongoDB and translate, but as
with any translation there are linguistic hurdles.  All of the reports
here are native Javascript only.  Yes, there is a bit more work to get
the output particularly if you are looking for pretty-print, you'll
have to do the formatting yourself.  This is why all the reports here
are produced as CSV output, it's simple to produce and importable into
spreadsheets with zero effort.

If you are looking to make your reports "pretty" the suggestion here
would be to produce the necessary output as CSV files, then use some
other tool like Python to suck the CSV data in and reformat the output
using Pythons considerable formatting capabilities.  You could also
use Perl or any other scripting tool.

Several sample reports are provided in the *Reports* directory.  The
samples should give you some idea of how to pull useful data from
MongoDB.

***

### Report Construction ###

Providing a complete course on writing MongoDB Javascript and *bash*
shell scripts is well beyond the scope of this overview. The web
abounds with *How to* pages for both topics.  You should also check
out *GAMADV-XTD3*, you can look at the [GAMADV-XTD3
wiki](https://github.com/taers232c/GAMADV-XTD3/wiki) to get an idea of
the power of the Google Workspace API it exposes, there you will find
a wealth of information one what can be done on the Workspace
platform.  This is a topic too deep and broad to discuss in this short
document.

Reports in the MIMS command line world are written in two parts.  The
first part is the MongoDB Javascript code to query and produce the
data. The second part is a *bash* shell script used to wrap the call
to the MongoDB shell *(mongosh or mongo)*.  The *bash* shell script
provides all the necessary command information, including the database
user and password for authorization and the name of the Javascript
file to execute.  The shell script also provides a convenient method
to gather command line arguments and where to direct the query output.

***

### Report Example ###

It is strongly suggested that you refer to the *Reports* directory
where you can study several worked reports.

Here is a brief overview of a typical report sent out weekly to inform
staff and unit commanders of new members that have recently
joined. The new members report, as described above, is composed of two
parts. The query is contained in the file
*Reports/NewMembersLastWeek.js* and twenty executable lines of
Javascript code.  This code opens the database, queries and prints
it's output to the STDOUT *standard output file*.  The second part is
the *bash* script *Reports/New-Members-Report-Gen* that is used to
invoke the Javascript, capture the output and send it to a file.  In
this case the CSV file is being sent to a file stored on a Google
Workspace *shared drive* where it will reside and be viewable by staff
and commanders.  The *bash* script also emails notices to a selection
of mailing lists along with a link to the report file.

It should be noted that some of the Javascript report files do not
have a *bash* wrapper script.  These scripts are meant to be run
manually either from the command line, or a running MongoDB command
shell.  They are provided as useful examples of the types of data that
can be retrieved from MIMS.
