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

## Defender for Cloud Apps Requirements
1. Navigate to [Defender XDR](https://security.microsoft.com) > System > Settings > Cloud Apps > Connected Apps > App Connectors
2. Check Microsoft 365 then click Edit Settings
<img width="1205" height="682" alt="image" src="https://github.com/user-attachments/assets/690a53ee-35cc-42b3-83cf-84a69a820481" />

3. Check off all the boxes to get the data from Entra.
<img width="1377" height="489" alt="image" src="https://github.com/user-attachments/assets/0f3b727a-ca4a-4287-a5d9-9ed451fa5504" />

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


