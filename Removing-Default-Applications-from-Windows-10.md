Below is the sample code to remove default applications on your Windows 10 devices. This PowerShell script works great for removing default applications via Microsoft Endpoint Configuration Manager, Intune, or Group Policy.<BR><BR>
#3D Builder:<BR>
Get-AppxPackage Microsoft.Microsoft3DViewer | Remove-AppxPackage<BR>
<BR>
#Alarms and Clock:<BR>
Get-AppxPackage Microsoft.WindowsAlarms | Remove-AppxPackage<BR>
<BR>
#Calculator:<BR>
#Get-AppxPackage Microsoft.WindowsCalculator | Remove-AppxPackage<BR>
<BR>
#Calendar and Mail:<BR>
Get-AppxPackage  microsoft.windowscommunicationsapps | Remove-AppxPackage<BR>
<BR>
#Camera:<BR>
Get-AppxPackage Microsoft.WindowsCamera | Remove-AppxPackage<BR>
<BR>
#Get Office:<BR>
Get-AppxPackage Microsoft.MicrosoftOfficeHub  | Remove-AppxPackage<BR>
<BR>
#Get Skype:<BR>
Get-AppxPackage Microsoft.SkypeApp | Remove-AppxPackage<BR>
<BR>
#Get Started:<BR>
Get-AppxPackage Microsoft.Getstarted | Remove-AppxPackage<BR>
<BR>
#Microsoft.GetHelp<BR>
Get-AppxPackage Microsoft.GetHelp | Remove-AppxPackage<BR>
<BR>
#Groove Music:<BR>
Get-AppxPackage Microsoft.ZuneMusic | Remove-AppxPackage<BR>
<BR>
#Maps:<BR>
Get-AppxPackage Microsoft.WindowsMaps | Remove-AppxPackage<BR>
<BR>
#Microsoft Solitaire Collection:<BR>
Get-AppxPackage Microsoft.MicrosoftSolitaireCollection | Remove-AppxPackage<BR>
<BR>
#Movies & TV:<BR>
Get-AppxPackage Microsoft.Zunevideo | Remove-AppxPackage<BR>
<BR>
#News:<BR>
Get-AppxPackage bingnews | Remove-AppxPackage<BR>
<BR>
#OneNote:<BR>
#Get-AppxPackage Microsoft.Office.OneNote | Remove-AppxPackage<BR>
<BR>
#People:<BR>
Get-AppxPackage Microsoft.People | Remove-AppxPackage<BR>
<BR>
#Phone Companion:<BR>
Get-AppxPackage Microsoft.YourPhone | Remove-AppxPackage<BR>
<BR>
#Photos:<BR>
Get-AppxPackage Microsoft.Windows.Photos | Remove-AppxPackage<BR>
<BR>
#Store:<BR>
#Get-AppxPackage Microsoft.WindowsStore | Remove-AppxPackage<BR>
<BR>
#Voice Recorder:<BR>
Get-AppxPackage Microsoft.WindowsSoundRecorder | Remove-AppxPackage<BR>
<BR>
#Weather:<BR>
Get-AppxPackage Microsoft.BingWeather | Remove-AppxPackage<BR>
<BR>
#Xbox:<BR>
Get-AppxPackage Microsoft.XboxApp | Remove-AppxPackage<BR>
<BR>
#StickyNotes:<BR>
Get-AppxPackage Microsoft.MicrosoftStickyNotes | Remove-AppxPackage<BR>
<BR>
#Wallet:<BR>
Get-AppxPackage Microsoft.Wallet | Remove-AppxPackage<BR>
<BR>
#Microsoft.MixedReality.Portal <BR>
Get-AppxPackage Microsoft.MixedReality.Portal | Remove-AppxPackage<BR>
<BR>
#Microsoft.Xbox.TCUI<BR>
Get-AppxPackage Microsoft.Xbox.TCUI | Remove-AppxPackage<BR>
<BR>                       
#Microsoft.XboxApp<BR>
Get-AppxPackage Microsoft.XboxApp | Remove-AppxPackage<BR>
<BR>
#Microsoft.XboxGameOverlay<BR>
Get-AppxPackage Microsoft.XboxGameOverlay | Remove-AppxPackage<BR>
<BR>
#Microsoft.XboxGamingOverlay<BR>
Get-AppxPackage Microsoft.XboxGamingOverlay | Remove-AppxPackage<BR>
<BR>
#Microsoft.XboxSpeechToTextOverlay<BR>
Get-AppxPackage Microsoft.XboxSpeechToTextOverlay | Remove-AppxPackage<BR>
<BR>
#Microsoft.XboxIdentityProvider<BR>
Get-AppxPackage Microsoft.XboxIdentityProvider | Remove-AppxPackage<BR>
<BR>
#Microsoft.WindowsFeedbackHub<BR>
Get-AppxPackage Microsoft.WindowsFeedbackHub | Remove-AppxPackage<BR>
<BR>
#Microsoft.MicrosoftEdge<BR>
Get-AppxPackage Microsoft.MicrosoftEdge | Remove-AppxPackage<BR>
<BR>
You can [download](https://github.com/mattnovitsch/SCCM/blob/master/RemoveDefaultApp.ps1) the source files here.