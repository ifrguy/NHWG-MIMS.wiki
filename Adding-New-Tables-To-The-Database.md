
## Adding New Tables to The Database ##

 * [Overview](https://github.com/ifrguy/NHWG-MIMS/wiki/Adding-New-Tables-To-The-Database#overview)
 * [Adding a Table](https://github.com/ifrguy/NHWG-MIMS/wiki/Adding-New-Tables-To-The-Database#adding-a-table)
 * [Files](https://github.com/ifrguy/NHWG-MIMS/wiki/Adding-New-Tables-To-The-Database#files)

***

### Overview ###

MIMS starts with a basic set of tables *(collections)* for managing
members.  The initial set up of MIMS using the *mongodb-seed.js*
MongoDB mongo shell script to initialize the base MIMS
collections. The basic collections: 'Achievements', 'Commanders',
'DutyPosition', 'Google', 'GoogleGroups', 'MbrAchievements',
'MbrAddresses', 'MbrContact', 'Member', 'equipment' are sufficient to
handle all the current functions supported by MIMS.  However, you may
wish to add eServices tables for other purposes.

This section only covers adding additional eServices tables.  Adding
non-eService data or Google Workspace data is currently handled on an
individual basis by specialized shell or javascript programs, that is
you will need to create scripts capable of handling those datasets.

***

### Adding a Table ###

Adding a new eServices *(CAPWATCH)* table to the MongoDB database consists of the
four steps.

#### Steps ####
* Updating the TABLES variable in *getTables.conf*
* Adding the comparision fields to the UPFIELDS array in
  *importTables.conf*
* Defining the datatypes for each field in the tables CSV file.
* Creating *pre* and *post* scripts to be applied [optional].

*The order is not really important, but all steps must be completed.*

#### Step 1 ####

Add the name of the eServices table you wish to import to the
**TABLES** list in the *getTables.conf* configuration file.

```
# getTables configuration options

# Archiver - application to unzip/decompress CAPWATCH download
ARC=unzip

# Max age in hours after which the zip archive is considered stale (expired)
MAX_ZIP_AGE=23

# Default Zip file
ZIP=$HOME/downloads/example.zip

# List of Tables to extract
TABLES="Commanders Member MbrContact MbrAddresses MbrAchievements DutyPosition equipment"
```

#### Step 2 ####

You will need to tell *importTables* which field or fields will be used
to compare incoming records to exsiting records in order to determine
if the currently considered record should be update, or a new record
inserted into the collection.

This is done by adding a new entry to the **UPFIELDS** associative
array in the *importTables.conf* configuration file.  The array is
keyed by the name of the table you wish to import followed by the
fields to compare.

As an example the *Member* table needs only the members CAPID to
determine if a new record should be inserted, or an existing record
updated. As you can see in the example below the *Member* table lists
only the 'CAPID' field.  You may need additional fields for other
records.

**UPFIELDS associative array from the *importTables.conf* file:**
```
declare -A UPFIELDS
UPFIELDS[Commanders]='ORGID'
UPFIELDS[Member]='CAPID'
UPFIELDS[MbrContact]='CAPID,Type,Priority'
UPFIELDS[MbrAddresses]='CAPID,Type,Priority'
UPFIELDS[MbrAchievements]='CAPID,AchvID'
UPFIELDS[DutyPosition]='CAPID,Duty,FunctArea,Lvl,Asst,ORGID'
UPFIELDS[equipment]='assetcd'
```

During the import tables run the appropriate comparison fields are
selected by the table name and supplied to the *mongoimport* utility.
The *mongoimport* will use the supplied field names to determine if
there is an existing record, if so it will be updated with the new
data from the input CSV file, if no matching record is found
*mongoimport* will insert an new record into the database.

#### Step 3 ####

Each table has associated with it a *types* file that tells the
importer how to type each field when importing.  So, for example the
*Member* table's associated *type* file is *Member.types*.  The
*Member.types* tells the importer that the *CAPID* field is to be
imported as a 32-bit integer value.  The example below shows an
excerpt from the *Member.types* file:

**Member.types (excerpt) file:**
```
CAPID.int32()
NameLast.string()
NameFirst.string()
NameMiddle.string()
NameSuffix.string()
```

The types are MongoDB specific and tell the MongoDB importer how to
type each field.  There are many types ranging from booleans, strings,
numerics, dates.  You can find the complete list of MongoDB supported
types [here](https://www.mongodb.com/docs/database-tools/mongoimport/#std-option-mongoimport.--columnsHaveTypes)

**NOTES:**

 1. Typing is **only** used when importing **CSV** files, **JSON**
    files are typed by the standard JSON typing rules.<br/>
 2. Typing is mandatory. If a table does not have and associated
    *types* definiton file the import will fail with an error.<br/>

#### Step 4 *(optional)* ####

Each imported table may have an associated *pre* and *post* MongoDB
javascript file.  It is not required, but gives you the opportunity to
preform some database operations before and after importing a table.
By convention *pre* and *post* script files must be named for the
table they are associated with and have the suffix *-pre* or *-post*
depending on which operation is to be preformed.

Example: the *DutyPostion* table has an associated pre processing
script. The DutyPosition *pre* script clears the entire MongoDB
collection prior to importing.

**DutyPosition-pre.js**
```
db=db.getSiblingDB("WING");
db.DutyPosition.deleteMany({});;
```
These scripts may contain any valid MongoDB javascript, but they are
limited in power by the MongoDB the privileges of the user that calls them.
Again these are optional scripts.

#### Finally ####

Once you have completed all the prerequesites above you are ready to
import your new table using the process outlined in [Doing Things From
The Command Line](httpd://github.com/ifrguy/NHWG-MIMS/wiki/Doing-Things-From-The-Command-Line#importing-cap-data)

***

### Files ###

All of the files are found in the *./MIMS* subdirectory. In addition
associated helper scripts.

 * *getTables* - extract CAPWATCH tables from the archive
   * *getTables.conf* - configuration file
 * *importTables* - Import table(s)
   * *importTables.conf* - configuration file
   * *\*.types* -  **mandatory** one per table specifies the data type for each
     field.
   * *\*-pre.js* - **optional** javascript code to executed before import.
   * *\*-post.js*  - **optional** javascript code to executed after import.
