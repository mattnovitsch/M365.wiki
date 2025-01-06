# Summary
This article is going to go over Device Control for USB and Printer blocking using Intune and local policy

## Default Enforcement setting
By default, Microsoft Allows doesn't deny any Device Control features. You can create Block all Policy in Intune but then you would have to add exclusions to that same policy. To me, the easier way would be setting a default deny on the device and then just creating a policy that allows. You can set the default deny for an Intune managed device by configurating from the settings catalog.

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


## Reference
* [ Configuration/DefaultEnforcement](https://learn.microsoft.com/en-us/windows/client-management/mdm/defender-csp?WT.mc_id=Portal-fx#configurationdefaultenforcement)