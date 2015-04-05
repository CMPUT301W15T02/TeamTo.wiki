| **Use Case ID:** | UC 1.0 |
| --- | --- |
| **NEED TO EDIT WHEN GEOLOCATION USED AS A PART OF DESTINATION** |
| **Use Case Name:** | Add claim |
| **Relates to:** |US01.01.01, US01.02.01, US01.03.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant adds new claim |
| **Trigger:** | Claimant clicks the Add Claim button in the action bar |
| **Preconditions:** | Claimant knows their name, starting date of travel, ending date of travel, destination of travel and associated reason for travel |
| **Postconditions:** | On success, new claim has been created with all of the required information and is listed in the claims list sorted by start date |
| **Normal Flow:** | 1. Claimant clicks "Add claim" button in action bar&nbsp; <br> 2. System prompts claimant to enter the required information&nbsp; <br> 3. System validates that the necessary information has been entered&nbsp; <br> 4. Claimant presses save&nbsp; <br> 5. System sorts claims&nbsp; <br> 6. System takes user to overview screen&nbsp; 
|**Alternative Flows:**| 2a.  <br>1. Claimant presses back before entering anything &nbsp;&nbsp;   <br>2. System does not save claim and returns claimant to previous screen&nbsp;  <br>4a.<br> 1. Claimant presses back <br> 2. System saves the claim&nbsp;<br>3. System returns to previous screen with new claim listed&nbsp;|


| **Use Case ID:** |UC 1.0.1|
| --- | --- |
| **Use Case Name:** | Add claim persistence |
| **Relates to:** | US01.06.01 |
| **Actors:** | Claimant |
| **Goal:** | New claim is saved for later retrieval |
| **Trigger:** | Claimant clicks save on the new claim screen |
| **Preconditions:** | Claimant has entered necessary information for their new claim |
| **Postconditions:** | On success, new claim has been created with all of the inputted information and is listed in the claims list sorted by start date |
| **Normal Flow:** | 1. Claimant clicks "Add claim" button in action bar&nbsp; <br> 2. System prompts claimant to enter the required information&nbsp; <br> 3. System validates that the necessary information has been entered&nbsp; <br> 4. Claimant presses save&nbsp; <br> 5. System sorts claims&nbsp; <br> 6. System takes user to overview screen&nbsp;
|**Alternative Flows:**| 4a.<br> 1. Claimant presses back after entering any information&nbsp;<br> 2. System saves the claim&nbsp;<br>3. System returns to previous screen with new claim listed&nbsp; |


| **Use Case ID:** |UC 1.0.2|
| --- | --- |
| **Use Case Name:** | Add tags to new claim |
| **Relates to:** | US03.01.01 |
| **Actors:** | Claimant |
| **Goal:** | Claimant adds initial (new) tags to new claim |
| **Trigger:** | Claimant clicks the add tag button on the create claim page |
| **Preconditions:** | Claimant has entered necessary information for their new claim |
| **Postconditions:** | On success, new claim has been created with all of the inputted tags and is listed in the claims list sorted by start date |
| **Normal Flow:** | 1. Claimant clicks "Add claim" button in action bar&nbsp; <br> 2. System prompts claimant to enter the required information including tags&nbsp; <br> 3. System validates that the necessary information has been entered&nbsp; <br> 4. Claimant presses save&nbsp; <br> 5. System sorts claims&nbsp; <br> 6. System takes claimant back to their claim list screen&nbsp;
|**Alternative Flows:**| 4a.<br> 1. Claimant presses back <br> 2. System saves the claim&nbsp;<br>3. System returns to previous screen with new claim listed with inputted tags&nbsp;  |



| **Use Case ID:** | UC 1.1 |
| --- | --- |
| **Use Case Name:** | Remove claim |
| **Relates to:** |US01.05.01, US02.01.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant deletes a current claim |
| **Trigger:** | Claimant long clicks a claim in the list |
| **Preconditions:** | Claimant knows the claim that they wish to delete and there is at least one claim listed |
| **Postconditions:** | On success, the claim that was long pressed is removed |
| **Normal Flow:** | 1. Claimant long clicks a claim in the list&nbsp; <br>2. System prompts claimant if they wish to edit or delete&nbsp; <br>3. Claimant selects delete&nbsp;  <br>4. System deletes claim &nbsp;  <br>5. System sorts claims&nbsp;  <br>6. System presents new sorted list&nbsp;  |  



| **Use Case ID:** | UC 1.2 |
| --- | --- |
| ** MIGHT NEED TO INCORPORATE GEOLOCATION CHANGE OF DESTINATION AS AN ALTERNATIVE FLOW OR ANOTHER U.C. ** |
| **Use Case Name:** | Edit claim |
| **Relates to:** |US01.04.01, US02.02.01, US03.01.01, US07.03.01,US07.04.01,US07.05.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant edits an existing claim |
| **Trigger:** | Claimant long clicks a claim in the list |
| **Preconditions:** | Claimant knows the claim they want to edit and the fields they will change |
| **Postconditions:** | On success, existing claim is edited to reflect the new information that the user has entered |
| **Normal Flow:** | 1. Claimant long clicks a claim in the list&nbsp;<br>2. System prompts claimant to edit or delete&nbsp;<br>3. Claimant selects edit&nbsp;<br>4. System shows edit screen&nbsp;<br>5. Claimant edits the fields that need updating&nbsp;<br>6. Claimant hits save in the action bar&nbsp;<br>7. System sorts claims by start date&nbsp;<br>7. System shows overview screen of the claim&nbsp;|
| **Alternative Flows:** | 2a.<br>1. Claimant hits cancel&nbsp;<br>2. System does not do anything&nbsp;<br>5a<br>In step 5 of the normal flow when claimant hits back before changing anything<br>1. System does not save changes&nbsp;<br>2. System returns to previous screen with claim unchanged&nbsp;<br>6a. In step 6 of the normal flow when claimant hits back after changing information<br>1. System saves changes&nbsp;<br>2. System returns to previous screen with updated&nbsp;|
| **Exceptions:** | If claim is submitted or approved and user attempts to make any changes other than tags show a toast indicating it is locked |
| **Includes:** | N/A |
| **Notes and Issues:** | Not sure about what we want for the back functionality here again specifically 6a  |



| **Use Case ID:** | UC 3.0 |
| --- | --- |
| **Use Case Name:** | Rename tags |
| **Relates to:** |US03.02.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant edit existing tags |
| **Trigger:** | Claimant clicks the edit/delete tags button in the settings menu |
| **Preconditions:** | Claimant knows the tags they wish to rename |
| **Postconditions:** | On success, all claims associated with the given edited tags have been updated to reflect new tag |
| **Normal Flow:** | 1. Claimant clicks edit/delete claims button in settings   <br>2. System changes to an edit tag activity  <br>3. Claimant clicks on the tag that they wish to edit  <br>4. System allows user to make changes to tag   <br>5. Claimant clicks back6. System updates tags |




| **Use Case ID:** | UC 3.1 |
| --- | --- |
| **Use Case Name:** | Remove tags |
| **Relates to:** |US03.02.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant deletes existing tags |
| **Trigger:** | Claimant clicks the edit/delete claims button in the settings menu |
| **Preconditions:** | Claimant knows the tags they wish to remove |
| **Postconditions:** | On success, all claims associated with the given tags have had the tag removed and the tag is no longer selectable |
| **Normal Flow:** | 1. Claimant clicks edit/delete claims button in settings&nbsp;<br>2. System changes to an edit tag activity&nbsp;<br>3. Claimant long clicks on tag they wish to delete&nbsp;<br>4. System prompts the user to delete or cancel&nbsp;<br>5. Claimant clicks delete&nbsp;<br>6. System removes tag&nbsp;|
| **Alternative Flows:** | 2a.<br>1. Claimant presses back before entering anything &nbsp;&nbsp;<br>2. System simply returns to previous screen&nbsp;<br>5a.<br>1. Claimant presses back or cancel &nbsp;&nbsp;<br>2. System does not delete tag&nbsp;|
| **Exceptions:** | N/A |
| **Includes:** | N/A |
| **Notes and Issues:** | &nbsp;  |  



| **Use Case ID:** | UC 3.2 |
| --- | --- |
| **Use Case Name:** | Create tags |
| **Relates to:** |US03.02.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant creates new tags |
| **Trigger:** | Claimant selects "Manage Tags" option in the Settings menu |
| **Preconditions:** | Claimant knows the tags they wish to add |
| **Postconditions:** | On success, new tag choices will appear |
| **Normal Flow:** | 1. Claimant selects "Manage Tags" option in the Settings menu&nbsp;<br>2. System changes to a Tag Manager activity&nbsp;<br>3. Claimant clicks the "add tag" button&nbsp;<br>4. System prompts user to add a tag&nbsp;<br>5. Claimant enters the name of the new tag&nbsp;<br>6. System adds tag to the list of tags&nbsp;|
| **Alternative Flows:** | 2a.<br>1. Claimant presses back before entering anything &nbsp;  <br>2. System returns to previous screen&nbsp;<br>  5a.<br>1. Claimant presses back before entering anything &nbsp;  <br>2. System does not save new tag&nbsp;|
| **Exceptions:** | N/A |
| **Includes:** | N/A |
| **Notes and Issues:** | &nbsp; |



| **Use Case ID:** | UC 3.3 |
| --- | --- |
| **WE DON'T HAVE THIS FUNCTIONALITY...** |
| **Use Case Name:** | Quick add tag |
| **Relates to:** |US03.02.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant creates a new tag |
| **Trigger:** | Claimant clicks on the tags in the edit/create claim view |
| **Preconditions:** | Claimant knows the tag(s) they wish to add |
| **Postconditions:** | On success, a new tag is created that the claimant can use |
| **Normal Flow:** | 1. Claimant clicks on the edit text box at bottom of dialog&nbsp;<br>2. Claimant types in new tag&nbsp;<br>3. Claimant presses "Add" button&nbsp;<br>4. System adds the tag to the available list&nbsp;<br>5. Claimant selects tag&nbsp;<br>6. Claimant hits back&nbsp;<br>7. System adds tag to claim&nbsp;|
| **Alternative Flows:** | 2a.<br>1. Claimant presses back before entering anything &nbsp;&nbsp;<br>2. System simply returns to previous screen&nbsp;|
| **Exceptions:** | N/A |
| **Includes:** | UC 1.1 |
| **Notes and Issues:** | &nbsp; |  


| **Use Case ID:** | UC 3.4 |
| --- | --- |
| **Use Case Name:** | Filter claims by tags |
| **Relates to:** |US03.03.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant filters claims |
| **Trigger:** | Claimant clicks the filter button in the action bar |
| **Preconditions:** | There is at least one claim, there are tags attached to the claims |
| **Postconditions:** | On success, list of claims is filtered by the user selected tags |
| **Normal Flow:** | 1. Claimant clicks "Filter claim" button in action bar&nbsp; <br> 2. System prompts claimant to select the tags to filter by&nbsp; <br> 3. System removes claims from view that do not have the necessary tags&nbsp; 


| **Use Case ID:** | UC 4.0 |
| --- | --- |
| **Use Case Name:** | View expenses |
| **Relates to:** |US04.05.01, US05.01.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant wants to view list of expense of an existing claim. |
| **Trigger:** | Claimant clicks on a claim on the claim view screen |
| **Preconditions:** | Claimant has created a claim and knows the claim they want to view the corresponding expenses. |
| **Postconditions:** | On success, a view of expenses will be visible.|
| **Normal Flow:** | 1. Claimant clicks on a claim in the claim list view. &nbsp;<br>2. System find corresponding list of expenses. &nbsp;<br>3. Claimant is taken to an overview of the claim and its expenses. &nbsp;|
| **Alternative Flows:** | N/A |
| **Exceptions:** | N/A |
| **Includes:** | Applies to claims that are either in progress, submitted, approved, or returned |  



| **Use Case ID:** | UC 4.1 |
| --- | --- |
| **Use Case Name:** | Add expense |
| **Relates to:** |US04.01.01, US04.02.01,US04.03.01, US04.04.01, US04.08.01,US05.01.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant adds new expense to claim |
| **Trigger:** | Claimant clicks the Add Expense button in the action bar of the claim view screen |
| **Preconditions:** | Claimant has created a claim and knows the claim they want to add the expense to. Claimant knows the info about the expense that they wish to add. |
| **Postconditions:** | On success, new expense is added to a claim |
| **Normal Flow:** | 1. Claimant clicks "Add expense" button in action bar&nbsp;<br>2. System prompts claimant to enter the required information&nbsp;<br>3. System validates that the necessary information has been entered (Photo Receipt is optional)&nbsp;<br>4. Claimant presses save and is taken back to claim overview&nbsp;|
| **Alternative Flows:** | 2a.<br>1. Claimant presses back before entering anything &nbsp;&nbsp;<br>2. System saves new, empty expense and returns to claim overview&nbsp;<br>4a. In step 4 of the normal flow if the claimant presses back <br>1. System saves the expense&nbsp;<br>2. System returns to previous screen with new expense added&nbsp;|
| **Exceptions:** | If claim is already approved, then new expenses cannot be added. |
| **Includes:** | N/A |
| **Notes and Issues:** | Don't know yet whether or not empty new claim should be automatically saved. |



| **Use Case ID:** | UC 4.1.1 |
| --- | --- |
| **Use Case Name:** | Selecting category and currency of expense |
| **Relates to:** |US04.01.01, US04.02.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant chooses a category and currency for the expense |
| **Trigger:** | Claimant clicks the Add Expense button in the action bar of the claim view screen, can view drop-down menus (spinners) for category and currency. |
| **Preconditions:** | Claimant has created a claim and knows the claim they want to add the expense to. Claimant knows what category and currency to choose for the expense. |
| **Postconditions:** | On success, new expense is added to a claim, saved category and currency choice |
| **Normal Flow:** | 1. Claimant clicks "Add expense" button in action bar&nbsp;<br>2. System prompts claimant to enter required information, and select a category and currency from their drop-down menus. &nbsp;<br>3. System validates that the necessary information has been entered&nbsp;<br>4. Claimant presses save and is taken to an overview of the claim&nbsp;|
| **Alternative Flows:** | Same as UC 4.1 |
| **Exceptions:** | N/A |
| **Includes:** | UC 4.1 |  



| **Use Case ID:** | UC 4.1.2 |
| --- | --- |
| **Use Case Name:** | Flag new expense item with incompleteness indicator |
| **Relates to:** |US04.01.01, US04.02.01|
| **Actors:** | Claimant |
| **Goal:** | After Claimant adds new expense, a flag of incompleteness will be viewed|
| **Trigger:** | Claimant clicks the Add Expense button in the action bar of the claim view screen,  Claimant knows the info about the expense that they wish to add. |
| **Preconditions:** | Claimant has created a claim and knows the claim they want to add the expense to. Claimant knows knows the info about the expense that they wish to add.  |
| **Postconditions:** | On success, new expense is added to a claim, flag on incompleteness will show up next to the new expense added. |
| **Normal Flow:** | 1. Claimant clicks "Add expense" button in action bar&nbsp;<br>2. System prompts claimant to enter required information. &nbsp;<br>3. System validates that the necessary information has been entered&nbsp;<br>4. Claimant fills in check box if expense is complete for self-reference&nbsp;<br>5. Claimant presses save and is taken to an overview of the claim&nbsp;<br>6. New expense added shows "Complete" next to it.  |
| **Alternative Flow:** | 4a. Claimant does not fill in completeness check box for self-reminder.&nbsp;<br>5. Claimant presses save and is taken to an overview of the claim&nbsp;<br>6. New expense added shows "Incomplete" next to it.  |
| **Exceptions:** | N/A |
| **Includes:** | UC 4.1 |
| **Notes and Issues:** | Depending on the implementation the back functionality may need to be fixed. |


| **Use Case ID:** | UC 4.2 |
| --- | --- |
| **Use Case Name:** | Remove expense |
| **Relates to:** |US04.07.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant removes expense |
| **Trigger:** | Claimant long clicks on expense in list |
| **Preconditions:** | Claim is either "in progress" or "submitted". Claimant knows the information they wish to change. |
| **Postconditions:** | On success, expense is removed |
| **Normal Flow:** | 1. Claimant long clicks on the expense in the list&nbsp;<br>2. System prompts claimant whether they wish to delete their expense&nbsp;<br>3. Claimant selects "Yes"&nbsp;<br>4. System deletes the expense and updates the view&nbsp;|
| **Alternative Flows:** | 3a.<br>1. Claimant selects "No"&nbsp;<br>2. System does not delete expense&nbsp;|
| **Exceptions:** | If claim is already approved, then existing expenses cannot be deleted. |
| **Includes:** | N/A |
| **Notes and Issues:** | &nbsp; |


| **Use Case ID:** | UC 4.3 |
| --- | --- |
| **Use Case Name:** | Edit expense |
| **Relates to:** |US04.05.01, US04.06.01,US05.01.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant edits expense |
| **Trigger:** | Claimant clicks on the expense in the list |
| **Preconditions:** | Claim is either "in progress" or "submitted". Claimant knows the information they wish to change |
| **Postconditions:** | On success, expense is edited |
| **Normal Flow:** | 1. Claimant clicks on the expense in the list&nbsp;<br>2. Claimant edits the various fields&nbsp;<br>3. Claimant presses save and is taken to an overview of the claim&nbsp;|
| **Alternative Flows:** | 3a.<br>1. Claimant presses back before entering anything &nbsp;<br>2. System does not edit expense and returns to claim overview&nbsp;|
| **Exceptions:** | If claim is already approved, then existing expenses cannot be edited. |
| **Includes:** | N/A |
| **Notes and Issues:** | Depending on the implementation the back functionality may need to be fixed. |


| **Use Case ID:** | UC 6.0 |
| --- | --- |
| **Use Case Name:** | Attach photo receipt |
| **Relates to:** |US06.01.01,US06.04.01|
| **Actors:** | Claimant |
| **Goal:** | Photo of receipt attached to an expense |
| **Trigger:** | Claimant clicks the photo icon in create/edit expense view |
| **Preconditions:** | Claim is editable, claimant has a camera or has the picture in local memory |
| **Postconditions:** | On success, a photo is attached to the associated expense |
| **Normal Flow:** | 1. Claimant clicks "Attach Receipt" button&nbsp;<br>2. System launches camera app&nbsp;<br>3. Claimant takes photo&nbsp;<br>5. Claimant accepts the photo&nbsp;<br>6. System attaches photo to expense&nbsp;|
| **Alternative Flows:** | 3b. The photo has already been taken<br> 1. Claimant clicks "View Receipt"&nbsp; <br>2. System shows a dialog containing the photo&nbsp;<br>3. Claimant can view photo&nbsp;<br>4b. The claimant cancels<br>1. Claimant presses back or cancel&nbsp;<br>2. System does not update button or attach photo&nbsp;|
| **Exceptions:** | If photo is too large it's automatically compressed |
| **Includes:** | N/A |
| **Notes and Issues:** | &nbsp; |



| **Use Case ID:** | UC 6.1 |
| --- | --- |
| **Use Case Name:** | View photo receipt |
| **Relates to:** |US06.02.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant views the photo receipt |
| **Trigger:** | Claimant clicks the photo icon in expense view |
| **Preconditions:** | Claimant has attached a picture to the expense |
| **Postconditions:** | N/A |
| **Normal Flow:** | 1. Claimant clicks photo icon&nbsp;<br>2. System presents view of the attached photo&nbsp;|
| **Alternative Flows:** | N/A |
| **Exceptions:** | N/A |
| **Includes:** | N/A |
| **Notes and Issues:** | &nbsp; |



| **Use Case ID:** | UC 6.2 |
| --- | --- |
| **Use Case Name:** | Delete photo receipt |
| **Relates to:** |US06.03.01|
| **Actors:** | Claimant |
| **Goal:** | Claimant deletes photo associated with expense |
| **Trigger:** | Claimant clicks the photo icon |
| **Preconditions:** | Claimant has attached a picture to the expense |
| **Postconditions:** | N/A |
| **Normal Flow:** | 1. Claimant clicks on "View reciept"&nbsp;<br>2. Dialog pops up&nbsp;<br>3. Claimant selects delete&nbsp;<br>4. System deletes photo&nbsp;|
| **Alternative Flows:** | N/A |
| **Exceptions:** | N/A |
| **Includes:** | N/A |
| **Notes and Issues:** | &nbsp; |



| **Use Case ID:** | UC 7.0 |
| --- | --- |
| **Use Case Name:** | Submit Claim |
| **Relates to:** |US07.01.01,US07.02.01|
| **Actors:** | Claimant, Approver |
| **Goal:** | Claimant submits existing claim |
| **Trigger:** | Claimant clicks the submit claim button in settings |
| **Preconditions:** | Claimant knows the claim they wish to submit, a claim has already been created |
| **Postconditions:** | On success, the claim is updated to submitted. As well, no further changes are allowed to the claim. The claim is also sent to Approver for approval |
|**Normal Flow:** |  1. Claimant clicks submit claim button in action bar dropdown&nbsp;  <br>2. System prompts dialog that asks user if they are sure &nbsp;  <br>3. Claimant clicks on "yes/submit"&nbsp;  <br>4. System changes status to submitted and locks the claim from edits&nbsp;  <br>5. System sends the claim to an approver to be approved&nbsp;|
|**Alternative Flows:**  |<br>2a. If the claim is incomplete  <br> 1. System warns user that Claim is incomplete&nbsp;  <br>2. Continue at 3&nbsp;  

| **Use Case ID:** | UC 8.0 |
| --- | --- |
| **Use Case Name:** | Return claim |
| **Relates to:** |US08.07.01, US08.06.01, US08.09.01|
| **Actors:** | Approver, Claimant |
| **Goal:** | Approver returns claim to claimant |
| **Trigger:** | Approver clicks the return button in the action bar |
| **Preconditions:** | Approver has received a claim from the claimant |
| **Postconditions:** | On success, the claim is updated to returned. The claim is sent to the claimant so they can make further changers |
|**Normal Flow:** |  1. Approver clicks return claim button in action bar dropdown&nbsp;  <br>2. System prompts dialog that asks approver to enter a comment &nbsp;  <br>3. Approver types in comment and hits "send"&nbsp;  <br>4. System changes status to returned&nbsp;  <br>5. System sends the claim to the claimant with the approvers name and comments&nbsp;|
| **Alternative Flows:** | N/A |
| **Exceptions:** | If user is both the claimant and informant then send a toast that they cannot return their own claims |
| **Includes:** | N/A |


| **Use Case ID:** | UC 8.1 |
| --- | --- |
| **Use Case Name:** | Approve claim |
| **Relates to:** |US08.08.01, US08.06.01|
| **Actors:** | Approver, Claimant |
| **Goal:** | Approver approves claim |
| **Trigger:** | Approver clicks the approve button in the action bar |
| **Preconditions:** | Approver has received a claim from the claimant |
| **Postconditions:** | On success, the claim is approved. The claimant is informed that the claim has been approved |
|**Normal Flow:** |  1. Approver clicks approve claim button in action bar dropdown&nbsp;  <br>2. System prompts dialog that asks approver to enter a comment &nbsp;  <br>3. Approver types in a comment and hits "send"&nbsp;  <br>4. System changes status to approved&nbsp;  <br>5. System tells the claimant that the claim has been approved and gives the approvers name and comments &nbsp;|
| **Alternative Flows:** | N/A |
| **Exceptions:** | If user is both the claimant and informant then send a toast that they cannot return their own claims |
| **Includes:** | N/A |

| **Use Case ID:** | UC 8.2 |
| --- | --- |
| **Use Case Name:** | View claims |
| **Relates to:** |US08.01.01, US08.02.01|
| **Actors:** | Approver |
| **Goal:** | Approver views claims needing approval |
| **Trigger:** | Approver presses view submitted claims |
| **Preconditions:** | Approver has network access |
| **Postconditions:** | On success, approver views claims |
|**Normal Flow:** |  1. Approver logs in as an approver&nbsp;  <br>2. System system displays claims sorted by start date from oldest to newest&nbsp;|

| **Use Case ID:** | UC 8.3 |
| --- | --- |
| **Use Case Name:** | View specific claim |
| **Relates to:** |US08.03.01,US08.04.01|
| **Actors:** | Approver |
| **Goal:** | Approver views claim overview |
| **Trigger:** | Approver clicks the claim they wish to view |
| **Preconditions:** | There is at least one submitted claim |
| **Postconditions:** | On success, the approver views the details of the claim |
|**Normal Flow:** |  1. Approver clicks claim in the list of claims&nbsp;  <br>2. System displays the claim with relevant expense items listed &nbsp;  <br>3. Approver clicks on relevant expense items they wish to view&nbsp;  <br>4. System presents a view showing relevant details for that expense |
| **Includes:** | UC 8.2 |

| **Use Case ID:** | UC 8.4 |
| --- | --- |
| **Use Case Name:** | View photo for submitted claim |
| **Relates to:** |US08.05.01|
| **Actors:** | Approver |
| **Goal:** | Approver views photo receipt for expense item |
| **Trigger:** | Approver clicks thumbnail of photo in expense view |
| **Preconditions:** | Approver has received a claim, claim has an expense with an attached photo |
| **Postconditions:** | On success, the photo receipt is viewed |
|**Normal Flow:** |  1. Approver clicks thumbnail of photo in the expense view&nbsp;  <br>2. System presents image of the photo &nbsp; |
| **Includes:** | UC 8.2, UC 8.3 |

| **Use Case ID:** | UC 9.0 |
| --- | --- |
| **Use Case Name:** | Push to the cloud |
| **Relates to:** | US09.01.01 |
| **Actors:** | Claimant, Approver |
| **Goal:** | Users offline work will be pushed to the cloud |
| **Trigger:** | User gets some sort of internet connection |
| **Preconditions:** | User has been offline |
| **Postconditions:** | On success, data has been pushed to the cloud |
|**Normal Flow:** |  1. System gains internet access&nbsp;  <br>2. System saves data to the cloud &nbsp; |
  

| **Use Case ID:** | UC 10.0 |
| --- | --- |
| **Use Case Name:** | Add geolocation to expense |
| **Relates to:** | US04.09.01, 10.02.01, 10.03.01 |
| **Actors:** | Claimant |
| **Goal:** | Geolocation added to expense |
| **Trigger:** | Claimant clicks add geolocation button |
| **Preconditions:** | Expense is editable |
| **Postconditions:** | On success, expense has an attached geolocation |
|**Normal Flow:** |  1. Claimant clicks add geolocation button in expense view &nbsp;  <br>2. System prompts user with map &nbsp;  <br>3. Claimant long presses on map to select geolocation &nbsp;  <br>4. Claimant presses save &nbsp;  <br>5. System saves geolocation &nbsp;|

| **Use Case ID:** | UC 10.1 |
| --- | --- |
| **Use Case Name:** | Add geolocation to destination |
| **Relates to:** | US01.07.01, 10.02.01, 10.03.01 |
| **Actors:** | Claimant |
| **Goal:** | Geolocation added to expense |
| **Trigger:** | Claimant clicks add geolocation button |
| **Preconditions:** | Expense is editable |
| **Postconditions:** | On success, expense has an attached geolocation |
|**Normal Flow:** |  1. Claimant clicks add geolocation button in expense view &nbsp;  <br>2. System prompts user with map &nbsp;  <br>3. Claimant long presses on map to select geolocation &nbsp;  <br>4. Claimant presses save &nbsp;  <br>5. System saves geolocation &nbsp;|

| **Use Case ID:** | UC 10.2 |
| --- | --- |
| **Use Case Name:** | Add home geolocation |
| **Relates to:** | US10.01.01, 10.02.01, 10.03.01 |
| **Actors:** | Claimant |
| **Goal:** | Geolocation added to user |
| **Trigger:** | Claimant clicks add home geolocation button |
| **Preconditions:** | Claimant at home screen |
| **Postconditions:** | On success, user has an attached geolocation |
|**Normal Flow:** |  1. Claimant clicks add geolocation button in claim list view &nbsp;  <br>2. System prompts user with map &nbsp;  <br>3. Claimant long presses on map to select geolocation &nbsp;  <br>4. Claimant presses save &nbsp;  <br>5. System saves home geolocation &nbsp;|