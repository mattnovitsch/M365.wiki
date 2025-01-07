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


## Reference
* [ Configuration/DefaultEnforcement](https://learn.microsoft.com/en-us/windows/client-management/mdm/defender-csp?WT.mc_id=Portal-fx#configurationdefaultenforcement)
* [WPD Devices](https://learn.microsoft.com/en-us/windows/win32/windows-portable-devices)
* [Deploy and manage device control in Microsoft Defender for Endpoint with Microsoft Intune](https://learn.microsoft.com/en-us/defender-endpoint/device-control-deploy-manage-intune#defining-settings-with-oma-uri)