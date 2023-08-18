## MIMS User Management ##

This section give the basic overview of how MIMS manages user accounts.

[MIMS Purpose & Description](https://github.com/ifrguy/NHWG-MIMS/wiki/MIMS-User-Management#mims-purpose--description)<br/>
[Operation](https://github.com/ifrguy/NHWG-MIMS/wiki/MIMS-User-Management#operation)<br/>
[Job File Naming Convention](https://github.com/ifrguy/NHWG-MIMS/wiki/MIMS-User-Management#job-file-naming-convention)<br/>
[Job Processing](https://github.com/ifrguy/NHWG-MIMS/wiki/MIMS-User-Management#job-processing)<br/>
[Configuring mims.py](https://github.com/ifrguy/NHWG-MIMS/wiki/MIMS-User-Management#configuring-mims.py)<br/>

***
See also: [Google Workspace User Management](https://github.com/ifrguy/NHWG-MIMS/wiki/Google-Workspace-User-Management)
***

#### MIMS Purpose & Description ####

The *mims.py* Python script located in the *MIMS* directory is
responsible for all user Google Workspace account creation and
removal.  In addition to those function *mims.py* (MIMS) supports a
few maintenance functions.

In general operation *mims.py* scans the database for new CAP members,
and expired memberships.  MIMS then uses that information to create,
remove, or suspend Google Workspace accounts.  MIMS also provides a
limited set of maintenance functions to remove accounts that have
expired, but not been caught by previous scans, other functions
include synchronizing member units and member type, e.g. cadets that
become senior members.  The full list of MIMS job commands is shown
below (the job list can be optained by invoking *./mims.py* from the
command line in the MIMS subdirectory).


$> **./mims.py help**<br/>
Summary:<br/>
./mims.py  job [arg ...]<br/>
Version: v2.0.0<br/>
Available jobs:<br/>
*help* - Prints this message.<br/>
*NewMembers* - Abastract class does nothing, holds machinery for
sub-jobs<br/>
*NewSeniors* - Create wing accounts for new Senior members.<br/>
*NewCadets* - Create wing accounts for Cadet members 18 yrs or older.<br/>
*PurgeMembers* - Remove accounts of members no longer on CAP rolls,
 job placed on hold for review, creates file listing job.<br/>
*Expired* - Suspend member wing accounts of expired members.<br/>
*UnSuspend* - Reactivate wing accounts for re-upped members.<br/>
SweepExpired - Maintenance: purge expired members not already removed,
args: [lookback days].<br/>
*CheckOrgUnit* - [DEPRECATED]Compares CAPWATCH organizational unit to Google and
updates Google if different<br/>
*CheckMemberType* - [DEPRECATED]Compares CAPWATCH member type to Google and updates Google if different<br/>
*CheckGoogle* - Compares CAPWATCH to Google and updates Google (organizational unit and member type) if different

***

#### Operation ####

In day-to-day operation MIMS jobs are set up to run from the system
scheduler *cron*, meaning no operator input is required.  However,
MIMS can be operated from the command line, this
is particularly useful when running maintenance functions.  Each of
the main account management functions of MIMS: NewSeniors, NewCadets,
Expired, and PurgeMembers are scheduled to run periodically by *cron*
from the MIMS server account *crontab*.

When MIMS runs a specified job, e.g. say *NewSeniors*, it packages up
all the inputs necessary and writes a single *GAMADV* command for each
operation to a batch job file in the MIMS jobqueue directory: *job*,
to see the organization please refer to [File Structure &
Organization](https://github.com/ifrguy/NHWG-MIMS/wiki/Setup-&-Configuration#file-structure-organization). Job
files may contain multiple *GAMADV* commands.  Each command calls the
appropriate Google Workspace API to achieve the desired results.  The
job executive script *jobexec* is awakened periodically by *cron* and
executes any job files found in the queue.  The frequency of the
*jobexec* is currently daily at 03:00AM.  The frequency can be
adjusted by changing the *crontab* entry for *jobexec*.

***

#### Job File Naming Convention ####

Job file naming syntax. MIMS uses the following convention.

```<JOBTYPE><DATETIME>.job``` <br/>
```<JOBTYPE> :== NewSeniors | NewCadets | Expired | PurgeMembers | UnSuspend```<br/>
```<DATETIME> :== <YEAR><MONTH><DAY><HOUR><MINUTE>```<br/>
```<YEAR> :== YYYY```<br/>
```<MONTH> :== MM```<br/>
```<DAY> :== DD```<br/>
```<HOUR> :== HH```<br/>
```<MINUTE> :== MM```<br/>

Example: A run for new senior members on July 4th, 2022 at 3:00am
would have a file name: NewSeniors202207040300.job

**NOTE:** The job file date stamp has a resolution of a minute. As a
consequence you should not run the same job types closer
than the nearest minute temporally.

***

#### Job Processing ####
MIMS produces a single batch job file for each type of job and stores
them in the *MIMS/job* directory.  On the programmed schedule *cron*
awakens the *jobexec* program with reads the list of all the *.job*
files in the *job* directory.  *jobexec* then calls *GAMADV* in batch
mode to execute the job file and send API calls to Google Workspace.
After each job has been executed *jobexec* move the job file to the
*complete* directory.  Job files are kept in the *complete* directory
as a backup in case something should go wrong, go wrong.

***

#### Configuring mims.py ####

The *mims.py* Python script requires two configuration files:
*credentials.py* and *mims_conf.py*. The configuration files are
stored in the same directory as the *mims.py* script.

*credentials.py* - MongoDB user login credentials for *mims.py*<br/>
*mims_conf.py* - Variables that control *mims.py* operation.<br/>

The configuration file variables are well commented and should be
easily understandable.


**SECURITY NOTE:**
For *mims.py* to perform its jobs it must have read/update/write
access to various MongoDB collections.  It is also important, for
security, to limit access to the *credentials.py* file to only the
process user runing  *mims.py*.  It is therefore suggested that only
the mims user have read/write access to the file, all other system
users and groups should be excluded.
