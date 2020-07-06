**Last Updated 6/15/2020**<BR>
I have made a major change in the way the collections reporting is done. Please uninstall the database and start over. The reason for this change is due to the Power BI Desktop Reporting Server version. This file is now compatible with both versions of Power BI Desktop. Please download both [MECM Administrator Dashboard.sql](https://github.com/mattnovitsch/MECM/blob/master/MECM%20Administrator%20Dashboard.sql) and [MECM Administrator Dashboard.pbit](https://github.com/mattnovitsch/MECM/blob/master/MECM%20Administrator%20Dashboard.pbit). Thank you and sorry for the extra work but it should help long term for management and updates.

New Features: <BR>
* Updated [Configuration Baseline: Installed Server Roles](https://github.com/mattnovitsch/MECM/wiki/Configuration-Baseline:-Installed-Server-Role)
The baseline now checks for the following:
1. SQL Server
2. SQL Server Agent
3. SQL Server Reporting Services
4. SQL Server CEIP Service
5. SQL Server VSS Writer
6. McAfee Agent Service
7. McAfee RSD Sensor
8. McAfee DLP Endpoint Service
9. McAfee Firewall Core Service
10. Windows Defender Firewall
11. Windows Defender Antivirus Network Inspection Service
12. Windows Defender Antivirus Service
<BR><BR>
* SHA256 and Bitlocker Conversion Status from [Configuration Baseline: Workstation Baseline](https://github.com/mattnovitsch/MECM/blob/master/Workstation%20Baseline.cab)
<BR><BR>

**Summary:**<br>
This dashboard will present the following information:
* Software Updates status via Collections
* Client Health
* Installed Server roles across your environment
* Installed MECM Server Roles in your MECM Environment
* OS Version and build numbers
* Collection dashboard (credit for this [Matt Balzan](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/MECM-collection-dashboard-report/ba-p/714828)) 
* System Security
* Bitlocker Status

This is meant to be used for MECM Administrator overview along with some details for the management.<br><br>

**Prerequisites:**
* [PowerBI Desktop x64](https://www.microsoft.com/en-us/download/details.aspx?id=58494) or [Power BI Report Server](https://powerbi.microsoft.com/en-us/report-server/)<BR>
&nbsp;&nbsp;**Please Note: [Power BI Report Server](https://docs.microsoft.com/en-us/power-bi/report-server/install-report-server) is available through two different licenses: Power BI Premium and SQL Server Enterprise Edition with Software Assurance.** <BR>
* [MECM Administrator Dashboard.sql](https://github.com/mattnovitsch/MECM/blob/master/MECM%20Administrator%20Dashboard.sql)
* [MECM Administrator Dashboard.pbit](https://github.com/mattnovitsch/MECM/blob/master/MECM%20Administrator%20Dashboard.pbit)
* MECM 1910 with Bitlocker Management turned on and deployed to workstation collections will be required for the Bitlocker page to work
* Enabled [Device Guard](https://github.com/mattnovitsch/MECM/blob/master/Device%20Guard.mof) in [Hardware Inventory](https://techcommunity.microsoft.com/t5/configuration-manager-archive/managing-windows-10-device-guard-with-configuration-manager/ba-p/273780)
* [Configuration Baseline: Installed Server Role](https://github.com/mattnovitsch/MECM/wiki/Configuration-Baseline:-Installed-Server-Role)
* [Configuration Baseline: Workstation Baseline](https://github.com/mattnovitsch/MECM/blob/master/Workstation%20Baseline.cab)

**How to install:**<br>
First thing we need to do is get the collection(s) that you are targeting with your software update groups. Open the [MECM Administrator Dashboard.sql](https://github.com/mattnovitsch/MECM/blob/master/MECM%20Administrator%20Dashboard.sql) file in SQL Server Management Studio or your preferred SQL Editor. You will need to change the FILENAME path to your desired location. Select **Edit > Find and Replace > Quick Replace**. In the **Find...** box put in CM_NOV which is my MECM lab database. In the **Replace...** box put in your MECM Database name, this should be CM_ plus your site code. Click the **Replace All** button the right of the tab(there should be 58 items replaced). Change NOV000015 to the collection(s) of your workstations. Change NOV000016 to the collection(s) of your servers. Change SMSDM003 to the collection(s) of your Windows Defender and other updates. Please note if you want to add more than one collection for your workstations add a comma between the two collections. An example of multiple collections is below.<br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Example:** <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vFCM.CollectionID in(‘NOV000015’,’NOV000029’,’NOV000190’)<br><br>

Originally, I had the query limited to just the Cumulative Updates, I have commented those out and allowed everything that is applied to the collection. If you wish to filter the dashboard to certain updates, I have left the code in place so you can uncomment them out and it will work. The lines you want to change for this are just after the comment “This is where you would add the title of the update(s) if you want them filtered”. If you chose to filter on the Cumulative updates just delete the /* and the */. If you want to filter on a list of updates, then you will need to copy the row with the like in it and paste it however many different updates you are looking to filter from. An example of multiple filters of software updates is below.<br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Example:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vui.title like ‘%Cumulative Update for Windows%’ and <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vui.title like ‘%Adobe%’ and <br><br>

Finally, you will need to run the [MECM Administrator Dashboard.sql](https://github.com/mattnovitsch/MECM/blob/master/MECM%20Administrator%20Dashboard.sql) on the CAS/Primary database server. This script creates a database called MECM_PBI_Reporting and then creates the tables and stored procedure needed to run the MECM Administrator Dashboard in Power BI so you will need admin rights to create those on the database. <br><br>
**Using the dashboard:**<br>
Once the script has ran successfully on, make sure you have [PowerBI Desktop x64](https://www.microsoft.com/en-us/download/details.aspx?id=58494) installed. Open [MECM Administrator Dashboard.pbit](https://github.com/mattnovitsch/MECM/blob/master/MECM%20Administrator%20Dashboard.pbit), the first thing that you will see is the Welcome to Power BI Desktop. Please create an account or sign in if you already have one.<BR> 

**Please note this step is not required if you are using the Power BI Reporting Server version.**

<br>

![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-WelcometoPowerBI.JPG)<br>
<br>
Once logged in a window will appear asking for your server, database, and Production MECM, these are parameters for all the queries.  The first parameter is your SQL Server of your CAS/Primary. The second parameter is your database of your CAS/Primary (Default is MECM_PBI_Reporting). The last is your MECM Production system should be CM_???.<br>
![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-MECMAdminDashboard.JPG)
<br><br> 
Once you click load, you may be prompted with the message box stating the Native Database query needs approval to run. Click run to continue, if you do not click run the data will not load in the database. It should appear no more than 12 times (one for each query).<br>
![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-NativeDBQuery.JPG) 
<br>
You should be able to see the dashboards if all the changes were made correctly. Your pages for “all patching”, “workstation patching”, “server patching”, and “other” should look something like this.<br>
![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-AllPatching.JPG)
<br><br>
Your “ClientHealth” page should look something like this.<br>
![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-Clienthealth.JPG)
<br><br>
Your “Installed Server Roles” page should look something like this.<br>
![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-InstalledServerRoles.JPG)
<br><br>
Your “Installed MECM Roles” page should look like this.<br>
![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-InstalledMECMRoles.JPG)
<br><br>
Your “OSVerions” page should look like this.<br>
![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-OSVersions.JPG)
<br><br>
Your “Collections” page should look like this.<br>
![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-Collections.JPG)
<br><br>
Your next three pages are 3 collections pages with should look like this one. First one is collections under 10 seconds, the next is between 10 and 20 seconds, and the last one is for collections running longer than 20 seconds.<br>
![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-Collectionsdetails.JPG)
<br><br>
Your "SystemSecurity" page displays the following information:<br>
* UEFI <br>
* Secure Boot <br>
* TPM <br>
* Virtualization-Based Security (VBS) <br>
* Bitlocker <br>
* Credguard Status <br>
<br>


![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-SystemSecurity.png)
<br>
Your "Bitlocker" page displays the current status of your bitlocker for workstations in your environment.<br>


![](https://github.com/mattnovitsch/MECM/blob/master/MECM-AD-Bitlocker.png)
<br>
Finally, please remember to save the file to your desired location so you don’t have to make the changes to the template every time. Open your file with the PBI extension next time and click the refresh button, you will be good to go then.
<br><br>
**How to uninstall:**<br>
Open the [MECM Administrator Dashboard.sql](https://github.com/mattnovitsch/MECM/blob/master/MECM%20Administrator%20Dashboard.sql) file in SQL Server Management Studio or your preferred SQL Editor. Go to the bottom of the file. You will see about 10 lines that are commented out. Highlight the 10 lines and execute them. Below is what the code looks like.<br>
--Uninstall MECM PBI_Reporting database<br>
/*<br>
--Sets database to single user mode so it drops all other connections<br>
USE [master]<br>
GO<br>
ALTER DATABASE [MECM_PBI_Reporting] SET SINGLE_USER WITH ROLLBACK IMMEDIATE<br>
GO<br>
<br>
--Deletes the database from SQL Server<br>
Drop database [MECM_PBI_Reporting]<br>
*/<br>

[MECM Administrator Training Video](https://youtu.be/TlT8XOfR19M) <BR> <BR>
[Offline Instructions](https://github.com/mattnovitsch/MECM/blob/master/MECMAdministratorDashboard.docx)