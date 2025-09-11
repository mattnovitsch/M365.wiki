# Summary
This will walk you through the process to create Privileged Identity Management (PIM) groups that can be activated for your Defender XDR Roles.

# Requirements
* Every user who is eligible for membership in or ownership of a PIM for Groups must have a Microsoft Entra ID P2 or Microsoft Entra ID Governance license.
* Defender License

# Deployment
## Setting Up Entra groups
1. Navigate to [Entra](https://entra.microsoft.com/)
2. Click New group in the Groups blade.
<img width="1386" height="796" alt="image" src="https://github.com/user-attachments/assets/ef5ddacb-0bca-4bf6-a1f5-6d4a112b7b98" />

3. Provide your group with a name and description per your organization requirements.
**Please Note there are no members in this group**
<img width="664" height="569" alt="image" src="https://github.com/user-attachments/assets/89ece879-b9df-404f-8711-3f0ef34e2888" />

4. Open the group once its created and click on Privileged Identity Management
<img width="1334" height="750" alt="image" src="https://github.com/user-attachments/assets/4e6f0ee1-b350-4ba0-90fb-81eaf4e012c1" />

5. Click On Enable PIM for this group
<img width="1232" height="770" alt="image" src="https://github.com/user-attachments/assets/11c21d36-0292-4355-becb-9a6e25d641d8" />

6. Select Eligible assignments then Add Assignments
<img width="823" height="746" alt="image" src="https://github.com/user-attachments/assets/1c0c7d86-defe-419c-8ba3-f95c5e7feeb2" />

7. Select the role as member and select the user(s) you want to add as eligible for this group, then click next.
<img width="598" height="548" alt="image" src="https://github.com/user-attachments/assets/40467369-0a26-4d1d-b324-c45103e97a3d" />

8. For assignment type you can either do Eligible or Active. We will be doing Eligible. The default timeframe is one year, this is great where you can temporarily assign someone or have a audit review of the groups and whatever access they have following the Least Privilege model. Once you assign settings are done, click assign.
<img width="600" height="429" alt="image" src="https://github.com/user-attachments/assets/732c36f9-27a2-4290-879c-d72f2b26be2d" />

9. You should now see the assignment for the user with the start and end time of the eligibility. 
<img width="1620" height="755" alt="image" src="https://github.com/user-attachments/assets/e2b71a01-6a23-4b11-bb26-62d04e2e1b90" />

## Assign Entra Group to Defender URBAC roles
1. Navigate to [Defender XDR](https://security.microsoft.com/)
2. Go to System > Permissions > Microsoft Defender XDR > Roles
<img width="769" height="883" alt="image" src="https://github.com/user-attachments/assets/1f93ccb6-d41d-4681-90d7-4ebfc47b3266" />

3. Select a role that you have created. We will be using a MDE Reader role in this example.
<img width="413" height="374" alt="image" src="https://github.com/user-attachments/assets/f73df73e-3677-478d-8db5-00fa3ca0d2fc" />

4. Select Add new assignment
<img width="606" height="779" alt="image" src="https://github.com/user-attachments/assets/82b6fe20-359d-455f-a486-9251b4768e74" />

5. Add the Assignment name(I generally use the group name) and then select the new PIM group we created.
<img width="622" height="868" alt="image" src="https://github.com/user-attachments/assets/d5224f9e-ca19-4f69-8c05-131b894427b1" />

6. Your group should appear under assignments
<img width="630" height="856" alt="image" src="https://github.com/user-attachments/assets/7a4be077-29a3-49dd-808c-4a14dedc17ec" />

# Activating PIM Group
1. From the user account that you added to the group above, navigate to [Entra](https://entra.microsoft.com)
2. Scroll down to ID Governance > Privileged Identity Management > Select Groups > Eligible Assignments
<img width="1001" height="562" alt="image" src="https://github.com/user-attachments/assets/706432f5-bf6d-4ab9-93e7-1dca4bc9ab33" />

3. Select Activate to enable the group and thus enabling the Defender XDR Roles.
<img width="582" height="915" alt="image" src="https://github.com/user-attachments/assets/7c5d73cf-5fca-40e1-8225-aa9e65187b13" />

4. You will have to wait for the account to be assign, it should appear like this when done.
<img width="584" height="422" alt="image" src="https://github.com/user-attachments/assets/2bb1664b-83c3-481f-9a8c-06eba89030fc" />

5. If you navigate to Active Assignments, you should see the active group with the end time of the timeframe specified.
<img width="1530" height="351" alt="image" src="https://github.com/user-attachments/assets/228dffce-dbc9-443d-bbeb-caa4c140f5fb" />

# References
* [Assign eligibility for a group in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/groups-assign-member-owner)
* [Activate your group membership or ownership in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/groups-activate-roles)
* [Microsoft Entra ID Governance licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals)