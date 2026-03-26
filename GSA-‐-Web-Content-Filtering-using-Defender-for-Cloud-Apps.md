# Summary
Since I heard the idea of using Global Secure Access (GSA) to block applications—potentially leveraging domains from Defender for Cloud Apps—I started exploring how to script this. After several roadblocks and some failed approaches, I was able to get a working script early this morning.
 
The solution uses the Cloud Discovery API to generate a block script exported in Zscaler format. This allows the results to be held in memory and looped through the GSA API.
 
What the solution covers
* Customers who want to use Cloud Apps but do not have MDE in Active mode
* Customers who want web filtering based on users rather than device groups

What the script does
* Imports changes from Cloud Apps that have been marked as unsanctioned
* Checks whether the GSA policy exists and creates it if it does not
* Verifies whether domains are present in the current policy
  * Adds domains if they are newly unsanctioned
  * Removes domains if they are no longer unsanctioned

Licensing Requirements
* Microsoft Entra Internet Access (standalone license) <BR>
OR
* Microsoft Entra Suite (includes Internet Access)
* Defender for Cloud Apps (E5/E7,Security add-ons)

Government Clouds:
<div style='line-height:20px'>

Environment | GSA Internet   Access | Web Content   Filtering
-- | -- | --
GCC (Moderate) | Supported | Supported
GCC High (GCCH) | Limited   / Phased | Limited   / Phased
DoD | Not   supported | Not   supported


</div>

API Availability
<div style='line-height:20px'>

Cloud | Availability
-- | --
Commercial (Global) | Supported
US Government L4 (GCC) | Supported
US Government L5 (GCCH) | Not   supported
US Government DoD | Not   supported
China (21Vianet) | Not   supported
</div>

## Prerequisites
* Defender for Cloud Apps - Cloud App Catalog - Applications marked as unsanctioned

## Optional Configurations
* Defender for Endpoint deployed in Active or Passive Mode
* Defender for Cloud Apps Log Collector deployed

## Entra Configuration
### Creating App Registration
1. Navigate to [Entra](https://entra.microsoft.com)
2. Using the left-hand panel, navigate to App Registration > All applications > New Registration
<img width="1692" height="853" alt="image" src="https://github.com/user-attachments/assets/eafbab7e-57d7-4972-ae5b-dcd96ef57936" />

3. Provide the application with a meaningful name for your organization and click Register(I did mine as MDAtoGSA).
4. Once the application is created, click on API permissions.
5. The only permission you need to configure is NetworkAccess.ReadWrite.All as an application type(this is so the scan can run it automatically).
<img width="1021" height="231" alt="image" src="https://github.com/user-attachments/assets/9ef54eef-8beb-4eb0-86af-12d900ca3ce5" />

6. Next Click on Certificates & Secrets > Client Secrets > New Client Secret
<img width="1309" height="434" alt="image" src="https://github.com/user-attachments/assets/5edb176b-93c5-4343-a931-77b896291502" />

7. Put in a description that is meaningful to your organization and select the date when it expires.
<img width="580" height="171" alt="image" src="https://github.com/user-attachments/assets/70f2b704-0dc2-408c-b112-16e8bcd2017d" />

8. Make sure you copy the Value as it is needed for later in this process.
<img width="1317" height="425" alt="image" src="https://github.com/user-attachments/assets/b8bd8c85-221b-4bad-8294-d268012a3b71" />

9. Click Overview and copy TenantID and ClientID
<img width="800" height="461" alt="image" src="https://github.com/user-attachments/assets/86446c28-62b4-4854-bb19-8d7b6ae636e6" />

### Microsoft Defender for Cloud Apps API Configuration
1. Navigate to [Defender XDR](https://security.microsoft.com/cloudapps/settings)
2. Copy the API URL
<img width="1398" height="555" alt="image" src="https://github.com/user-attachments/assets/77ad107b-8498-4d4b-a882-5072bbbc1c00" />

3. Navigate to API Tokens in the middle column and then click Add Token
<img width="1578" height="443" alt="image" src="https://github.com/user-attachments/assets/7a6bbc74-a2a4-40f7-93e1-1737e9aade61" />

4. Provide your token with a meaningful name for your origination(I'm naming mine MDAtoGSAToken for the documentation), then click Generate
<img width="355" height="825" alt="image" src="https://github.com/user-attachments/assets/a6ee0e90-76d4-4cd3-9b1a-e1cf9a6c248d" />

5. Copy this number also and save it for later.
<img width="593" height="283" alt="image" src="https://github.com/user-attachments/assets/bb266840-682e-4613-9c97-b6479d5ab8d4" />

### Script Configuration
1. Download [MDAExport-blockscript-Template.ps1](https://github.com/mattnovitsch/M365/blob/main/MDA/MDAExport-blockscript-Template.ps1)
2. Edit the script in your favorite editor(I just used notepad)
3. At the tope of the script you will have your variables that need to enter in. Enter the Following from previous steps:
* TenantID: Step 9 of Creating App Registration
* ClientID: Step 9 of Creating App Registration
* ClientSecret: Step 8 of Creating App Registration
* PolicyName: Leave Default or change to your Organizational requirements.
* MDCATenant: First part of the API URL from Step 2 of Microsoft Defender for Cloud Apps API Configuration
* MDCARegion: Second part of the API URL from Step 2 of Microsoft Defender for Cloud Apps API Configuration
* MDCAToken: Step 5 of Microsoft Defender for Cloud Apps API Configuration

## References
* [What is Global Secure Access](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access)
* [Cloud feature availability for commercial and US Government customers](https://learn.microsoft.com/en-us/azure/security/fundamentals/feature-availability)
* [Log process flow: From raw data to risk assessment](https://learn.microsoft.com/en-us/defender-cloud-apps/set-up-cloud-discovery#supported-firewalls-and-proxies)
* [Configure automatic log upload for continuous reports](https://learn.microsoft.com/en-us/defender-cloud-apps/discovery-docker)