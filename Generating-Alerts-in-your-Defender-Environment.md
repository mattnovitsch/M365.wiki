# Summary
I want to start off and say this is test files and queries; however, please use caution when testing your environment. The tasks that are created are meant to be run daily like in a lab environment so alerts can trigger.

**Please note this is NOT meant to be ran in a production environment.**

This can be used to create samples of activities in your environment great for customer presentations or learning about different attacks that could happen. The following are what will be triggered:

1. Network Protection
2. Download EICAR File
3. Download of PUA File
4. Run ORADAD (Security principal reconnaissance (LDAP))
5. Reconnaissance
6. ⁠RemotePowerShell/Latermovement
7. Removal of Defender(tamper protection)
8. ⁠SuspiciousPowershell
9. AMSI Test
10. ASR test tool
11. Prompt Injection Attack

I added an OnDemandRun.ps1 to the labs.zip that will run all the scripts in a row so you don't have to wait for the scheduled tasks. If you run the OnDemandRun.ps1 file expect Defender to kick off Attack Disruption and disable the account you are using. It will also make a nice attack web.
<img width="1593" height="869" alt="image" src="https://github.com/user-attachments/assets/41f938fa-2885-46a1-ab73-6f02ce1b7762" />

## Prerequisites
* [Labs.zip](https://github.com/mattnovitsch/M365/blob/main/labs/Labs.zip)
* Location: C:\tools\ folder
* [ASR test tool](https://demo.wd.microsoft.com/Page/ASR2)

**Please note this is NOT meant to be ran in a production environment.**

## Steps
1. Download [Labs.zip](https://github.com/mattnovitsch/M365/blob/main/labs/Labs.zip)
2. Extract all items in Tools folder
![image](https://github.com/user-attachments/assets/3af3e0bb-8d7e-471d-ac64-51c5b4425076)

3. Open Administrator PowerShell and navigate to c:\tools\labs
![image](https://github.com/user-attachments/assets/e8b7394b-34f0-4372-ba11-32bdb5a1c63c)

4. Run Setup.ps1 <BR>
![image](https://github.com/user-attachments/assets/c96bd1af-9a70-43bd-8db7-a7d72d00c02c)

5. Validate the tasks are in Task Scheduler. <BR>
![image](https://github.com/user-attachments/assets/1a59b871-fe73-4901-9801-d9d003732481)

6. You can kick off the jobs manually or let them run on their own. Once they complete though, you should see the following alerts.
![image](https://github.com/user-attachments/assets/063c202a-b801-477b-a60b-b90c68f6200e)

## References
* [MDI/MDI_Playbook_Sample.md at main · DanielpFR/MDI](https://github.com/DanielpFR/MDI/blob/main/MDI_Playbook_Sample.md)
* [aka.ms/mdedemos](https://learn.microsoft.com/en-us/defender-endpoint/defender-endpoint-demonstrations)
* [Attack Surface Reduction](https://demo.wd.microsoft.com/Page/ASR2)

## Uninstall
If you would like to remove them then please download the [Uninstall file](https://github.com/mattnovitsch/M365/blob/main/labs/RemoveTasks.ps1).
