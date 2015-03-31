#Part 4
Part 4 will encompass all of the core features of the app.

* UC 1.0 Add Claim
* UC 1.0.2 Add tags to claim
* UC 1.1 Edit Claim
* UC 1.2 Remove Claim
* UC 3.0 Rename Tags
* UC 3.1 Remove Tags
* UC 3.2 Create Tags
* UC 4.0 Add Expense
* UC 4.1 Remove Expense
* UC 4.1.1 Selecting category and currency of expense  
* UC 4.1.2 Automatically flag expense item with completeness indicator
* UC 4.2 Edit Expense
* UC 7.0 Submit Claim

#Part 5

NEW REQUIREMENTS:
- Please document 1 NEW requirement cluster (use-cases, OOA, OOD) and implement that requirement cluster.     ALL PRIOR REQUIREMENTS MUST BE ADDRESSED.
  Implement and document 1 new requirement cluster (group of requirements)!

- Provide the updated textual use cases and user stories for the application.

- Document the behavior of your design for a non-trivial scenario using a UML sequence diagram (e.g., something involving undo/redo and updating of multiple views). The diagrams must be embedded as images in your team wiki.

- Refactoring: Run the JDeodorant tool for suggesting potential refactorings in your design. Consider Implementing the refactorings (as deemed reasonable), and describe some of the refactorings (done and not done) in a separate page in your team wiki. At least 1 reasonable paragraph must be provided on the wiki

- Power Use Estimation:  Try to estimate the power use of your application using the green advisor tool provided in the labs. Describe the output of the tool 1 reasonable paragraph provided on the wiki. The tool database and the the reports it generate should be committed to your git repo.

- Demo Presentation: Provide an engaging live demo. Do not play your demo video with audio. If it has audio, talk over it. Make sure your presentation is LIVE.

- Bonus: Video Demo: Upload a video demo of your application to youtube or another video sharing site (or your own hosting) and embed or link to it from the front page of your wiki. This video is meant to promote your application. Max: 5 minutes

**The evaluation of this project part will also include a component called "relative quality". This is used to differentiate projects that meet the minimum from projects that go "the extra mile".**



Part 5 will add the networking, photo functionality, and approver functionality as well as polishing existing features.  
* UC 1.0.1 Claim Persistence  
* UC 3.3 Quick add tag (time permitting)  
* UC 3.4 Filter Claims by Tag
* UC 6.0 Attach photo receipt
* UC 6.1 View photo receipt
* UC 6.2 Delete photo receipt
* UC 8.0 Return Claim
* UC 8.1 Approve Claim


**Bolded items are already completed, a couple of the listing items have italics where everything is done except for parts that need functionality introduced in Part 5**    

**Expense Claims / Overall**

**US01.01.01**
As a claimant, I want make an expense claim that records my name, a starting date of travel, and an ending date of travel.

**US01.02.01**
As a claimant, I want an expense claim to record one or more destinations of travel and an associated reason for travel to each destination.

**US01.03.01**
As a claimant, I want to view an expense claim and its details.

**US01.04.01**
As a claimant, I want to edit an expense claim while changes are allowed.

**US01.05.01**
As a claimant, I want to delete an expense claim while changes are allowed.

**US01.06.01**
As a claimant, I want entered information to be remembered, so that I do not lose data.

US01.07.01 added 2015-03-23  
As a claimant, I want to attach a geolocation to a destination.  


**Expense Claims / Listing**

**US02.01.01**
As a claimant, I want to list all my expense claims, showing for each claim: the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amounts.

**US02.02.01**
As a claimant, I want the list of expense claims to be sorted by starting date of travel, in order from most recent to oldest, so that ongoing or recent travel expenses are quickly accessible.


US02.03.01 added 2015-03-23  
As a claimant, I want the list of expense claims to have each claim color code by the distance of its first destination geolocation to my home geolocation, so that claims for distant travel can be distinguished from claims for nearby travel.
    


**Expense Claims / Tags**

**US03.01.01**
As a claimant, I want to give an expense claim one or more alphanumeric tags, so that claims can be organized by me into groups.

**US03.02.01**
As a claimant, I want to manage my personal use of tags by listing the available tags, adding a tag, renaming a tag, and deleting a tag.

**US03.03.01**
As a claimant, I want to filter the list of expense claims by tags, to show only those claims that have at least one tag matching any of a given set of one or more filter tags.

**Expense Items / Overall**

**US04.01.01**
As a claimant, I want to make one or more expense items for an expense claim, each of which has a date the expense was incurred, a category, a textual description, amount spent, and unit of currency.

**US04.02.01**
As a claimant, I want the category for an expense item to be one of air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.

**US04.03.01**
As a claimant, I want the currency for an expense amount to be one of CAD, USD, EUR, GBP, CHF, JPY, or CNY.

**US04.04.01**
As a claimant, I want to manually flag an expense item with an incompleteness indicator, even if all item fields have values, so that I am reminded that the item needs further editing.

**US04.05.01**
As a claimant, I want to view an expense item and its details.

**US04.06.01**
As a claimant, I want to edit an expense item while changes are allowed.

**US04.07.01**
As a claimant, I want to delete an expense item while changes are allowed.

**US04.08.01**
As a claimant, I want the entry of an expense item to have minimal required navigation in the user interface.

US04.09.01 added 2015-03-23  
As a claimant, I want to optionally attach a geolocation to an editable expense item, so I can record where an expense was incurred.  


**Expense Items / Listing**

**US05.01.01**  updated 2015-03-23  
As a claimant, I want to list all the expense items for a claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, _whether there is an attached geolocation_, and incompleteness indicator.

**Expense Items / Receipts**

**US06.01.01**
As a claimant, I want to optionally take a single photograph of a receipt and attach the photograph to an editable expense item, so that there is supporting documentation for the expense item in case the physical receipt is lost.

**US06.02.01**
As a claimant, I want to view any attached photographic receipt for an expense item.

**US06.03.01**
As a claimant, I want to delete any attached photographic receipt on an editable expense item, so that unclear images can be re-taken.

**US06.04.01**
As a sysadmin, I want each receipt image file to be under _65536_ bytes in size.

**Expense Claims / Statuses**

**US07.01.01**
As a claimant, I want to submit an expense claim for approval, denoting the claim status as submitted, with no further changes allowed by me to the claim information (except the tags).

**US07.02.01**
As a claimant, I want a visual warning when trying to submit an expense claim when there are fields with missing values or there are any incompleteness indicators on the expense items.

**US07.03.01**
As a claimant, I want a submitted expense claim that was not approved to be denoted by a claim status of returned, with further changes allowed by me to the claim information.

**US07.04.01**
As a claimant, I want a submitted expense claim that was approved to be denoted by a claim status of approved, with no further changes allowed by me to the claim information (except the tags).

**US07.05.01**
As a claimant, I want to see the name of the approver and any comment(s) from the approver on a returned or approved claim.

**Expense Claims / Approval**

**US08.01.01**
As an approver, I want to view a list of all the expense claims that were submitted for approval, which have their claim status as submitted, showing for each claim: the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name.

**US08.02.01**
As an approver, I want the list of submitted expense claims to be sorted by starting date of travel, in order from oldest to most recent, so that older claims are considered first.

**US08.03.01**
As an approver, I want to view all the details of a submitted expense claim.

**US08.04.01**
As an approver, I want to list all the expense items for a submitted claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, and whether there is a photographic receipt.

**US08.05.01**
As an approver, I want to view any attached photographic receipt for an expense item.

**US08.06.01**
As an approver, I want to add a comment to a submitted expense claim, so that I can explain why the claim was returned or provide accounting details for a payment.

**US08.07.01**
As an approver, I want to return a submitted expense claim that was not approved, denoting the claim status as returned and setting my name as the approver for the expense claim.

**US08.08.01**
As an approver, I want to approve a submitted expense claim that was approved, denoting the claim status as approved and setting my name as the approver for the expense claim.

**Expense Claims / Offline**

**US09.01.01**
As a claimant, I want to make and work on expense claims and items while offline, and push application and expense information online once I get connectivity.

**Geolocation**

US10.01.01 added 2015-03-23  
As a claimant, I want to set my home geolocation.

US10.02.01 added 2015-03-23  
As a claimant, I want to specify a geolocation assisted by my mobile device (e.g., GPS) or manually using a map.

US10.03.01 added 2015-03-23  
As a claimant, I want to view any set or attached geolocation using a map.
