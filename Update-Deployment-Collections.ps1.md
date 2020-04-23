## What the hell does it do?!:
This script was created for updating patch collection groups when they are managed by other departments and change regularly.  This script can run in an additive by updating collections with new device assignments, or it can clear the collections and ensure only the devices in the list are included.

This script also validates the results to identify any devices that did not end up in the collection.  (It doesn't tell you why they didn't.)

## Required files:
* **_CollectionList.csv** - This is the list of collections the script is allowed to use.  It servers as a validation for the collection assginments int he device assignment csv, it also serves as the list that will clear out the collections if that option is enabled.
_Required Column: "CollectionName"_
* **_DeviceCollectionAssignmentList.csv** - This is the collection assigns the device to a collection.  There is nothing stopping you from using this script to put a device in multiple collections.

_NOTES:_
* _Please refrain from using commas in your collection names.  It causes the script to explode in unnecessary ways._
* _The default location for the logs is on your desktop in a folder called "SCCM"_

## Log files:
There are two log files that this script can output
1. **CollectionUpdate %DateTimeString%.log** - is the standard output and is created every time the script runs
1. **CollectionUpdateDebug.log** is the debug log and is continually updated if the script debug flag is set to true.  

_**NOTE:**_
* _The script will only create one of the two logs._
* _The default location for the logs is on your desktop in a folder called "SCCM"_


## Options 
*  `$CollectionList_CSV_Path` contains the path to the .csv file that contains the list of collections that will be manipulated by this script.
* * Columns: CollectionName
    * relationship list between devices and collections
    * This also serves as a check to ensure devices can only be added specific collections
    * If this is invalid you will be prompted for the file location

* `$CMRootCollection`
    * Used to limit the device query string.
    * This can speed up the script in large environments
    * This can be important if running as a user that is limited in what collections they have access to
    * If you don't have access to this or it does not exist, it will fail

* `$DeviceCollectionAssignmentList_CSV_Path ` - where to find the file `_DeviceCollectionAssignmentList.csv`
    * Columns: CollectionName,DeviceName
    * If this is invalid you will be prompted for the file location

* `$OutputFilePath` - Path the output log is stored

* `$ScriptDebug` - Put the script into debug mode (I added this way too late)

* `$ClearCollections` if set to true, all the collections listed in the `_CollectionList.csv` file will be emptied of direct adds at the beginning of the script run
    * Clear the listed collections before adding the devices?  true or false

* `$ValidationWaitTimer` - The wait timeout value; This as a mostly arbitrary number, make it bigger to increase wait times if your environment is large or slow  
