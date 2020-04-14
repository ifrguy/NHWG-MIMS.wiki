* [File Structure & Organization](https://github.com/ifrguy/NHWG-MIMS/wiki/Setup-&-Configuration#file-structure--organization)
* [Setup](https://github.com/ifrguy/NHWG-MIMS/wiki/Setup-&-Configuration#setup)
* [Configuration](https://github.com/ifrguy/NHWG-MIMS/wiki/Setup-&-Configuration#configuration)

### File Structure & Organization
MIMS is organized around a very simple hierarchy that isolates various tasks for ease of management.  In general you should create the MIMS directories under a user account that will be used to run and manage the application, mims is a good mnemonic choice for the user account.  The recommended structure is a base directory with sub-directories for various other MIMS tasks.  You will definitely want to separate your working set from any development.
![MIMS Directories](https://github.com/ifrguy/NHWG-MIMS/blob/master/graphic/MIMS%20Dir%20structure-all.png)
**Directory Function/Content**
* **MIMS** - mims.py, import tools, job executive
* **job** - The MIMS job queue, this is where mims and other applications should save there GAM job files.
* **log** - mims.py saves log files for each MIMS job here for checking.
* **completed** - jobexec move jobs files here after each run.
* **lib** - javascript libraries used by applications
* **Groups** - Group management scripts
* **Reports** - Various and sundry report scripts, mailing lists, etc.
* **Queries** - A place to save useful MongoDB javascript queries for reuse.
* **Templates** - Email templates for new members and other automated emails

### Setup

### Configuration
