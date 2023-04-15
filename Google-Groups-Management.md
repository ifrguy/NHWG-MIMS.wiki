***
## Google Groups Management ##

  * [Overview](https://github.com/ifrguy/NHWG-MIMS/wiki/Google-Groups-Management#overview)
  * [Requirements](https://github.com/ifrguy/NHWG-MIMS/wiki/Google-Groups-Management#requirements)
  * [Wing (Top-level) Groups](https://github.com/ifrguy/NHWG-MIMS/wiki/Google-Groups-Management#wing-groups)
  * [Unit Groups](https://github.com/ifrguy/NHWG-MIMS/wiki/Google-Groups-Management#unit-groups)
  * [Files](https://github.com/ifrguy/NHWG-MIMS/wiki/Google-Groups-Management#files)
  
***
See also: [Adding New Groups](https://github.com/ifrguy/NHWG-MIMS/wiki/Adding-New-Groups)
***

#### Overview ####

This part of the MIMS suite is designed to handle the automatic maintenance
of various Google Workspace groups *(aka mailing lists)*.  MIMS
currently is setup for a top-level (wing) and a next lower-level
(units).  Additional groups can be easily added to the structure as
needed with modest effort. Group management is designed as a hierarchy
of MongoDB JavaScript classes rooted in the Group base class.  All of
the basic machinery for adding and removing group members is contained
in the Group class.  Each child supplies the MonogDB selection query
(aggregation pipeline) and if necessary overrides the functions of the
Group class, this is a rare occurance.

***

#### Requirements ####

All of the groups to be managed must be within the domain, or
sub-domains of the Google Workspace account.  Unit groups are required
to be sub-domains under the top level domain.  As an example of the
Google Workspace account is controlling the "mywing.cap.gov" domain
then any unit groups must be sub-domains of that domain, example:
"myunit.mywing.cap.gov".  Google API calls cannot be made outside of
the Workspace account domain.

***

#### Wing (Top-level) Groups ####

All wing (top-level) groups are managed by a small set of MongoDB
JavaScript classes.  Each class manages a single group, e.g. Pilots by
encapsulating a MongoDB query that produces a stream of acceptable
group members.  Each top-level (wing) group is represented by a class:
Pilots, Aircrew, etc.  In operation a bash shell script is invoked to
process each group and write a MIMS job to job queue for that group.
There are two helper shell scripts that are responsible for creating
the jobs: *2updateGroup* and *2doAllGroups*. The *2updateGroup* calls
the class that updates a single specified group, e.g. Aircrew. The
*2doAllGroups* scans the library *./lib* for all the subclasses of
*Group* and invokes each one serially, thus update all the known
top-level groups.  The updates may be scheduled to run at any
frequency by run *2doAllGroup* as *cron* job.

***

#### Unit Groups ####

Similarlly to the top-level (wing) groups sub-unit groups for Seniors,
Cadets and Parents are also managed in the same way.  The difference
si that the unit groups are handled as subscriptions for each
individual unit. That is each unit may subscribe to having any
combination of groups managed.  The MongoDB JavaScript files that
encapusulate the unit groups are contained in the libary *./lib*
sub-directory *./lib/Units* where their classes reside.  As with the
top-level groups there are convenience shell scripts to load and
execute the group management update functions. The shell scripts
*2doAllUnitGroups* and *2updateUnitGroup* are responsible for invoking
the updates.  The script *2updateUnitGroup* updates all of the unit
groups for the specfied group, e.g. Seniors.  The script takes the
given group class, examines the subscriptions for that group class and
creates jobs to update the group for each subscriber unit. The script
*2doAllUnitGroups* looks into the *./lib/Units* directory for the
group classes that are to be managed and then calls *2updateUnitGroup*
with each group class, *2updateUnitGroup*  then examines the
subscription list for the specfied group class and creates update jobs
for each subscribing unit.

***

#### Files ####

The scripts and files for groups are in the *./Group* subdirectory of
the main.

 * *./Group* - Group manager top-level
 * *2doAllGroups* - Calls *2updateGroup* to manage each top-level
   group.
 * *2updateGroup* - Updates a single top-level group.
 * *2doAllUnitGroups* - Calls *2updateUnitGroup* to update particular
   class of unit level groups.
 * *2updateUnitGroup* - Creates jobs to update a group class for all
   subscribing units.
 * *./Group/lib* - Location of the top-level group Javascript programs.
 * *./Group/lib/Units* - Location of unit Javascript programs groups.
