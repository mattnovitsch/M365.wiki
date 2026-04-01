# Summary
Since I heard the idea of using Global Secure Access (GSA) to block applications—potentially leveraging domains from Defender for Cloud Apps—I started exploring how to script this. After several roadblocks and some failed approaches, I was able to get a working script early this morning.
 
The solution uses the Cloud Discovery API to generate a block script exported in Zscaler format. This allows the results to be held in memory and looped through the GSA API.

If you need assistance with deployment of Microsoft 365 services you can put in a request for assistance at [Fast Track](http://www.microsoft.com/fasttrack). Fast Track can walk you through the process.
 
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
* For iOS and Android GSA, you will need to deploy Microsoft Defender for Endpoint.
> Note: Deploying GSA on iOS and Android will allow you to use Web Content Filtering categorizes as well.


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

### Script Configuration/Execution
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
4. Save and run the script as administrator. You could get an output like this depending on what was configuration in the cloud app catalog.
<img width="501" height="171" alt="image" src="https://github.com/user-attachments/assets/20ab3a89-d659-43d5-9af6-928bf6c1a61a" />

### Global Secure Access Configurations
1. Navigate to [Entra](https://entra.microsoft.com)
2. Navigate to Global Secure Access > Secure > Web Content Filtering Policies. You should see the policy with the name the script created
<img width="1344" height="709" alt="image" src="https://github.com/user-attachments/assets/5e124964-4ef2-4146-bb91-1e9459b67ad0" />

3. Navigate to Global Secure Access > Secure > Security Profiles then click Create Profile
4. Provide the policy with a name that is meaningful to your organization then click next
<img width="751" height="383" alt="image" src="https://github.com/user-attachments/assets/ab89063a-a318-41f4-b5a8-c8eadd0e7c76" />

5. Click Link a policy and existing web filtering policy
<img width="573" height="544" alt="image" src="https://github.com/user-attachments/assets/0ed2e05d-3344-4d7a-b0ea-d1507ab882f2" />

6. When you click Policy Name you should see the policy we saw in step 2, click Add to link the policy
<img width="569" height="287" alt="image" src="https://github.com/user-attachments/assets/1f4ad70f-b178-4ef9-8f08-dfb5198b996b" />

7. Review and create profile.
8. Navigate to Conditional Access > Policies > New Policy
<img width="998" height="692" alt="image" src="https://github.com/user-attachments/assets/0bc9b09a-fd35-4324-9d20-adb7463b5406" />

9. Provide the policy with a name, I called mine "GSA"
10. Define users for this policy(I would highly encourage test users first before deploying it to everyone)
11. Under Target Resources > All Internet Resources with Global Secure Access
<img width="611" height="708" alt="image" src="https://github.com/user-attachments/assets/7b3f8a3b-0c9b-4760-aac4-45710e799a1e" />

12. Under Session > Use Global Secure Access Security profile > Select your profile.
<img width="1601" height="832" alt="image" src="https://github.com/user-attachments/assets/09b6aa0e-61ef-412f-aca4-665f7d4bbadd" />

### Global Secure Access Client Deployment
1. Navigate to [Entra](https://entra.microsoft.com)
2. Navigate to Global Secure Access > Connect > Client Download
3. Download the client on the machines you are testing on. For testing, I would just manually install it on the first client and then work on a deployment play with Intune, Configuration Manager, or whatever your MDM/Endpoint Management Solution is.
> Note: Please feel free to use the reference material for client deployment at the bottom of the page.

### Validation/Testing/Troubleshooting
1. Navigate back to Cloud Apps in [Defender XDR](https://security.microsoft.com/)
2. Click on Cloud App Catalog on the far left side.
3. Pick an application you want to block(called unsanctioned in Cloud Apps). For this example I am going to pick on CNN. Click the box next to the application or the box on the top next to App to select all.
<img width="1569" height="431" alt="image" src="https://github.com/user-attachments/assets/71579ae3-56c4-4f7e-8604-55653ca13552" />

4. Click Tag app then select Tag as Unsanctioned
<img width="830" height="476" alt="image" src="https://github.com/user-attachments/assets/00273337-0560-4b6e-b2c2-094f2e63c37b" />

They should look like this when done: <BR>
<img width="887" height="419" alt="image" src="https://github.com/user-attachments/assets/11f41ea6-ae60-4f43-b6a1-4e25a3f23ea5" />

5. Open an administrative PowerShell and run the script. Your output should look like this.
<img width="956" height="483" alt="image" src="https://github.com/user-attachments/assets/7c12c183-b2e2-4eaa-ad36-7ddd8e613c0a" />

> Note: Even though we only selected 4 applications, there were 14 domains associated with the applications.

Please work within your organization to determine which applications you want to block.
> Note: Once the policy is created/updated, there is a delay when this will take effect. General rule of thumb is 15 minutes to an hour. 

### FAQ: 
1) Q: If someone turns off (doesn't initiate GSA), can they access the apps (I would think so). 
A: We can set policies in Intune or using applications like AppLocker to prevent users from turn it off. Additional you can set an CA policy that would require it on for connecting to company resources.

2) Q: What is the potential load to process the script?  
A: Initial load was a little long (600domains on mine took about 30 minutes to upload) but didn't slow my client down. I also created the script to support in Azure Runbooks or any other scripting platform you use.

3) Q: How often does it refresh its list client-side?
A: 15 minutes to 2 hours seems to be what I have seen. 

4) Q: What is the message to the client and is it customizable?
A: Only with HTTPS Traffic

5) Q: Is it browser vendor independent?
A: I've tested GSA in Chrome, Edge, and Firefox
<img width="1909" height="1034" alt="image" src="https://github.com/user-attachments/assets/19387cef-a36a-4708-bac5-623c5c8ed5a6" />


## References
* [What is Global Secure Access](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access)
* [Global Secure Access client overview](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-clients)
* [Cloud feature availability for commercial and US Government customers](https://learn.microsoft.com/en-us/azure/security/fundamentals/feature-availability)
* [Log process flow: From raw data to risk assessment](https://learn.microsoft.com/en-us/defender-cloud-apps/set-up-cloud-discovery#supported-firewalls-and-proxies)
* [Configure automatic log upload for continuous reports](https://learn.microsoft.com/en-us/defender-cloud-apps/discovery-docker)
* [Microsoft Defender for Endpoint on Android](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-android)
* [Global Secure Access client for Android](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-install-android-client)
* [Microsoft Defender for Endpoint on iOS](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-ios)
* [Global Secure Access client for iOS](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-install-ios-client)

