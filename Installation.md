* [Installing MIMS](https://github.com/ifrguy/NHWG-MIMS/wiki/Installation#installing-mims)
* [MongoDB](https://github.com/ifrguy/NHWG-MIMS/wiki/Installation#mongodb)

### Installing MIMS

Installing NHWG-MIMS a few basic steps.  These instructions will only
cover installion on Linux.

0. Create a Linux system, add necessary users.
   * You can use an inexpensive cloud instance like [DigitalOcean](https::/digitalocean.com)
1. Download a ZIP file of NHWG-MIMS from the [repository](https://github/ifrguy/NHWG-MIMS)
   * Click on the "Clone or download" button
2. On the target system unpack the ZIP file
3. Rename the directory tree to something meaningful
   * Or you can simply move the *src* sub-directory to where you want it
4. Install MongoDB and configure
   * Add users, roles and privileges to MongoDB
   * each task requires a user with appropriate privileges
5. Seed the database with collections using the mongoseed.js script
6. Configure each of the NHWG-MIMS component scripts
7. Use the capwatch2.py script to download the CAPWATCH data.
8. Process and load the CAPWATCH and Google collections
    * getTables
    * importTables -u
    * importGoogle -Du
    * importGroups *(optional only if you want to manage Google Groups)*
9. Automate tasks by creating a crontab entry for each task

If you have done everything correctly you should have a database with
a few basic collections covering all your members.

### MongoDB
Installation and configuration of MongoDB is beyond the scope of this
document.  It is highly advised that you always operate MongoDB with
security enabled and setup appropriate users, roles, and privileges.
At a minimum you should setup MongoDB with two super DBA's.  One super
DBA that has root privileges over the entire Mongo instance, and a
second DBA that has management of only the particular MIMS database.
Do not give a function anymore privileges and access than absolutely
necessary.  As an example scripts in the **Reports** directory can be
granted read access to *most* collections, but not write or update.
After all it's just reporting.

#### Basic MongoDB users and privileges

* dba - system level, all privileges over the entire Mongo instance
  * read/write/update any database or collection
  * add/remove databases or collections
  * add/remove/modify users, roles over all database
* dba - database level, only has privileges on the database
  * read/write/update, database level only
  * add/remove databases or collections
  * add/remove/modify users, roles on the database only
* importer - database level, read/write/update
  * restrict to collections in the database
* groupmgr - database level, read only, member related collections only
* reporter - database level, read only, collections as necessary


