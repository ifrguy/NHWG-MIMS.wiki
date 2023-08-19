## Doing Things from The Command Line ##

 * [Overview](https://github.com/ifrguy/NHWG-MIMS/wiki/Doing-Things-From-The-Command-Line#overview)
 * [Scenarios](https://github.com/ifrguy/NHWG-MIMS/wiki/Doing-Things-From-The-Command-Line#scenarios)
   * [Importing CAP Data](https://github.com/ifrguy/NHWG-MIMS/wiki/Doing-Things-From-The-Command-Line#importing-cap-data)
   * [Importing Google Workspace
     Data](https://github.com/ifrguy/NHWG-MIMS/wiki/Doing-Things-From-The-Command-Line#importing-google-workspace-data)
   * [Out of Band Tasks](https://github.com/ifrguy/NHWG-MIMS/wiki/Doing-Things-From-The-Command-Line#out-of-band-tasks)
 * [Files](https://github.com/ifrguy/NHWG-MIMS/wiki/Doing-Things-From-The-Command-Line#files)

***

### Overview  ###

The MIMS system is first and foremost intended to be run in a batch
processing environment.  That is that MIMS and its satellite
applications are designed to be run as frequently scheduled tasks that
in turn produce batch files of *gam* commands that make changes to the
Google Workspace.  This includes adding new user accounts, removing
accounts of member who have fallen off the membership rolls and many
other functions as described in previous sections.

Not withstanding the batch nature of the MIMS suite it can sometimes
be necessary to preform those tasks manually, this requires getting
down and dirty with the command shell as well as the [MIMS
architecture](https://github.com/ifrguy/NHWG-MIMS/wiki/Overview-and-Architecture#architecture)
and [MIMS
organization](https://github.com/ifrguy/NHWG-MIMS/wiki/Setup-&-Configuration#file-structure--organization).
In addition to executing MIMS functions it is also possible to perform
database management functions using the *mongo shell*, with the
appropriate database credentials, although I highly suggest using a
MongoDB developement environment like [Studio
3T](https://studio3t.com).  _Managing the database is well beyond the
scope of this document and is not covered._

This section is not a shell, or command line tutorial, for that
you can find resources on the web, also studying the bash shell
scripts that make up MIMS can be educational. 


***

### Scenarios ###

Rather than bore the reader with an extensive disquisition on each
MIMS command a small set of scenarios are provided to familiarize you
with how to perfrom a few tasks.

All cases will assume that you have logged in to your server by
whatever means you have configured, *ssh (secure shell)* is
recommended for security.  For all the examples the top-level MIMS
directory will be called "WING", all the other MIMS directories are
below that.


#### Importing CAP Data ####

In this scenario we will pull the wing membership data from eServices,
prepare it, and then import it into MongoDB.

First we must be standing in the MIMS proper sub-directory using the
change directory *cd* command. The "$>" is used to indicate the shell
command prompt.

Each command also provides a *help* option with a brief usage and
options list that may be accessed by invoking a command with the *-h*
option on the command line.

**$> cd WING/MIMS**

Now we can pull the membership data *aka CAPWATCH* This assumes you
have been granted the appropriate permissions by your WSA and
commander.  I assume you have already set the appropriate
configuration options in the *capwatch2_conf.py* configuration file,
including organization and other items.  Also you must configure the
login credentials in the *credentials.py* file.

**$> ./capwatch2.py -v**

*the above is verbose, it will indicate what it is doing at each step
in the retrival process* If successfull the above command will result
in a .zip file in the configured download directory, in this case
*WING.zip*

Before we can import any tables they must be extracted from the *zip*
archive and some filtering must be performed.  This is done using the
*getTables* script.  The *getTables* script can either extract the
default tables as specified in the *getTables.conf* configuration
file, or you may specify tables on the command line.  In this scenario
we assume the configured default tables.

**$> ./getTables**

This will extract all of the default tables and filter and convert
them to be acceptable for importing into MongoDB in the next step.

This is the final step, importing the tables into MongoDB.  Here,
again, as with *getTables* you may simple allow the default tables to
be imported using the default options, or you may specify tables and
other options on the command line.

**$> ./importTables**

At this point, if all has gone without errors, the tables are have
been imported into the database and are ready to be used by other
functions.

#### Importing Google Workspace Data ####

In the current MIMS implementation two different types of information
are pulled from the Google Workspace environment.  First, all the user
accounts, and second all the Workspace groups and their members.
These operations are somewhat simpler than dealing with CAPWATCH data
as the Workspace data is retrieved in, more or less, its native JSON
format which require little to no pre-processing. Workspace
information is pulled using two shell scripts: *importGoogle*,
*importGroups*.

#### Import Workspace accounts

Here, again, as in the previous example you must first be standing in
the MIMS sub-directory of the tree.

Change to the working directory

**$> cd WING/MIMS**

The *importGoogle* script, by default, attempts to import the local
file named "*Google.json*".  For this example we will assume the
Workspace data has not be downloaded yet and will instruct
*importGoogle* to first download all of the Workspace accounts.

**Note:**
*importGoogle* assumes the import file is a JSON file and is named
**Google.json**, this is not currently optional.

**$> ./importGoogle -D -c**

The above command tells the importer to download all the Google
Workspace accounts and clear the *Google* collection prior to importing.
The *-D* option tells the importer to attempt to download all of the
accounts to the local file **"Google.json"** and perform some minor
filtering.  Once the download has completed *importGoogle* will import
that account data into the MongoDB collection *Google*, if the
collection does not exist it is created.  By default *importGoogle*
performs and "upsert" operation, that is if a record exists it will be
updated, if the record does not exist it is created in the database.
The *-c* option clears the collection before importing, this should be
done on each import to assure that deleted accounts are not
retained. It can also be handy if you need to restart the Google
collection if it has become corrupted or damaged in some way.  You can
see other options by using the *-h* help option.

#### Import Groups ####

As in previous examples we assume the base name of **WING** for the
top-level directory and you must be standing in the **MIMS**
sub-directory to run these commands.

The *importGroups* script in operation is very simple.  It simply
pulls down a CSV file *GoogleGroups.csv* of all the members of all
groups under the Google Workspace account, then updates the MongoDB
*GoogleGroups* collection. If the collection does not exist it is
created.

Change to the working directory

**$> cd WING/MIMS**

By default *importGroups* does not download the Workspace groups, but
attempts to import the local file *GoogleGroups.json*.  In this
example we will force the importer to first pull all of the Workspace
groups and members.

**$> ./importGroups -D**

If successful the Workspace groups will be downloaded to the local
file *GoogleGroup.csv* and then imported into the MongoDB collection
*GoogleGroups*.

#### Out of Band Tasks ####

As a sysadmin sometimes it is necessary to preform tasks outside of
their normally scheduled times, or tasks that are not automatically
run. Out of band tasks are maintenance tasks that are performed
outside of their normal scheduling or only occasionally to keep some
database collections accurate.  Out of band tasks including: cleaning
expired accounts that didn't get cleared, synchronizing some member
eServices information with the Google Workspace account, e.g. member
type, and unit. In band tasks: user account create, suspend,
unsuspend, remove. In band tasks are normally handled as *cron*
jobs. [See: Scheduling Jobs](https://github.com/ifrguy/NHWG-MIMS/wiki/Scheduling-Jobs)

All of the above tasks are preformed by the *mims.py* command.  Under
normal circumstances the in band tasks are performed as scheduled
jobs, however, they can also be run manually when necessary.  All MIMS
applications are implemented with command line interfaces, so they can
all be run manually as needed.

In this section we will only consider the additional MIMS commands used
to synchronize some eServices member data with the Google Workspace
accounts and the sweeping of membership accounts that have expired,
but for some reason were not removed in previous account removal
operations.

As an example let's run the command to sweep the database for expired
memberships and issue a batch to clean up the Workspace account. The
*mims.py* application offers a job "SweepExpired", this job is not
generally set up to be run on any schedule.  As with other MIMS
functions we will need to be standing in the direcotory where the
command resides, in this case the MIMS directory.

**$> cd Wing/MIMS**<br/>
**$> ./mims.py SweepExpired**

The above will change the working directory to the MIMS directory and
execute the MIMS command to scan the membership database for accounts
that should be removed, create a batch job in the job queue.  You can
examime the batch file by jumping down to the "job" sub-directory.

### Files ###

These files are located in the **MIMS** sub-directory

 * *importGoogle* - Google Workspace accounts importer.
  * *importGoogle.conf* - Configuration file
 * *importGroups* - Google Workspace groups and members importer.
  * *importGroups.conf* - Configuration file.
 * *importercreds* - MongoDB credentials used by the importers.
 * *mims.py* - Member management command.
 * *mims_conf.py* - MIMS configuration file
 * *credentials.py* - MongoDB user credentials for mims.py.
 
**Security Note:** The *importcreds* and *credentials.py* files should
only be readable by the MIMS user account.

