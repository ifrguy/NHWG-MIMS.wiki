### Overview
![MIMS Workflow](https://github.com/ifrguy/NHWG-MIMS/raw/master/graphic/MIMS%20Work%20Flow.png)

### Architecture
MIMS, as seen in the "MIMS Workflow" diagram,
consists of a single central database and a constellation of support
programs/scripts.  MIMS pulls information from two sources: eSerives
and your Google Workspace. MIMS is intended to run as a batch
operation with various functions (jobs) scheduled and run via cron.
In operation MIMS support functions pull membership information from
eServices in the form of table dumps and from Google Workspace as JSON
object files.  Three scripts preform import from eServices:
*capwatch2*.py, *getTables* and *importTables*.  JSON object files are
imported from Google with: importGoogle and importGroups.  The
eServices tables are modeled as simple flat collections, Workspace
JSON objects are modeled directly.  _The short of it is that you can
model RDBMS tables as MongoDB document collections, you can't model
JavaScipt documents as tables, well without significant difficulty._
During import various clean-up operations are performed prior to
import in order to make the data more useful.

Once data has been imported it can be queried and used by other jobs.
MIMS is the primary tool for managing user accounts, it can create,
suspend or remove user accounts depending on member status.  Other
ancillary tasks such as group management are also possible.  In
addition MIMS has some reports and Workspace group management.

In operation MIMS emits a series of GAM commands which are then run later as a batch job.  GAM provides the glue to the Google Workspace API. Using GAM provides an additional advantage for Workspace administrators in that you can run GAM commands directly from the command line to perform one-off tasks.

### Requirements

* Linux - a single CPU cloud instance with 25Gb disk storage is adequate.
  - Highly recommended [Digital Ocean](https://digitialocean.com)
* [MongoDB](https://www.mongodb.com/download-center/community) version 4.2>
* Python 3 + pymongo, requests modules _(usually comes installed on most distro's)_
* [GAMADV-XDT](https://github.com/taers232c/GAMADV-XTD) This provides the Google API interface.
* [Date-fns](https://date-fns.org/docs/Getting-Started) - javascript date calculation library
* Google Workspace Admin - you will need to be a Workspace admin on Google to deploy GAM and MIMS.

#### Optional tools:

* A MongoDB IDE is a very useful tool for quick queries and quick turnaround jobs.
  - My preferred Mongo IDE is [Studio 3t](https://studio3t.com/)
  - Compass is available with the MongoDB installer. Meh.

**NOTE:**
The general requirements for a Windows environment are the same with the exception of Linux.

