# Summary
Situation: Customer is trying to check if they need to block or allow a URL as an IoC.

Solution: Use the following PowerShell script to check if the URL is accessible in their environment with current configurations. This will check to see if its coming from Web Content Filtering or Network Protection and produce a csv with the results.

## Script and Test File
* [WCF-SiteCheck.ps1](https://github.com/mattnovitsch/M365/blob/main/MDE/WCF-SiteCheck.ps1)
* [sites.csv](https://github.com/mattnovitsch/M365/blob/main/MDE/sites.csv)

## Instructions
1. Download the script and test file above
2. Open the script and change the location to where you want of the two variables to the location where you have the sites.csv and where you want the output to be.
<img width="503" height="137" alt="image" src="https://github.com/user-attachments/assets/5528f064-ce72-4c21-88a4-9ca86b6ad659" />

3. Run the script by simply calling the name in PowerShell.
*** Note: I am using PowerShell 7
<img width="741" height="282" alt="image" src="https://github.com/user-attachments/assets/7c0593f2-bffa-4447-a271-1503f9ceda11" />

4. Your out from the script should look like this:
<img width="667" height="958" alt="image" src="https://github.com/user-attachments/assets/79951616-9c7a-4331-9401-ab4ff50a353b" />

Your CSV output
<img width="2625" height="538" alt="image" src="https://github.com/user-attachments/assets/8f63b5ff-03df-4685-b03b-bd083bc9c943" />
