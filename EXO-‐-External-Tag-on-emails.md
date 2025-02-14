# Summary
I had a customer ask how to turn on the external tag for emails. I wanted to get this documented and show you how easy it is to do.

## Steps
Here are the steps to turn on External tagging in email:

1. Install-Module ExchangeOnlineManagement
2. Import-Module ExchangeOnlineManagement
3. Connect-ExchangeOnline -UserPrincipalName 'mnovitsch@Domain.com'
4. Set-ExternalInOutlook -Enabled $true

Note: Please remember you will need access in EXO to do this.

![image](https://github.com/user-attachments/assets/28be3e7b-e956-4404-bba7-55d38e5e4622)

<BR>
Example of what the email looks like after the external tag is turned on:

![image](https://github.com/user-attachments/assets/01873672-481a-4296-a75a-42ed7e5ce77c)



## References
* [Set-ExternalInOutlook (ExchangePowerShell) | Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/exchange/set-externalinoutlook?view=exchange-ps)
* [Connect to Exchange Online Protection PowerShell | Microsoft Learn](https://learn.microsoft.com/en-us/powershell/exchange/connect-to-exchange-online-protection-powershell?view=exchange-ps)
