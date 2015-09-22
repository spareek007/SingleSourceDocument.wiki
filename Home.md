All different user action are documented in the form of use cases.
## 2.1	Use Case: Scheduled import
### 2.1.1	Description
All the imports will be scheduled and run daily. An import program will be scheduled using windows scheduler with everyday frequency.
It will select all the imports and will run them one by one looking for files in their corresponding file location. If any files found it will create a log entry and import the file move it to processed directory and import next.
Types of import:
•	Append
•	Truncate and Append
### 2.1.2	UI
No action will be required from UI.
User can view the imports on the log screen.
Log screen shows below fields:
Corresponding table name on top
Actual file name, status, counts, uploaded by, Run date Truncated or not.
### 2.1.3	Validation
While importing a file, validate it after determining type of import (and updating previous entries if type is Truncate and Append) with all the log entries where TruncatedBy is null and prevent duplicate import.
### 2.1.4	Database design
Store file location in ImportExportSchedule. ImportLocation field.
Store type of import in ImportExportSchedule.IsAppend field.
Store table name in ImportExportSchedule.TableName field
Create a record in ImportExportLog table for each file import.
If Type of import is Truncate and Append: update TruncatedBy and TruncatedOn fields where they are null for current importExportSchedule Type.
Add a column in all tables and populate it with current value of ImportExportLog .ImportExportLogId 
### 2.1.5	Linked Use Case
None 
## 2.2	Use Case: User triggers an import 
### 2.2.1	Description
Import application will pick the files from its ImportLocation location and import it. Restricted by Access control 
Repeat process of Requirement 1 for single import.
### 2.2.2	UI
User will click on Import button. Which will trigger the process. (Should it be async?)
Import button will be restricted by Access control 
User can view the imports on the log screen
### 2.2.3	Validation
None 
### 2.2.4	Database design
None 
2.2.5	Linked Use Case

## 2.3	Use Case: User truncates a table:
### 2.3.1	Description
Truncate the table when user clicks on truncate button. Restricted by Access control 
### 2.3.2	UI:
User clicks on truncate button. This action trigger truncation of table corresponding to the import.  (Should it be async?)
Truncate button is restricted by access control.
### 2.3.3	Validation
While importing a file, validate it after determining type of import (and updating previous entries if type is Truncate and Append) with all the log entries where TruncatedBy is null and prevent duplicate import.
### 2.3.4	Database design
Truncate table associated with current import Type.
Update TruncatedBy and TruncatedOn fields where they are null for current import Type.
### 2.3.5	Linked Use Case
None 
## 2.4	Use Case: User views log
### 2.4.1	Description
Show log of imported files: Grouped by ImportTruncateId. Order by ImportTruncateId desc, logId desc
Show currently present files in a popup. 
### 2.4.2	UI
User clicks on log button. Render log page with all the log entries with status. Table name is also shown on top.
Paging is enable as no. of log entries will grow with time.
User clicks on button to show current set of files from which data is present in the table. It brings a popup with all the files currently present in table.
### 2.4.3	Validation
None 
### 2.4.4	Database design
Get all the log entries corresponding to selected import type order by log id desc.
To show current set of files, get all the log entries for selected import type where truncated by field is null.
Add an index on TruncateBy filed.
### 2.4.5	Linked Use Case
None 