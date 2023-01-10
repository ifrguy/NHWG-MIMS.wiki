***
## eServices Import ##

 * [Overview](https://github.com/ifrguy/NHWG-MIMS/wiki/eServices-Import#overview)
 * [Getting Tables](https://github.com/ifrguy/NHWG-MIMS/wiki/eServices-Import#getting-tables)
 * [Preparing Tables](https://github.com/ifrguy/NHWG-MIMS/wiki/eServices-Import#preparing-tables)
 * [Importing Tables](https://github.com/ifrguy/NHWG-MIMS/wiki/eServices-Import#importing-tables)
 * [Files](https://github.com/ifrguy/NHWG-MIMS/wiki/eServices-Import#files)

***

#### Overview ####

In order for MIMS to do its job it is necessary to pull the top-level
data for the entire organization from eServices.  The eService data
dump comes in the form of a single large *.zip* file which contains
tables of member information known as **CAPWATCH**.  After retreiving
the **CAPWATCH** tables they need to be filtered and massaged into a
from suitable for import into MongoDB.  Once the desired tables have
been extracted from the *.zip* file and cleaned up they are imported
into the database in the next step.

Each step in the import process has been kept distinct for
philisophical reasons and simplicity.  Philosophically, I beleive, a
program or function, should do a single task and do it well, and as
simply as possible.  With homage to the giants of computing Dennis
Ritchie, and Brian Kernighan for their thoughtful design choices.

***

#### Getting Tables ####

Getting the eServices data consists of two distinct steps. First the
tables must be pulled from eServices. Second the tables must be
cleaned up and prepared before importing.  The data supplied by
eServices comes in the form of *CSV* files, that is a collection of
row tuples where each data item is separated by a comma *","*.  Each
file contains a single header row naming each column, e.g. CAPID,
MbrStatus.

Pulling the tables from eServices can be accomplished in two ways.
First, directly, by logging in to eServices and downloading a complete
dump of all the tables for the organization. This is a time consuming
manual operation.  Alternately, and the suggested method, is to use
the *capwatch2.py* downloaders script.  Once the credentials and
configuration for *capwatch2.py* have been properly set downloading of
the organizations data can be automated and scheduled, so it happens
automatically and without manual intervention.

#### Notes: ####

 * In order to use *capwatch2* you will need access permission from your
WSA and commander.  This privilege must be renewed annually.
 * For security you are advised to restrict access permissions to the 
credentials file: *capwatch2_creds.py* to only the system user
responsible for running the download.

#### Preparing Tables ####

After the CAPWATCH table *.zip* has been downloaded a selection of
tables will be extracted and reformatted into a form suitable for
importing into MongoDB.  This is accomplished with the *getTables*
script. The *getTables* script extracts the tables as defined in the
*getTables.conf* file and processes each table through a filter to
perform the reformatting.  All fields in the *CAPWATCH* tables are
quoted string values, that is they are all strings.  CAPID fields are
quoted, date fields are quoted strings not ISO dates. A major function
of *getTables* is to convert these data fields to numbers and dates.

#### Notes: ####
 * For a quick view of usage and options you may run: *./getTables -h*
   from the command line.

***

#### Importing Tables ####

Importing the extracted and cleaned *CAPWATCH* tables is preformed by,
the obviously named script *importTables*.  Before using
*importTables* it is necessary, as with other scripts, to fill-in the
credentials and configuration files as appropriate for you set-up.
The *importTables* function looks at its configuration file to
determine which tables are to be imported, this may be overriden on
the command line with different table names, and then calls the
MongoDB importer to load the tables into the appropriate collections
in the database. By **default** *importTables* **drops** (deletes)
each collection before importing.  Dropping each collection prior to
importing removes the collection and it is recreated with the new data
from the import operation.  You may choose to have *importTables*
update (upsert), short for update, or insert, each collection rather
than *drop*.

#### Notes: ####
 * For security you are advised to restrict access permissions to the 
credentials file: *importercreds* to only the system user
responsible for running the import.
 * For a quick view of usage and options you may run: *./importTables -h*
   from the command line.

***

#### Files ####

These scripts are located in the **MIMS** subdirectory

 * **capwatch2.py** - eServices CAPWATCH downloader
   * **capwatch2\_conf.py** - configuration file
   * **capwatch2\_creds.py** - eServices credentials
 * **getTables** - extracts and prepares tables for import into MongoDB
   * **getTables.conf**- configuration file
 * **importTables** - imports the prepared tables into MongoDB
   * **importercreds** - MongoDB importer credentials
   * **importTables.conf** - configuration file
 
