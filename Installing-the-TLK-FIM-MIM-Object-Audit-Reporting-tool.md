# Prerequisites

* An AD account that has admin rights to FIM/MIM. Should have DB Owner rights to ReportingDB.
* An AD install account that has SA rights to SQL. Ideally, use the same account in (1)
* An SQL Server.
* Visual Studio 2013 with Web Developer Tools installed.
* IIS 7 or 8.
* [Lithnet PowerShell](https://github.com/lithnet/resourcemanagement-powershell). 

# Procedure

1. Download the current [Installation Package](https://github.com/myFIMGithub/tlkfimmimreporting/releases). There are 3 folders in the zip file.

1. Copy the **ReportingSite** folder to any preferred place on your Server or where you have the VS 2013 and IIS installed.

1. Copy the **SQLDatabase **folder to your SQL Server. Double click the **ReportingDB** script, the script details will show in the query window. Change the file locations to the appropriate place on your server for DB and transaction log files and change the file size to what you want. You can also just create a database on your SQL Server. Call it “**ReportingDB**”.

1. Click execute to run the script and create the **ReportingDB**.

1. In the SQL Database folder, double click on the **ReportingSite** script, the script details will show in the query window. 

1. Click execute to run the script to create the tables and store procedures.

1. Give full DB rights to the account that will run the FIM PowerShell scripts and the account running the VS Studio.

1. On your FIM Service Server, install the **Lithnet PS**.

1. Copy the PowerShell Agents folder to your FIM Service Server. Open the PS scripts and change the SQL server name $SQLServer = '**tlkfimmgr**' to the name of your SQL server. It **occurs twice** in the script. Run the scripts to populate your tables. Go to the SQL server and confirm that the tables are populated. By default the script is set to pull history from 30 days and will append to the SQL tables. There will most likely be errors in the run “_**The specified object was not found**_”, the PS cannot resolve the name of an object, it may have been deleted, or it may be for system events where the target field is blank. It’s okay to let the script finish its process.

1. Go to the **ReportingSite** folder, open the webconfig file, change the server name connectionString="Data Source=**tlkfimmgr**; to the name of your SQL server.

1. In the **ReportingSite** folder, double click on the ReportingSite.sln solution file. This will open in VS 2013. Once it has opened in the Solution Explorer window on the right side, right click on the default.aspx file and select **view in browser**. That will open to the home page 