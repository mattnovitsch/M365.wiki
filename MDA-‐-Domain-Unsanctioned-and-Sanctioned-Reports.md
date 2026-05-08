# Summary
These reports will export the sanctioned and unsanctioned domains in Defender for Cloud Apps. I cheated a little and used the generate block script in Zscaler format to get these files as it is the only current way to do this.

Sample of output from Sanctioned Report: <BR>
<img width="425" height="343" alt="image" src="https://github.com/user-attachments/assets/01a8c512-811f-4b2e-aff3-6c9d03eeb0d4" />

Sample of output from unsanctioned Report: <BR>
<img width="355" height="396" alt="image" src="https://github.com/user-attachments/assets/220ba1ea-5899-4886-89f7-97d748f962a2" />

## Prerequisites
* Defender for Cloud Apps Token
> Note: Please see the screenshot below to generate API Token for Cloud Apps
<img width="1442" height="451" alt="image" src="https://github.com/user-attachments/assets/42b30ef1-e31a-4ccc-8250-4213d2fe9a2f" />

* Tenant Name
* Tenant Region
> Note: The API is where you find the Tenant Name and Region. Please see screenshot below
<img width="1633" height="866" alt="image" src="https://github.com/user-attachments/assets/6ebfbd61-d237-447e-a76e-6fc13f549a97" />


## Script files:
* [MDA-UnsanctionedApps](https://github.com/mattnovitsch/M365/blob/main/MDA/MDA-UnsanctionedApps-Template.ps1)
* [MDA-SanctionedApps](https://github.com/mattnovitsch/M365/blob/main/MDA/MDA-SanctionedApps-Template.ps1)

## References
* [api-discovery-script](https://learn.microsoft.com/en-us/defender-cloud-apps/api-discovery-script)