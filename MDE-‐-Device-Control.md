# Summary
This article is going to go over Device Control for USB and Printer blocking using Intune and local policy

## Default Enforcement setting
By default, Microsoft Allows doesn't deny any Device Control features. You can create Block all Policy in Intune but then you would have to add exclusions to that same policy. To me, the easier way would be setting the default deny on the device and then just creating a policy that allows. You can set the default deny for an Intune managed device by configurating from the settings catalog.

1. Navigate to Devices > Windows > Configuration
2. Create a new Windows 10 and later policy with a profile type as settings catalog
3. Give the policy a name, for example "Default Enforcement"
![image](https://github.com/user-attachments/assets/1e94e50f-fce3-46a3-acda-2e44eb9b22ac)

4. Click on Add settings then search for "Default Enforcement". Once the search is done, check the "Default Enforcement" and on the left side select the radio button to turn the policy to Default Deny Enforcement.
![image](https://github.com/user-attachments/assets/e98853f5-504e-4102-98d3-b9ecc641282c)

5. Add any scope tags, assign to a test group, and create the policy.

To verify the policy has applied to the machine, you can try to plug in a USB drive and it should be blocked. You can also check the registry entry.
![image](https://github.com/user-attachments/assets/719529f7-9986-4289-b41d-580087b603b3)


After you select a drive, you will see the device is not accessible. 

![image](https://github.com/user-attachments/assets/66de3ab2-9545-4a1a-a15b-c2e587f934aa)

The other piece that should be blocked is printing. If you try to print either to network, USB, or network printer the print job should be "sent" to the printer but Device Control will block the job from going to the printer. If you print to PDF, the file will be created but has a 0KB file size and if you open the file it will show an error.

![image](https://github.com/user-attachments/assets/b146273f-7f54-41b0-8183-10aea0e45825)



Registry Key: Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender\Policy Manager
![image](https://github.com/user-attachments/assets/73539933-f601-47e0-84df-7878bcf56f46)

## Allow policies for bulk items
There are several Primary Ids that can be used for the policies. These settings will allow bulk items like Cd/DVD Roms, Phones connected and mounted to the system, printersm etc. Below is the list of Primary Ids:

* RemovableMediaDevices
* CdRomDevices
* WpdDevices
* PrinterDevices

To create a policy with these we would first need to create the Reusable setting in Intune.
1. Navigate to Endpoint Security > Attack Surface Reduction > Reusable Settings

![image](https://github.com/user-attachments/assets/947bcb4c-1b2c-475e-91ff-deb10d109cd3)

2. Click Add then give you setting a name
3. Click Add under configuration settings then select Printer or Removable Storage.

![image](https://github.com/user-attachments/assets/3a7593eb-2fd8-476e-b543-dc5aee791bd9)

4. Click Configure settings and scroll down to PrimaryID. In this example, we will be allowing WpdDevices. Type in WpdDevices under PrimaryID and Name(name is not required to be this way but it helps to keep it simple).

![image](https://github.com/user-attachments/assets/41687f11-db18-4c5d-a9f5-09da13d917f0)


5. Navigate back to Endpoint Security > Attack Surface Reduction > Policies, click Create policy. Select Windows as the platform and Profile Device Control.

![image](https://github.com/user-attachments/assets/c7f45867-5420-4458-a9a5-ac3edb7f50f7)

6. Provide the policy with a name, I would suggest something easy to remember what it does at a glance like "WpdDevices allowed" or "Allow Phones".
7. Under Configuration Settings, scroll down to Device Control and click Add then click on Configure Instance.

![image](https://github.com/user-attachments/assets/0cd2f697-f4e3-4b26-80bc-6b9c4ce24732)

7. With the Default deny in place we want to add an Allow type. Under the Access mask, you have options to limit what the user can do further. For this example, we will just allow read access. Save it at the bottom to complete this step.

![image](https://github.com/user-attachments/assets/5b0de058-ab4e-488a-8d28-d4de2462580e)


8. Click on "+ Set reusable Settings" under Include ID. Click Add next to WpdDevices(or the name of the reusable setting you used in step 4. Don't forget to save this, you might have to scroll down a bit to see the same button.

![image](https://github.com/user-attachments/assets/95abaf7c-d602-495d-aeb3-7a5fc0b2e5f4)

9. Now give the setting a name, again I would keep it simple to easily identify later or for a colleague. For this example, I will be using just WpdDevices.

![image](https://github.com/user-attachments/assets/786d42a3-e8ea-45b8-ba48-616820654545)


10. Click next and apply any scope tags you have defined. For assignments, I would HIGHLY encourage you to test this on a small test group, so you are not breaking production.
11. Review and create the policy. It should look something like this.

![image](https://github.com/user-attachments/assets/20ad99a5-d50c-4435-a41d-9b62213b73ca)

Testing and validation

Before
![image](https://github.com/user-attachments/assets/ddd98aa6-f78d-47a0-a7e9-445d91a42d8e)


After
![image](https://github.com/user-attachments/assets/e671dd18-a014-40dc-bb1a-9eafe1f275de)

## Allowing specific USB devices

### Gathering data
From what I have experience with customers and the third-party products they use there are two main ways to allow very specific devices. First one is by the device serial number and the second one is by deviceinstanceid. Both have some challenges so you might have to use both or switch between them depending on the peripheral you are plugging in. For example, I have USB stick that I got from a vendor conference, but I can't use serial number as its not in the correct format. 

We can check the serial numbers a couple different ways. I prefer PowerShell. Using the cmdlet below you can pull serial numbers for disks connected to your system.

`get-disk`

Disk 0 is my hard drive but disk 1 is the usb stick. You can see the serial number looks odd, to short to be something useful.
![image](https://github.com/user-attachments/assets/6d76e984-3954-4d1c-9ac3-b2d037ad6763)

If you see the serial number looks funny to you like 4-5 characters long, then you probably want to switch to DeviceInstancePath. Open Device manager and find Universal Serial Bus Controllers. You will see a device in the list called USB Mass Storage Device, that will be your USB stick. Please note if you have more than one plugged in to grab the correct one. Right click on that device and select properties. Select the Details tab and find the Device Instance Path Property. The value there is what we can use also.

![image](https://github.com/user-attachments/assets/f42a584a-d012-4974-82af-2cd025d3da72)

There is one more option you can use. If you don't have access to the device and have Defender for Endpoint deployed in at least a passive mode state, then you can run a KQL to get the data. Navigate to [Defender XDR](https://security.microsoft.com) then Hunting and Advanced Hunting.

`DeviceEvents
| where ActionType == "PnpDeviceBlocked" or ActionType == "PnpDeviceAllowed"
| extend parsed=parse_json(AdditionalFields)
| extend MediaClassGuid = tostring(parsed.ClassGuid)
| extend MediaInstanceId = tostring(parsed.DeviceInstanceId)
| extend MediaDeviceId = tostring(parsed.MatchingDeviceId)
| where DeviceName contains "Yourdevicenamehere"
| project Timestamp , DeviceId, DeviceName, ActionType, MediaClassGuid, MediaDeviceId, MediaInstanceId, AdditionalFields
| order by Timestamp desc`

![image](https://github.com/user-attachments/assets/7b1fa544-88f1-471c-aca2-f74dae95045c)


### Steps
1. Navigate to Endpoint Security > Attack Surface Reduction > Reusable Settings then click Add.
2. Click Add then Removable Storage.
3. Depending on what you are allowing off of serial or deviceinstancepath. We will use deviceinstancepath for this example.

![image](https://github.com/user-attachments/assets/4d468662-c291-48e3-b077-1427e1d34c35)

4. Add as many as you want/need to exclude from being blocked. 
5. Under policies, click Create policy and select Windows for the platform and Device Control under the profile.
6. Under Configuration Settings, scroll down to Device Control and click Add. Give the policy a name.
7. Click on "+ Set reusable settings" and find your reusable setting(s) we created in previous steps (don't forget to scroll down and save). 
8. Click Entry, we want to click Add which will create an allow entry. Under Access Mask, allow the setting(s) you want for this peripheral.
![image](https://github.com/user-attachments/assets/c46ff7ba-7924-446f-9bc9-dd8f9df8bc81)

9. Once you are done adding all your peripherals then you can apply scope tags and assign to your groups (I recommend a test group if at all possible).

## Allowing Printers
For Printers there are several different options. The following are the catagories for the printers:

* USB
* Corporate
* Network
* Universal
* File
* Custom
* Local

Since we are denying all by default the only piece, we want to allow is what meets your requirements. For several of my customers, I have been asked to block all printing except File and Corporate printing. This would prevent remote users from printing sensitive data at home or anywhere else they might be. For this example, we are just going to allow File and Corporate printing.

1. Navigate to Endpoint Security > Attack Surface Reduction > Reusable Settings then click Add.
2. Click Add then give you setting a name. For this example it will be called "Allow Printers - File and Corporate"
3. Click Add under configuration settings then select Printer device.
4. Configure PrinterConnectionID with File and put File in the name.

![image](https://github.com/user-attachments/assets/ce57edd3-1f84-4655-b1e3-869cbfcce899)

5. Repeat steps 3-4 for Corporate printers.

![image](https://github.com/user-attachments/assets/427b7295-d544-4124-8550-00a878a7b464)

6. Under policies, click Create policy and select Windows for the platform and Device Control under the profile.
7. Give the policy a name, for example "Allow Printers"
8. Under Configuration Settings, scroll down to Device Control and click Add.
9. Give the setting a name, I used "Allow File and Corporate Printers".
10. Click on "+ Set reusable settings" and find your reusable setting(s) we created in previous steps (don't forget to scroll down and save). 

![image](https://github.com/user-attachments/assets/12432a68-5a2b-43cb-b1ea-97b06a8a4231)

11. Click Entry, we want to click Add which will create an allow entry. Under Access Mask, allow the setting Print.

![image](https://github.com/user-attachments/assets/e5980804-bc9a-4126-9526-031ee3acc608)

12. Apply scope tags and assign to your groups (I recommend a test group if at all possible).

### Gotchas
Printing is handled a bit differently than I was expecting, my expectation was that we would not be able to print at all. However, if you are blocking file print, it will allow you to print the file but nothing is in the file and it gives you a warning about the file.

![image](https://github.com/user-attachments/assets/66de3ab2-9545-4a1a-a15b-c2e587f934aa)

For printing to a physical printer, it will sent the print job to the print spooler but then block it from going to the printer itself. I was testing with no paper in my printer so I wouldn't waste paper but that broke the process. Once I tried using the printer like normal the control did what it was supposed to do.

## Validation
To validate the settings are applying to the machine, you can download [MDE Analyzer](https://learn.microsoft.com/en-us/defender-endpoint/run-analyzer-windows). Run it then extract the DeviceControlInfo.txt from the MpSupportFiles.cab.

![image](https://github.com/user-attachments/assets/c3ecbcb4-ec0c-4fdf-95f5-c266a13ce13a)

You can also pull it from the registry or PowerShell

Registry: HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender\Policy Manager
Key: PolicyName
Registry: HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender\Policy Manager
Key: PolicyGroups

PowerShell: 
Rules: (Get-ItemProperty -Path "HKLM:\\SOFTWARE\Policies\Microsoft\Windows Defender\Policy Manager" -Name "PolicyRules") | Out-String | Set-Content .\DeviceControlRulesResults.txt
Groups: (Get-ItemProperty -Path "HKLM:\\SOFTWARE\Policies\Microsoft\Windows Defender\Policy Manager" -Name "PolicyGroups") | Out-String | Set-Content .\DeviceControlGroupsResults.txt 

## MDE P1 Customer Reporting options
For P1 customers that do not have Advanced hunting, you can get the details of what devices are plugged in via Event Viewer

I found two event ids under the security log that will track devices plugged in and when policy triggers.

To get 4663, you need to enable it via policy or GPO.
<img width="1562" height="1008" alt="image" src="https://github.com/user-attachments/assets/79c88dbe-59aa-4b6e-ae7e-eba6c0733017" />

Event 6416: this one gives you additional details on the usb devices plugged in. <BR>
<img width="564" height="636" alt="image" src="https://github.com/user-attachments/assets/62e85fee-7664-4bdc-9cca-203f663df546" />

Additional to Event IDs, you can look at the Device Timeline on the endpoint itself but you have to be looking at a single device at a time.

## Reference
* [ Configuration/DefaultEnforcement](https://learn.microsoft.com/en-us/windows/client-management/mdm/defender-csp?WT.mc_id=Portal-fx#configurationdefaultenforcement)
* [WPD Devices](https://learn.microsoft.com/en-us/windows/win32/windows-portable-devices)
* [Deploy and manage device control in Microsoft Defender for Endpoint with Microsoft Intune](https://learn.microsoft.com/en-us/defender-endpoint/device-control-deploy-manage-intune#defining-settings-with-oma-uri)
* [Device control policy sample: Deny access to all non-approved devices](https://github.com/microsoft/mdatp-devicecontrol/blob/main/deployable%20examples/removable_media_v2/windows/devicecontrol/Deny%20access%20to%20all%20non-approved%20devices.md#intune-ux)
* [Device control policies in Microsoft Defender for Endpoint-Point Matrix](https://learn.microsoft.com/en-us/defender-endpoint/device-control-policies?tabs=Removable#entries)