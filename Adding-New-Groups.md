## Adding New Groups ##

 * [Overview](https://github.com/ifrguy/NHWG-MIMS/wiki/Adding-New-Groups#overview)
 * [Adding Wing Groups](https://github.com/ifrguy/NHWG-MIMS/wiki/Adding-New-Groups#adding-wing-groups)
 * [Adding Unit Groups](https://github.com/ifrguy/NHWG-MIMS/wiki/Adding-New-Groups#adding-unit-groups)
 * [Files](https://github.com/ifrguy/NHWG-MIMS/wiki/Adding-New-Groups#files)

***

### Overview ###

Beginning with MIMS 2.0 the groups management has been completely
rewritten to make adding and maintaining new Google Workspace groups
much easier.  Groups are divided into two levels.  The top level or
"wing" and subordinate level units.  In the current implementation
subordinate units must be sub-domains of the top level (wing).  Top
level group addresses must be created in the top level organization
unit domain on Google Workspace, subordinate unit group address must
be assigned to the sub-domain for each prospective unit.  Creating the
groups is handled by the Google Workspace administrator and is beyond
the scope of this document.  In operation the groups manager performs
only two functions, first it finds all members who are candidates for
membership in a particular groups, adds members not already on the
list; finally it reviews the current roster and removes those email
addresses that are not in the candidates list.  This is a simple but
effective method to maintain the groups.

Architecturally the manager consists of bash shell scripts to
encapsulate calling the MongoDB javascript code.  Below that is the
library of javascript classes that implement the group manager and
each group.  The classes are found in the *./Groups/lib* MIMS
subdirectory. Each group is implemented as a sub-class of the the top
level Group javascript class object.  The Group class contains all of
the machinery for management.  Each actual group is implemented as a
sub-class of the Group super class.  Top-level (wing) groups are in
the *lib* subdirectory. Sub classes (group classes) may if necessary
override the functions of the Group super class.

Subordinate units group classes are also sub-classes of the Group
super class and are located one level below level in the
*./Groups/lib/Unit* subdirectory, this segregation is necessary to
prevent group class name collisions.  Subordinate unit groups are
designed to manage multiple units for each group class.  This is done
on a subscription basis.  Each subordinate unit may subscribe to any
of the unit groups, so it is necessary to record which units subscribe
to management for which groups.  The unit classes assume that each
group is a sub domain of the top level parent domain.  As an example
the senior members group for a unit would be in the group named
*seniors@unit.wing.cap.gov*. Creating the actual groups in the Google
Workspace is a job for the Workspace administrator.

Adding new groups is basically a simple matter of creating the
appropriate MongoDB query *aggregation pipeline*  to select all the
possible candidate members for a group, creating a new Group sub-class
javascript file to contain the query and a few other required variables.

In both cases template files are provided to ease creating new group classes.

***

### Adding Wing Groups ###

***

### Adding Unit Groups ###


