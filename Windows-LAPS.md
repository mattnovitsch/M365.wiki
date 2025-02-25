# Summary
Looking to deploy Windows LAPS for your workstations and servers? We can handle that in two different ways. First, deploying with Intune this allows you to configure it via Intune Account Protection Policy. The second option is pushing a Group Policy Object(GPO), that has this but would need to update the Schema and setting permissions accordingly.

## Intune Deployment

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
7. Navigate to Computer Configuration > Policies > Administrative Templates > System > LAPS
**Note: There are several options here and depending on your requirements you may need to add or take away from what I am recommending here**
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

## References
* https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-technical-reference
* https://learn.microsoft.com/en-us/powershell/module/laps/update-lapsadschema?view=windowsserver2025-ps
* https://learn.microsoft.com/en-us/powershell/module/laps/set-lapsadcomputerselfpermission?view=windowsserver2025-ps
* https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/windows-laps-troubleshooting-guidance