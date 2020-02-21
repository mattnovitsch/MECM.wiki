Below is the sample code to remove default applications on your Windows 10 devices.<BR>
<BR>
#3D Builder:<BR>
Get-AppxPackage *3dbuilder* | Remove-AppxPackage<BR>
<BR>
#Alarms and Clock: <BR>
Get-AppxPackage *windowsalarms* | Remove-AppxPackage<BR>
<BR>
#Calculator: <BR>
#Get-AppxPackage *windowscalculator* | Remove-AppxPackage<BR>
<BR>
#Calendar and Mail: <BR>
Get-AppxPackage *windowscommunicationsapps* | Remove-AppxPackage<BR>
<BR>
#Camera:<BR>
Get-AppxPackage *windowscamera* | Remove-AppxPackage<BR>
<BR>
#Get Office: <BR>
Get-AppxPackage *officehub* | Remove-AppxPackage<BR>
<BR>
#Get Skype: <BR>
Get-AppxPackage *skypeapp* | Remove-AppxPackage<BR>
<BR>
#Get Started:<BR>
Get-AppxPackage *getstarted* | Remove-AppxPackage<BR>
<BR>
#Groove Music: <BR>
Get-AppxPackage *zunemusic* | Remove-AppxPackage<BR>
<BR>
#Maps:<BR>
Get-AppxPackage *windowsmaps* | Remove-AppxPackage<BR>
<BR>
#Microsoft Solitaire Collection:<BR>
Get-AppxPackage *solitairecollection* | Remove-AppxPackage<BR>
<BR>
#Money:<BR>
Get-AppxPackage *bingfinance* | Remove-AppxPackage<BR>
<BR>
#Movies & TV: <BR>
Get-AppxPackage *zunevideo* | Remove-AppxPackage<BR>
<BR>
#News:<BR>
Get-AppxPackage *bingnews* | Remove-AppxPackage<BR>
<BR>
#OneNote: <BR>
#Get-AppxPackage *onenote* | Remove-AppxPackage<BR>
<BR>
#People: <BR>
Get-AppxPackage *people* | Remove-AppxPackage<BR>
<BR>
#Phone Companion: <BR>
Get-AppxPackage *windowsphone* | Remove-AppxPackage<BR>
<BR>
#Photos:<BR>
Get-AppxPackage *photos* | Remove-AppxPackage<BR>
<BR>
#Store:<BR>
#Get-AppxPackage *windowsstore* | Remove-AppxPackage<BR>
<BR>
#Sports:<BR>
Get-AppxPackage *bingsports* | Remove-AppxPackage<BR>
<BR>
#Voice Recorder:<BR>
Get-AppxPackage *soundrecorder* | Remove-AppxPackage<BR>
<BR>
#Weather:<BR>
Get-AppxPackage *bingweather* | Remove-AppxPackage<BR>
<BR>
#Xbox:<BR>
#Get-AppxPackage *xboxapp* | Remove-AppxPackage<BR>
<BR>
#StickyNotes:<BR>
Get-AppxPackage *Microsoft.MicrosoftStickyNotes* | Remove-AppxPackage<BR>
<BR>
#Wallet:<BR>
Get-AppxPackage *Microsoft.Wallet* | Remove-AppxPackage<BR>

You can [download](https://github.com/mattnovitsch/SCCM/blob/master/RemoveDefaultApp.ps1) the source files here.