

| **Use Case ID:** | UC 7.0 |
| --- | --- |
| **Use Case Name:** | Submit Claim |
| **Created By:** | Kyle Carlstrom | **Last Updated By:** | &nbsp; |
| **Date Created:** | February 9, 2015 | **Last Revision Date:** | &nbsp; |
| **Actors:** | Claimant |
| **Goal:** | Claimant submits existing claim |
| **Trigger:** | Claimant clicks the submit claim button in settings |
| **Preconditions:** | Claimant knows the claim they wish to submit, a claim has already been created |
| **Postconditions:** | On success, the claim is updated to submitted. As well, no further changes are allowed to the claim. |
| **Normal Flow:** | 
1. Claimant clicks submit claim button in action bar dropdown&nbsp;
2. System prompts dialog that asks user if they are sure &nbsp;
3. Claimant clicks on "yes/submit"&nbsp;
4. System changes status to submitted and locks the claim from edits&nbsp;
5. System sends the claim to an approver to be approved&nbsp;|
| **Alternative Flows:** | 
2a. If the claim is incomplete
1. System warns user that Claim is incomplete&nbsp;
2. Continue at 3&nbsp;
3a.
1. Claimant presses back or cancel &nbsp;&nbsp;
2. System does not submit claim&nbsp;
 |
| **Exceptions:** | N/A |
| **Includes:** | N/A |
| **Notes and Issues:** | &nbsp; |