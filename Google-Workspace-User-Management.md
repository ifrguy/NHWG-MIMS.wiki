***
## Google Workspace User Management ##

 * [Overview](https://github.com/ifrguy/NHWG-MIMS/wiki/Google-Workspace-User-Management#overview)
 * [Getting and Importing User Data](https://github.com/ifrguy/NHWG-MIMS/wiki/Google-Workspace-User-Management#getting-importing-user-data)
 * [Managing Users With MIMS](https://github.com/ifrguy/NHWG-MIMS/wiki/Google-Workspace-User-Management#managing-users-with-mims)
 * [Files](https://github.com/ifrguy/NHWG-MIMS/wiki/Google-Workspace-User-Management#files)

***

#### Overview  ####

MIMS primary function is to manage user accounts on the Google
Workspace platform.  MIMS is responsible for creating, suspending, and
purging Workspace accounts.  MIMS, through *mims.py* examines the
database looking for new members and members whose memberships have
expired.  MIMS then issues *GAMADV-XTD3* commands to call the Google
Directory API as appropriate to add new user, suspend user and remove
user accounts.  For each command MIMS prepares a *.job* file which is
saved to the job queue in the *MIMS/job* subdirectory. These jobs are
picked up and executed later by the *jobexec* script. *jobexec* is a
regularly scheduled CRON job.  In adddition MIMS contains a few
ancillary function to allow the administrator to synchronize member
type, and unit.  In order to perfrom its functions MIMS requires the
member data, as pulled from eServices, and all the current Google
Workspace user account data.

***

#### Getting and Importing User Data ####

Importing Workspace data is a three step process that involves pulling all
user Workspace accounts, filtering, and finally importing into the
MongoDB database. The script *importGoogle* is responsible for pulling
Workspace data, filtering, and sending it to the database.  Handling
eServices data was covered in [eServices Import](https://github.com/ifrguy/NHWG-MIMS/wiki/eServices-Import).
The *importGoogle* script uses *GAMADV-XTD3* to pull all customer user account
from Workspace in **JSON** *(JavaScript Object Notation)* form.  It then
does some minor edits to get dates into ISO date form for MongoDB.

***

#### Managing Users With MIMS ####

MIMS *mims.py* is essentially a completely automatic process.  MIMS
can be scheduled to run its various functions via CRON on any desired
frequency. In operation MIMS takes a single command as an argument and
runs that function.  Normally you would place these commands into your
*crontab* to be run on some schedule.  However, you can run *mims.py*
from the command line if desired for out of cycle situations.

MIMS provides the following commands for user management:

 * NewSeniors - Create accounts for new senior members.
 * NewCadets - Create accounts for new cadets members. **Note: the
   default minimum age is configurable in mims_conf.py**.
 * Expired - Suspend accounts of expired memberships.
 * PurgeMembers - Delete suspended accounts after the end of the grace period.
 * UnSuspend - Reactivate accounts if membership is renewed before
   being purged.

In addition MIMS provides a few minor commands to synchronize some user
information.

 * SweepExpired - Maintenance: purge expired members not already removed, args: [lookback days].
 * CheckOrgUnit - Compares CAPWATCH organizational unit to Google and updates Google if different
 * CheckMemberType - Compares CAPWATCH member type to Google and updates Google if different

You can run MIMS from the command line, from the *MIMS*
subdirectory. Example: print the help information.

MIMS> **./mims.py help**<br/>
Summary:<br/>
./mims.py  job [arg ...]<br/>
Version: v2.0.0<br/>
Available jobs:<br/>
help - Prints this message.<br/>
NewMembers - Abastract class does nothing, holds machinery for sub-jobs<br/>
NewSeniors - Create wing accounts for new Senior members.<br/>
NewCadets - Create wing accounts for Cadet members 18 yrs or older.<br/>
PurgeMembers - Remove accounts of members no longer on CAP rolls,
 job placed on hold for review, creates file listing job.<br/>
Expired - Suspend member wing accounts of expired members.<br/>
UnSuspend - Reactivate wing accounts for re-upped members.<br/>
SweepExpired - Maintenance: purge expired members not already removed, args: [lookback days].<br/>
CheckOrgUnit - Compares CAPWATCH organizational unit to Google and updates Google if different<br/>
CheckMemberType - Compares CAPWATCH member type to Google and updates Google if different<br/>

***

#### Files ####

Files are located in the **MIMS** subdirectory

 **Security note:** MIMS credential access should be limited to the user
 running MIMS.

 * **importGoogle** - pull Google users, filter and import
 * **mims.py** - Python code to create, suspend, purge accounts.
 * **mims_conf.py** - MIMS configuration file.
 * **mims_creds.py** - MIMS MongoDB access credentials.<br/>

