### Installation and Quick Start

This is intended to give you a quick overview of the steps and pieces
needed to get MIMS installed.  For details on specific parts of the
process see [Setup and
Configuration](https://github.com/ifrguy/NHWG-MIMS/wiki/Setup-&-Configuration).

* [Installing MIMS](https://github.com/ifrguy/NHWG-MIMS/wiki/Installation#installing-mims)
* [Installing GAMADV-XTD](https://github.com/ifrguy/NHWG-MIMS/wiki/Installation#installing-gamadv-xtd)
* [MongoDB](https://github.com/ifrguy/NHWG-MIMS/wiki/Installation#installing-mongodb)

### Installing MIMS

Installing NHWG-MIMS a few basic steps.  These instructions will only
cover installion on Linux.

0. Create a Linux system, add necessary users.
   * You can use an inexpensive cloud instance like [DigitalOcean](https://digitalocean.com)
1. Download a tar or ZIP file from NHWG-MIMS from the [repository](https://github.com/ifrguy/NHWG-MIMS/releases) "Latest release"
2. On the target system unpack the tar or ZIP file.
3. Rename the directory tree to something meaningful like your wing
   * Or you can simply move the *src* sub-directory to where you want
   it and rename it to something more appropriate.
4. Install MongoDB and configure
   * Use the MongoShell to login and setup your DB
   * Add users, roles and privileges to MongoDB
   * each task requires a user with appropriate privileges
   * Seed the database with collections using the mongodb-seed.js
   script
   * After you've setup the database enable security in the monogdb
   config file usually in /etc/mongod.conf and restart mongodb.
5. Configure each of the NHWG-MIMS component scripts see [Setup and Configuration](https://github.com/ifrguy/NHWG-MIMS/wiki/Setup-&-Configuration)
6. Use the capwatch2.py script to download the CAPWATCH data.
   * you will need approval of your Commander to use the downloader
7. Process and load the CAPWATCH and Google collections
    * getTables
    * importTables -u
    * importGoogle -Du
    * importGroups *(optional only if you want to manage Google Groups)*
8. Automate tasks by creating a crontab entry for each task
   * a sample crontab is included *

If you have done everything correctly you should have a database with
a few basic collections covering all your members.  Remember this is a
rought outline.

### Installing [GAMADV-XTD](https://github.com/taers232c/GAMADV-XTD3)

Installing GAM is a complex process refer to the wiki
[GAMADV-XTD](https://github.com/taers232c/GAMADV-XTD3/wiki/How-to-Install-Advanced-GAM)
for detailed instructions. You will need to have admin privileges on your
Google WorkSpace site.

You will also need to supply a copy of your client files to wherever
you've installed MIMS, so it can run.  You may wish to consider
creating a separate WorkSpace user for the project to act as the surrogate owner.

Once GAMADV-XTD is installed on your local system you can use it to do
many tasks directly from your terminal without the necessity of
logging in to the WorkSpace admin console.

### Installing MongoDB
Installation and configuration of MongoDB is beyond the scope of this
document.  It is highly advised that you always operate MongoDB with
security enabled and setup appropriate users, roles, and privileges.
At a minimum you should setup MongoDB with two super DBA's.  One super
DBA that has root privileges over the entire Mongo instance, and a
second DBA that has management of only the particular MIMS database.
Do not give a function anymore privileges and access than absolutely
necessary.  As an example scripts in the **Reports** directory can be
granted read access to *most* collections, but not write or update.
After all it's just reporting. For detailed information visit the [MongoDB Doc's](https://docs.mongodb.com/manual/)

#### Basic MongoDB users and privileges

Admin level users are created in the "admin" database and
authenticated against that database.

admin db level users:
* dba - system level, all privileges over the entire Mongo instance
  * read/write/update any database or collection
  * add/remove databases or collections
  * add/remove/modify users, roles over all database

MIMS application level users are created in your wing database
* dba - database level, only has privileges on the database
  * read/write/update, database level only
  * add/remove databases or collections
  * add/remove/modify users, roles on the database only
* importer - database level, read/write/update
  * restrict to collections in the database
* groupmgr - database level, read only, member related collections only
* reporter - database level, read only, collections as necessary


