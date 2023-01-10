## Scheduling Jobs ##

 * [Overview](https://github.com/ifrguy/NHWG-MIMS/wiki/Scheduling-Jobs#overview)
 * [Scheduling MIMS](https://github.com/ifrguy/NHWG-MIMS/wiki/Scheduling-Jobs#scheduling-mims)
 * [Temporal Ordering](https://github.com/ifrguy/NHWG-MIMS/wiki/Scheduling-Jobs#temporal-ordering)
 * [Sample crontab](https://github.com/ifrguy/NHWG-MIMS/wiki/Scheduling-Jobs#Sample-crontab)

***

#### Overview ####

MIMS and its suite of scripts do not automatically invoke themselves.
In order for anything to happen in the MIMS world the scripts must be
invoked, this is accomplished by the system job scheduler *cron*.  Jobs
are scheduled by including job information in the *crontab*.  Once a
*crontab* is installed things will happen automatically on the
programmed schedule.

***

#### Scheduling MIMS ####

You can schedule MIMS jobs to run at your desired frequency using 
*cron*.  You will need to add each MIMS job you want to run to the
*crontab* for your MIMS user.  You can schedule each job type
individually or put all the jobs into a single script.  In either case
you will need to execute a command for each MIMS job you wish to run.
Here is an example *crontab* that call MIMS to generate jobs for new
senior members, and expired accounts. Each *crontab* job is specified
on a single line with each field separated by spaces or tabs.  The
*crontab* fields in order are:

 * minute - minutes after the hour for the schedule
 * hour - the hour for the scheduled run
 * dom - the day of the month to run on
 * month - the month to run on
 * dow - the day of the week to run on
 * command - the executable file to be invoked
 
 fields my be set to "*" to indicate "any", e.g. setting dom to "*"
 indicates every day of the month.

Here is an example of a *crontab* entry that runs the MIMS job to
create accounts for new senior members.  The result will be a batch job
file saved to the *job* queue.

```
0 0 * * 6 /home/mims/work/WING/MIMS/mims.py NewSeniors
```
<br/>
<br/>
The above cron job will run at midnight every Friday.

Proceed similarly for other MIMS functions, or you may choose to wrap
all the MIMS jobs into a single shell script file to cut down on the
number of *crontab* entries.  You can collect all the crontab entries
into a single file which may then be loaded using the command:

crontab *filename*

This will load the file as your crontab schedule.

***

#### Temporal Ordering ####

When setting up your job scheduling it is important to keep in mind
that the MongoDB database must be up-to-date prior to running any
management programs.  As an example before *mims.py* is invoked it is
necessary that membership information be up to date with the latest eServices
information, and the Google Workspace information also be
synchronized.  This is also true of other functions such as group
management.  It is therefore critical that the *crontab* entries be
ordered temporally to assure things happen in the correct order. 

#### Sample crontab ####


SHELL=/bin/bash<br/>
MAILTO=mims<br/>
PATH=/home/mims/bin:/home/mims/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin<br/>

REPORTHOME=/home/mims/work/WING/Reports<br/>
MIMSHOME=/home/mims/work/WING/MIMS<br/>
WINGHOME=/home/mims/work/WING<br/>
<br/>
0 3 * * * cd $MIMSHOME;./jobexec<br/>
0 0 * * * cd $MIMSHOME;./capwatch2.py -v<br/>
0 0 * * * cd $MIMSHOME;./importGoogle -Du<br/>
30 0 * * * cd $MIMSHOME;./getTables;./importTables -u;/bin/rm -f $HOME/downloads/WING.zip<br/>
0 6 * * 5 cd $MIMSHOME;./MIMSJobsGen<br/>
0 2 * * * echo "Importing Groups";cd $MIMSHOME;./importGroups -D<br/>
0 5 * * * echo Mailing list Gen;cd $REPORTHOME;./Mailing-List-Gen<br/>
05 5 * * 7 echo Weekly New Member Report;cd $REPORTHOME;./New-Members-Report-Gen;echo Done.<br/>
10 5 1 * * echo Monthly Expiration Reports;cd $REPORTHOME;./Expiration-Report-Gen;echo Done.<br/>
0 17 15 * * cd $CODEREDHOME;./allOPSQuals<br/>
<br/>

