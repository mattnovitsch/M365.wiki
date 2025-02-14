# Summary
If you are looking to add a disclaimer at the beginning or end of the message you would need to setup a mail transport rule

## Steps

1. You would need to log into the Exchange Admin Center([Exchange admin center](https://admin.cloud.microsoft/exchange#/transportrules)).
2. Navigate Mail Flow > Rules on the left side.
3. Click Add a Rule
4. Fill in the fields: <BR>
&emsp; a. Name: Disclaimer <BR>
&emsp; b. Apply this rule if <BR>
&emsp; c. The recipient <BR>
&emsp; d. is external/internal <BR>
&emsp; e. Sender Location: Outside the Organization <BR>
&emsp; f. Do the Following <BR>
&emsp; g. Apply a disclaimer to the message <BR>
&emsp; h. append a disclaimer <BR>
&emsp; i. Append Code <BR>
````
<table width="100%">
 <tr>
 <td bgcolor= "green" align="center"><font color="white">This email is from a US Govt Agency.</font></td>
 </tr>
</table>
````
<BR>

&emsp;&emsp;&emsp; j. Fall back to action 'Ignore', 'Wrap', or 'Reject' (this is your organization call) <BR>

![image](https://github.com/user-attachments/assets/baaf54aa-b014-433f-b42c-1e3a8250ccea)

<BR>

5. For the rule set, we want it enforced to apply and we need to set the severity to something. I set the severity to low, and everything else I left alone.

![image](https://github.com/user-attachments/assets/59706ab3-20f5-4e60-81ef-370af1d6b990)

6. Click the name of the rule under the Rule column.
7. Enable the rule

![image](https://github.com/user-attachments/assets/b4ce0115-0844-4e55-8699-1e38c809c64c)


8. Test it.

![image](https://github.com/user-attachments/assets/58f44d47-d497-4d41-acca-32f8d74e9791)

