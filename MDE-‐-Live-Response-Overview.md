# Summary
I have been asked a couple of times now about how to use live response and the benefit of it. In my opinion, live response is great for getting on an endpoint collecting data or correcting situations. 

Top customer situations:
1. Need to kick off an antivirus scan(you could use the console also)
2. Need to make a configuration change on the endpoint
3. Need to remotely wipe the machine(this is assuming you don't want or don't have Intune)
4. Remove a device from MDE Management
5. Download a file from an endpoint

## Perquisites
* Live Reponse Configured
* PowerShell Scripts or knowledge to create them

## Basic settings
To access Live Response, you will need to navigate to the device, Device Inventory is a one of the locations. Click on the ellipses and click on Initiate Live Response.  
![image](https://github.com/user-attachments/assets/c1c7a6cf-a4a3-4be0-b405-c6b34fefd5a1)


You can upload PowerShell scripts to your tenant library in the top right corner.
![image](https://github.com/user-attachments/assets/7bb14921-2631-4526-bd53-31f8e81b4f2a)

For the most recent commands, please view them [here.](https://learn.microsoft.com/en-us/defender-endpoint/live-response#basic-commands)




## Situations
### Need to kick off an antivirus scan
The script for this is pretty easy: <BR>
`cd 'C:\Program Files\Windows Defender\'`  <BR>
`.\MpCmdRun.exe -scan -scantype 1` <BR>
![image](https://github.com/user-attachments/assets/94a36389-6a62-48cf-a898-5ab27f62c4ad)


I'm kicking off a quick scan, but you can do whichever you need(documentation below).
* [Configure and manage Microsoft Defender Antivirus with the mpcmdrun.exe command-line tool](https://learn.microsoft.com/en-us/defender-endpoint/command-line-arguments-microsoft-defender-antivirus)

Now that we have the script, save it and upload it to your library. <BR>
![image](https://github.com/user-attachments/assets/397852a3-f96e-41d5-b966-efe45a0a4ca3)

Validate the script was uploaded using the `library` command to list all your files.
![image](https://github.com/user-attachments/assets/2ac630df-17dd-4c6b-95da-5d0d77474415)

Upload the file to the endpoint: `putfile RunQuickScan.ps1` <BR>
![image](https://github.com/user-attachments/assets/d07238de-cde9-4f7b-9347-b15f0da285fd)

You should get this once its done.
![image](https://github.com/user-attachments/assets/fb8017f2-c1f6-4653-bacd-4ecc3acb2a21)


### Need to make a configuration change on the endpoint

### Need to remotely wipe the machine
Let's say you are not using Intune or something came up where you need to wipe a device immediately. Well we need to script that out, I found the one Microsoft had posted here: [MDM_RemoteWipe class](https://learn.microsoft.com/en-us/windows/win32/dmwmibridgeprov/mdm-remotewipe) <BR>
`$namespaceName = "root\cimv2\mdm\dmmap"` <BR>
`$className = "MDM_RemoteWipe"` <BR>
`$methodName = "doWipeMethod"` <BR>
`$session = New-CimSession` <BR>
`$params = New-Object Microsoft.Management.Infrastructure.CimMethodParametersCollection` <BR>
`$param = [Microsoft.Management.Infrastructure.CimMethodParameter]::Create("param", "", "String", "In")` <BR>
`$params.Add($param)` <BR>
`try` <BR>
`{` <BR>
`    $instance = Get-CimInstance -Namespace $namespaceName -ClassName $className -Filter "ParentID='./Vendor/MSFT' and InstanceID='RemoteWipe'"` <BR>
`    $session.InvokeMethod($namespaceName, $instance, $methodName, $params)` <BR>
`}` <BR>
`catch [Exception]` <BR>
`{` <BR>
`    write-host $_ | out-string` <BR>
`}` <BR>

![image](https://github.com/user-attachments/assets/748dbb1d-d738-4b7b-8775-438323b0b5df)

Upload the script to the Library. <BR>
![image](https://github.com/user-attachments/assets/176957e2-8538-4204-8cfb-ecc5aef41a91)

Validate the script uploaded. <BR>
![image](https://github.com/user-attachments/assets/679500bb-6786-4371-98ab-12420583c2ad)

Upload the file to the endpoint. <BR>
![image](https://github.com/user-attachments/assets/cb064454-2061-43ba-88f8-1bbc33182156)

Run the script. <BR>
![image](https://github.com/user-attachments/assets/e5eee797-c46b-4fc7-af7b-3ec7281d8854)

Once the script runs, the system will restart right away. Your Live Response will disconnect or error out shortly after.


### Remove a device from MDE Management

### Download a file from an endpoint

## References
* [Live Response - Basic commands](https://learn.microsoft.com/en-us/defender-endpoint/live-response#live-response-commands)
* [Live response command examples](https://learn.microsoft.com/en-us/defender-endpoint/live-response-command-examples)
* [Configure and manage Microsoft Defender Antivirus with the mpcmdrun.exe command-line tool](https://learn.microsoft.com/en-us/defender-endpoint/command-line-arguments-microsoft-defender-antivirus)
* [MDM_RemoteWipe class](https://learn.microsoft.com/en-us/windows/win32/dmwmibridgeprov/mdm-remotewipe)
