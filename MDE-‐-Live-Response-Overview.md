# Summary
I have been asked a couple of times now about how to use live response and the benefit of it. In my opinion, live response is great for getting on an endpoint collecting data or correcting situations. 

Top customer situations:
1. [Need to kick off an antivirus scan(you could use the console also)](https://github.com/mattnovitsch/M365/wiki/MDE-%E2%80%90-Live-Response-Overview#need-to-kick-off-an-antivirus-scan)
2. [Need to make a configuration change on the endpoint](https://github.com/mattnovitsch/M365/wiki/MDE-%E2%80%90-Live-Response-Overview#need-to-make-a-configuration-change-on-the-endpoint)
3. [ Need to remotely wipe the machine(this is assuming you don't want or don't have Intune)](https://github.com/mattnovitsch/M365/wiki/MDE-%E2%80%90-Live-Response-Overview#need-to-remotely-wipe-the-machine)
4. [Remove a device from MDE Management](https://github.com/mattnovitsch/M365/wiki/MDE-%E2%80%90-Live-Response-Overview#need-to-remotely-wipe-the-machine)
5. [Get a file from an endpoint](https://github.com/mattnovitsch/M365/wiki/MDE-%E2%80%90-Live-Response-Overview#get-a-file-from-an-endpoint)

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

If you wanted to scan a USB drive, you can do this: <BR>
`$USBDriveLetter = Get-WmiObject Win32_Volume -Filter "DriveType='2'"` <BR>
`cd "C:\Program Files\Windows Defender"` <BR>
`.\MpCmdRun.exe -Scan -ScanType 2 -file $USBDriveLetter.DriveLetter` <BR>
`$USBDriveLetter.DriveLetter` <BR>

![image](https://github.com/user-attachments/assets/e5d4ca62-2c1b-4425-8c07-6ea8039d22c8)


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


***

### Need to make a configuration change on the endpoint
As there can be a lot of different changes we can make to the endpoint with either PowerShell or with the commands available. We are going to stop a process, I opened Notepad as an example.
![image](https://github.com/user-attachments/assets/93ac3980-ef89-465b-88b1-2b8afabd2955)

Now lets find the process with. <BR>
`processes -name notepad.exe` <BR>
Keep track of the pid. <BR>
![image](https://github.com/user-attachments/assets/428917e7-44c0-4200-ae78-b1f2943f7f18)

Let's pretend it was something we wanted to quarantine.
`remediate process 11096`
![image](https://github.com/user-attachments/assets/7553f064-069e-497b-acee-ce472e473c2e)

Since the file is quarantined and no longer a threat I can disconnect or document anything else that I might need to do.


***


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


***

### Remove a device from MDE Management
A good example for this one is that a device was onboarded to your tenant but it was a personal device. Since its a person device you don't want to push any configurations to it so we can offboard it from Live Response (you can do it from API as well).
 
We need to download the offboarding script for Defender for Endpoints (it has a small time to live so we have to get it one every 7 days). Make sure you use the Group Policy method so it doesn't require interaction.
![image](https://github.com/user-attachments/assets/43613d82-049d-45dd-b3a6-bf86f9852e93)

Open the zip file and extract the CMD file somewhere. I'm extracting it to c:\Tools\.
![image](https://github.com/user-attachments/assets/7064474c-82d9-499d-aaec-3a10e9f44378)

Creating the PowerShell is just calling the cmd file we extracted. <BR>
![image](https://github.com/user-attachments/assets/7aede2ec-bfb8-433f-aa19-0cab902338ec)

Now you have to upload both files to the Library. <BR>
![image](https://github.com/user-attachments/assets/69bb57f3-a82b-42ca-9c3d-ea6745963d8c)

![image](https://github.com/user-attachments/assets/966fa808-54c1-46cc-b4b0-6d50f5d2f0bd)

Validate the files made it.
![image](https://github.com/user-attachments/assets/8d192850-92ce-440a-87bf-3ab662ecf288)

Upload the files to the endpoint.
![image](https://github.com/user-attachments/assets/35fd7ed0-eae6-4060-acbd-e43ecccd2bb0)


Run the PowerShell Script.
![image](https://github.com/user-attachments/assets/183bdf42-55d1-4a52-8f55-3f0d39a33aa8)

Validate offboarding was successful.
`registry 'HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Advanced Threat Protection\Status\\OnboardingState'`
![image](https://github.com/user-attachments/assets/35df166e-b313-495c-812a-c1194669d0f9)


***

### Get a file from an endpoint
Connect to the endpoint you need to grab a file from.
Then lets find the file: <BR>
`findfile test.txt`
![image](https://github.com/user-attachments/assets/cb7b184b-2e79-4530-9613-9e14bf8caba5)

Now that we have the path lets download it.
* File can't be empty as you can see from the error message.
I added some data to the file and tried again. You can see the file is available in my browser download from there.
![image](https://github.com/user-attachments/assets/d03f066d-2e2d-4294-8902-3ad59bca1ade)


***

## References
* [Live Response - Basic commands](https://learn.microsoft.com/en-us/defender-endpoint/live-response#live-response-commands)
* [Live response command examples](https://learn.microsoft.com/en-us/defender-endpoint/live-response-command-examples)
* [Configure and manage Microsoft Defender Antivirus with the mpcmdrun.exe command-line tool](https://learn.microsoft.com/en-us/defender-endpoint/command-line-arguments-microsoft-defender-antivirus)
* [MDM_RemoteWipe class](https://learn.microsoft.com/en-us/windows/win32/dmwmibridgeprov/mdm-remotewipe)
