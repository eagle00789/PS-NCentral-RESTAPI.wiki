The Example below, will connect to N-Central, fetch a list of all devices using a specified filter, fetch data from the Device Asset and assembles it into a new array ready to be exported to Excel using the ImportExcel Powershell Module

```PowerShell
import-module -Name PS-NCentral-RESTAPI
Import-Module -Name ImportExcel
connect-Ncentral -JwtToken eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJTb2xhcndpbmRzIE1TUCBOLWNlbnRyYWwiLCJ1c2VyaWQiOjg4Nzc2ODU1OSwiaWF0IjoxNjkxNDgyODgxfQ.dK8lt88Dec75oJfjPZmzs7rlm1OCFyZ-NGRTalpMCwc -BaseUrl monitoring.detron.nl
$Devices = Get-NCentralDevices -OrgUnitID 375 -FilterID 205070758 -All
$DeviceArray = @()
ForEach ($Device in $Devices) {
    Write-Progress -Activity "Fetching device $($Devices.IndexOf($Device)) of $($Devices.Count)" -PercentComplete ($Devices.IndexOf($Device)/$($Devices.Count)*100)
    if (($Device.longName -match "Primair") -or ($Device.longName -match "Secundair")) {
        Continue
    }
    $DeviceAsset = Get-NcentralDeviceAssets -DeviceID $Device.deviceId
    $DeviceData = New-Object PSObject
    $DeviceData | Add-Member -type NoteProperty -Name 'Site' -Value $Device.siteName
    $DeviceData | Add-Member -type NoteProperty -Name 'Device Class' -Value $Device.deviceClass
    $DeviceData | Add-Member -type NoteProperty -Name 'Device' -Value $Device.longName
    $DeviceData | Add-Member -type NoteProperty -Name 'Network Address' -Value $Device.uri
    $DeviceData | Add-Member -type NoteProperty -Name 'Make/Model' -Value $DeviceAsset.computersystem.model
    $DeviceData | Add-Member -type NoteProperty -Name 'Serial Number' -Value $DeviceAsset.computersystem.serialnumber
    $DeviceData | Add-Member -type NoteProperty -Name 'OS and Service Pack' -value $DeviceAsset.os.reportedos
    $DeviceArray += $DeviceData
}
Export-Excel -Path "C:\temp\HW_Inventory.xlsx" -InputObject $DeviceArray -AutoSize -FreezeTopRow -AutoFilter -NoNumberConversion * -TableStyle Medium10
```