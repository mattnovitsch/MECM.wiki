Importing Installed Server Role Configuration Baseline<BR>
Prepared for<BR>
Microsoft Employees<BR>
2/21/2020<BR>
<BR>
Prepared by<BR>
Matt Novitsch<BR>
Microsoft Premier Field Engineer<BR>
<BR>
Version 1.0<BR>
<BR>
1 Background<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1 Synopsis<BR>
Importing the Installed Server Roles Compliance Baseline to Microsoft Endpoint Configuration Manager (MECM) to track roles that are on servers in your environment.<BR>
2 Importing the Configuration Baseline into Configuration Manager<BR>
&nbsp;&nbsp;2.1	Steps required<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.Download Installed Server Roles.cab<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.Open SCCM Console<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Navigate to \Assets and Compliance\Overview\Compliance Settings\Configuration Baselines<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. Click Import Configuration Data<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. Click Add…<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. Navigate to the location of the “Installed Server Roles.cab” file you downloaded from step 1<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7.Click Open once you have found “Installed Server Roles.cab”<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8. Click Yes on the warning about “Installed Server Roles.cab” not being able to verify<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9. Click Next after you verify the Installed Server Roles.cab was added<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10. The summary will tell you that there is one configuration baseline and thirty-one configuration items<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11. Click Next to start the import process<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12. Wait for the import process to complete<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.**Please note** this may take several minutes depending on what you have going on in your current environment<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;13. Once the import is complete, verify there was no errors during the import process. Everything should be green and once again you see there is one configuration baseline and thirty-one configuration items<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;14. Click Close to complete<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15. Verify the Configuration Baseline is in the Configuration baseline section in SCCM Console<BR>
<BR> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;16. Verify the thirty-one Configuration Items are in the Configuration Baseline section in SCCM Console (List of Items to look for are in the reference section of the document.)<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17. Navigate to \Assets and Compliance\Overview\Compliance Settings\Configuration Baselines<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;18.Select Installed Server Roles<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19. Click Deploy<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20. Click Browse next to Collection section of the deployment wizard<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21. Change the User Collection to Device Collection<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22. Find and select the Collection named All Desktop and Server Clients or another collection that contains all your servers in it<BR>
<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;23. Click Ok to continue<BR>
<BR> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24. Click Ok on the Deploy Configuration Baselines Wizard<BR>
 <BR>
Please allow 7 days of running before checking the report, if you changed the simple schedule in the deployment then allow the number of days you changed the setting to.<BR>
<BR>
3 References<BR>
&nbsp;&nbsp;3.1 Configuration Baseline<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Installed Server Roles<BR>
&nbsp;&nbsp;3.2	Configuration Items<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Server for NFS<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Active Directory Certificate Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Active Directory Domain Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. Active Directory Federation Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. Active Directory Rights Management Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. Branchcache for Network Files<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7. Data Deduplication<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8. Device Health Attestation<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9. DFS Namespaces<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10. DFS Replication<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11. DHCP Server<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12. DNS Server<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;13. Fax Server<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;14. File Server<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15. File Server Resource Manager<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;16. File Server VSS Agent Service<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17. Host Guardian Service<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;18. Hyper-V<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19. iSCSI Target Server<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20. iSCSI Target Storage Provider (VDS and VSS hardware providers)<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21. Network Controller<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22. Network Policy and Access Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;23. Print and Document Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24. Remote Access<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;25. Remote Desktop Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;26. Storage Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;27. Volume Activation Service<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;28. Web Server (IIS)<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;29. Windows Deployment Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30. Windows Server Update Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;31. Work Folders<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32. SQL Server<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;33. SQL Server Agent<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34. SQL Server Reporting Services<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;35. SQL Server CEIP Service<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;36. SQL Server VSS Writer<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;37. McAfee Agent Service<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;38. McAfee RSD Sensor<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;39. McAfee DLP Endpoint Service<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;40. McAfee Firewall Core Service<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;41. Windows Defender Firewall<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;42. Windows Defender Antivirus Network Inspection Service<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;43. Windows Defender Antivirus Service<BR>

<BR>
&nbsp;&nbsp;3.3	Download Configuration Baseline<BR>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. https://github.com/mattnovitsch/MECM/blob/master/Installed%20Server%20Roles.cab


[Offline Instructions](https://github.com/mattnovitsch/MECM/blob/master/ImportingInstalledRolesCBintoMECM.docx)
