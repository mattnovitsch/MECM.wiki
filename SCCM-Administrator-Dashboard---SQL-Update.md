If you installed the [SCCM Administrator Dashboard](https://github.com/mattnovitsch/SCCM/wiki/SCCM-Administrator-Dashboard) prior to 6/8/2020 please follow the steps below to update a stored procedure. This will update the Installed Server Roles naming conventions with the new CAB file deployed on 6/8/2020 and going forward. Below is the script needed to run the update.<BR>
<BR>
1. Download [UpdateStoredProcedure.sql](https://github.com/mattnovitsch/SCCM/blob/master/UpdateStoredProcedure.sql)<BR>
2. Copy UpdateStoredProcedure.sql to the SCCM SQL Server.<BR>
3. Open SQL Server Management Studio(SSMS)<BR>
4. Connect to the the SCCM SQL Server<BR>
5. Open the UpdateStoredProcedure.sql<BR>
6. Click Execute<BR>
<BR>
USE [SCCM_PBI_Reporting]<BR>
GO<BR>
/****** Object:  StoredProcedure [dbo].[usp_installedserverroles]    Script Date: 6/8/2020 4:57:12 PM ******/<BR>
SET ANSI_NULLS ON<BR>
GO<BR>
SET QUOTED_IDENTIFIER ON<BR>
GO<BR>
<BR>
<BR>
ALTER PROCEDURE [dbo].[usp_installedserverroles]<BR>
AS<BR>
BEGIN<BR>
truncate table [SCCM_PBI_Reporting].dbo.ust_installedserverroles<BR>
<BR>
Insert into [SCCM_PBI_Reporting].dbo.ust_installedserverroles<BR>
select<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Netbios_Name0,<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REPLACE(ConfigurationItemName, 'Installed Server Roles - ', '')<BR>
from [CM_NOV].dbo.v_CIComplianceStatusDetail a<BR>
where ConfigurationItemName in(<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;select distinct displayname<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;from [CM_NOV].dbo.v_LocalizedCIProperties<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;where displayname like 'Installed Server Roles - %' and DisplayName not in('Installed Server Roles - File Server', 'Installed Server Roles - Storage Services'))<BR>
order by Netbios_Name0<BR>
<BR>
Select * from [SCCM_PBI_Reporting].dbo.ust_installedserverroles<BR>
<BR>
SET NOCOUNT ON;<BR>
END<BR>
