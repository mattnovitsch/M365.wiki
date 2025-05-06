# Summary
Looking to deploy Windows LAPS for your workstations and servers? We can handle that in two different ways. First, deploying with Intune this allows you to configure it via Intune Account Protection Policy. The second option is pushing a Group Policy Object(GPO), that has this but would need to update the Schema and setting permissions accordingly.

## Intune Deployment
Steps:

1. Open [Entra](https://Entra.microsoft.com)
2. Navigate to Devices > All Devices > Device Settings.
3. Scroll down and make sure Enable Microsoft Entra Local Administrator Password Solution(LAPS) is set to Yes and click Save.

![image](https://github.com/user-attachments/assets/5efbbfb0-6f49-4286-b841-dd2672581334)

4. Navigate to [Intune](https://intune.microsoft.com)
5. Navigate to Endpoint Security > Account Protection > Create Policy. Select Windows as the Platform and Local admin password solution(Windows LAPS) as the profile.

![image](https://github.com/user-attachments/assets/1bfbeac9-8d5f-4c39-a956-573bb5df4097)

6. Give the policy a name, I'm going with the very original name of "Windows LAPS" 

![image](https://github.com/user-attachments/assets/890e8de0-737a-424d-aa0e-8288001c2b1b)

7. Settings:

&emsp; a. Backup Directory: Backup the password to Azure AD Only
&emsp; b. Password Age Days: 30
&emsp; c. Password Complexity: Large letters + small letters + numbers + special characters (improved readability)
&emsp; d. Password Length: 64
&emsp; e. Post Authentication Actions: Reset the password and reboot; upon expiry of the grace period, the managed account password will reset and the managed device will be immediately rebooted.
&emsp; f. Post Authentication Reset Delay: 24

![image](https://github.com/user-attachments/assets/60c9103f-b980-4b92-a781-a34383411f6f)

8. Assign group of devices/users you want to apply this too. I'm being a lazy admin in my lab and clicking All Devices. I would highly recommend doing a small test group of machines first. Save it and your are done.

![image](https://github.com/user-attachments/assets/db625bd5-6943-48ae-a3b3-eefbe05e50f3)

9. Update the policy on your targeted device.
10. Navigate to Device > Windows > Select the device you pushed the policy too > Local admin password. 

![image](https://github.com/user-attachments/assets/e93bda30-2625-4b9c-b395-08245fb80355)


## Group Policy Object Deployment
Steps:

1. Log into the Domain Controller with Domain Admin or Schema Admin.
2. Open Administrator PowerShell Window
3. Run the following command: `Update-LapsADSchema`. You should get a message stating you need to update ms-LAPS-Password schema attribute to your AD Schema. 

![image](https://github.com/user-attachments/assets/4927b84c-7502-46f5-a8cd-0867b267bcb6)

4. Once that is complete you need to give LAPS permission to update the computer object in AD. This is done by entering this command `Set-LapsADComputerSelfPermission -Identity 'CN=Computers,DC=CompanyName,DC=com'`. Please remember to change the CompanyName and possibly the com to match your origination.

![image](https://github.com/user-attachments/assets/4c767cd1-c5b9-4fe9-8707-8ebc633a889b)

5. Now we need to create the Group Policy Object to define our configurations. Open Group Policy Management.
6. Either create a new policy or add this to your default domain policy. <BR>
**Note: I would recommend using a separate policy so you can target machines or Organizational Units(OUs)**
7. Navigate to Computer Configuration > Policies > Administrative Templates > System > LAPS <BR>
**Note: There are several options here and depending on your requirements you may need to add or take away from what I am recommending here** <BR>
**Also if you are missing this section then you will need to download the ADMX template [here](https://www.microsoft.com/en-us/download/details.aspx?id=104593)** <BR>

8. Settings: <BR>
&emsp; a. Configure size of encrypted password history. Enable and configure to the number of passwords stored.

![image](https://github.com/user-attachments/assets/34b0185d-5278-4700-9e0e-acb6c3be4708)

&emsp; b. Enable password encryption. Enable this.

![image](https://github.com/user-attachments/assets/a6ac5e5c-beee-4adb-9d73-8d2582611c6a)

&emsp; c. Configure password backup directory. Backup directory Active Directory or Azure Active Directory.

![image](https://github.com/user-attachments/assets/289c9cf8-1267-4411-afc5-96c6d2fbb937)

&emsp; d. Do not allow password expiration time longer than required by policy. Enabled

![image](https://github.com/user-attachments/assets/b7717563-a030-4dfd-9859-4b2120f3dfbb)

&emsp; e. Password Settings. Enabled, this one is going to require whatever your current origination standards are.

![image](https://github.com/user-attachments/assets/f4f9a117-8a26-4a2f-abd6-a906d9cc6a92)

&emsp; f. Post-Authentication actions. Enabled and set per origination standards.

![image](https://github.com/user-attachments/assets/b2949dbb-834d-4ec9-82b3-265f49cdb00b)

&emsp; g. Configure authorized password decryptors. Enabled and set group for access passwords.

![image](https://github.com/user-attachments/assets/e46eea1f-3ddf-46ac-af93-6e2ed81204f2)


9. For limiting to a small scope of test machines. Remove Authenticated Users from the Security Filtering and add the group of users/devices you want to test with.

10. Open an administrator command prompt on a workstation/server that you targeted. Run `gpupdate /force` to get the policy.

![image](https://github.com/user-attachments/assets/7d89c31c-bc93-43be-bd60-93f081deb6af)

11. Open Active Directory Users and Computers. Navigate to a device you preformed a gpupdated on. Click the LAPS tab, and you should see information in there.  

![image](https://github.com/user-attachments/assets/bcb30c9c-5222-40c9-87d2-dfdaec528a96)

### Troubleshooting
If your LAPS tab is empty try running the schema update again, then another gpupdate. I ran into this issue with my lab that I didn't know about the commands beforehand and my LAPS tab was empty.

You can also check in the event viewer(Applicaitons and Services > Microsoft > Windows > LAPS > Operational).
![image](https://github.com/user-attachments/assets/fc130ee2-3ffd-4b85-9206-e7a849967678)

The errors in there were very helpful for identifying the issue.

Validate your users/groups have access with this command:
`Find-LapsADExtendedRights -Identity 'OUWithComputers'`

## References
* https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-technical-reference
* https://learn.microsoft.com/en-us/powershell/module/laps/update-lapsadschema?view=windowsserver2025-ps
* https://learn.microsoft.com/en-us/powershell/module/laps/set-lapsadcomputerselfpermission?view=windowsserver2025-ps
* https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/windows-laps-troubleshooting-guidance
* https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview