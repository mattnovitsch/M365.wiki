# Summary
Customer wants a report for when group membership changes would impact their Purview policies.

Output:
<img width="1642" height="359" alt="image" src="https://github.com/user-attachments/assets/190217fa-32c1-46fe-a18b-734b321b82d7" />

## Requirements for this report
* Defender for Cloud Apps
* Entra Groups
* Purview
* Entra Application
* Defender XDR - Advanced Hunting

***

## Defender for Cloud Apps Requirements
1. Navigate to [Defender XDR](https://security.microsoft.com) > System > Settings > Cloud Apps > Connected Apps > App Connectors
2. Check Microsoft 365 then click Edit Settings
<img width="1205" height="682" alt="image" src="https://github.com/user-attachments/assets/690a53ee-35cc-42b3-83cf-84a69a820481" />

3. Check off all the boxes to get the data from Entra.
<img width="1377" height="489" alt="image" src="https://github.com/user-attachments/assets/0f3b727a-ca4a-4287-a5d9-9ed451fa5504" />

***

## Entra Application Requirements
1. Navigate to [Entra](https://entra.microsoft.com) > App registrations > All Applications > New registration
> Note: You want to use a pre-existing registered application, you will need to add/check the API permissions, Client Secret, Certificates
2. Copy Client ID and Tenant ID
<img width="1598" height="363" alt="image" src="https://github.com/user-attachments/assets/a26b453c-8233-4702-b2ee-4685505ed607" />

3. Navigate to Cerificates & secrets > New Client Secret
<img width="1284" height="497" alt="image" src="https://github.com/user-attachments/assets/19bcbe41-f3b5-4518-805f-1dc7aa0a97cc" />

4. Enter a description that is applicable to your organization and expiration per your customer requirements.
<img width="582" height="163" alt="image" src="https://github.com/user-attachments/assets/f27dce5d-208c-4f0f-b66c-3218ae0208d8" />

5. Copy Value
<img width="1292" height="557" alt="image" src="https://github.com/user-attachments/assets/3425f75a-5e9c-4e63-94e2-4be406ba0ed6" />

6. Navigate to Certificates > upload certificate
> Note: I am using a certificate I generated off my laptop previously
<img width="1294" height="532" alt="image" src="https://github.com/user-attachments/assets/089ffadf-458d-4d22-9b8a-7ee1d5776a36" />

7. Copy the Thumbprint
<img width="1036" height="244" alt="image" src="https://github.com/user-attachments/assets/c17b7e50-b938-466d-8ce2-0c8bcfffafe1" />

8. Navigate to API Permissions > Add a permission
9. Here are the permissions needed
> Note: all permissions are application based not delegated

* Graph > Directory.Read.All
* Graph > ThreatHunting.Read.All
* Office 365 Exchange Online > Exchange.ManageAsAppV2

10. Grant Admin consent for your environment
<img width="1278" height="395" alt="image" src="https://github.com/user-attachments/assets/4b9f4fb7-01eb-4bb1-9f04-fecf4488048a" />

## Purview permissions for Registered Application - Create Service Principal in Exchange
1. Run the following command: `Connect-ExchangeOnline`
<img width="972" height="354" alt="image" src="https://github.com/user-attachments/assets/c074ac65-f3eb-4f2e-8490-44a2e60f220f" />

2. Run the following command: `Get-MgServicePrincipal -Filter "appId eq '<APP_ID>'"`
> Replace APP_ID with Client ID from step 2 of [Entra Application Requirements](https://github.com/mattnovitsch/M365/wiki/Purview-%E2%80%90-Audit-Entra-Group-Membership-Changes-that-Impact-Purview-Policies#entra-application-requirements)
<img width="960" height="95" alt="image" src="https://github.com/user-attachments/assets/94743793-c0b2-4767-83a1-0121c12f1185" />

3. Copy ID value
4. Run the following command: `New-ServicePrincipal -AppId "<APP_ID>" -ObjectId "<OBJECT_ID>" -DisplayName "Purview Automation App"'
> Replace APP_ID with Client ID from step 2 of [Entra Application Requirements](https://github.com/mattnovitsch/M365/wiki/Purview-%E2%80%90-Audit-Entra-Group-Membership-Changes-that-Impact-Purview-Policies#entra-application-requirements) and OBJECT_ID from step 3(ID Value).
<img width="962" height="101" alt="image" src="https://github.com/user-attachments/assets/0b6d60cd-6504-4742-be60-4cf6402d8217" />

5. Run the following command: `Add-RoleGroupMember -Identity "Compliance Administrator" -Member "Purview Automation App"`
<img width="857" height="38" alt="image" src="https://github.com/user-attachments/assets/5429b45c-2b89-4df2-a64a-79af1695c86a" />

***

## Download and Edit Script
1. Download [PurviewPolicyImpactedbyGroupChanges](https://github.com/mattnovitsch/M365/blob/main/Purview/PurviewPolicyImpactedbyGroupChanges-template.ps1)
2. Open PurviewPolicyImpactedbyGroupChanges with your favorite script editor.
> Note: I just use Notepad
3. At the top of the script you will see the Config section, change the values accordingly:
<img width="386" height="162" alt="image" src="https://github.com/user-attachments/assets/939000cd-0f99-40bc-910a-19cd91877d13" />

* $TenantId     = Step 2 of [Entra Application Requirements](https://github.com/mattnovitsch/M365/wiki/Purview-%E2%80%90-Audit-Entra-Group-Membership-Changes-that-Impact-Purview-Policies#entra-application-requirements)
* $ClientId     = Step 2 of [Entra Application Requirements](https://github.com/mattnovitsch/M365/wiki/Purview-%E2%80%90-Audit-Entra-Group-Membership-Changes-that-Impact-Purview-Policies#entra-application-requirements)
* $ClientSecret = Step 5 of [Entra Application Requirements](https://github.com/mattnovitsch/M365/wiki/Purview-%E2%80%90-Audit-Entra-Group-Membership-Changes-that-Impact-Purview-Policies#entra-application-requirements)
* $Thumbprint = Step 7 of [Entra Application Requirements](https://github.com/mattnovitsch/M365/wiki/Purview-%E2%80%90-Audit-Entra-Group-Membership-Changes-that-Impact-Purview-Policies#entra-application-requirements)
* $Organization = Navigate to [Entra](https://entra.microsoft.com) > Domain Names > Custom domain names > Find the domain name that looks like <tenanname>.onmicrosoft.com

4. Save script
> You probably want to delete the word Template from the script.

5. Open a PowerShell window.
6. Run the script and your output should look like this:
<img width="480" height="382" alt="image" src="https://github.com/user-attachments/assets/d0f19e7b-05a2-4497-ad98-e8201d39cf81" />

You CSV should look like this:
<img width="1646" height="362" alt="image" src="https://github.com/user-attachments/assets/40cd44f4-2703-4158-8c71-c344bf378316" />

> Final note: since we are using certificate-based authentication, please remember to have the private key on the machine you are running this from.


