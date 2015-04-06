Consolidated threading from different activities to all happen in the mainManager. For threads that would affect the UI, made use of the callback pattern by passing in a reference to the handler for that activity.   [Commit](https://github.com/CMPUT301W15T02/TeamTo/commit/244e1e82f243f758b6fd37d93d2f752537f4545c)

Removed code that was eventually found to be unnecessary. [Commit](https://github.com/CMPUT301W15T02/TeamTo/commit/dfa2692b7954239cf5e1e8cd4a8a763d67cb7f42)


Split the different classes into separate modules to make it easy to find a particular class.

### **JDeodorant**

**God Class:**  
Claim:
Suggestions were to pull out things such as comments, listeners, status, claim name. This seemed unreasonable as these are attributes of the claim. Pulling out status could be a reasonable change (making different types for each status) however there was overlapping responsibilities between these so we decided not to do anything.

User:
Wanted both tags and type moved out of the class, this seemed unreasonable as user is a class without many attributes and responsibilities.

**Long Method:**
Many of the suggestions were to break down any methods involving dialogs; however, this left the method with only a line or two of code which was calling the extracted method. This seemed to make for spaghetti code so we decided not to implement in these cases.

ClaimantClaimListAdapter:
Suggested we pull out the currency formatting method. This seemed reasonable as the adapter did have a fairly long method and this had a clear role so we went through with the changes. [Commit](https://github.com/CMPUT301W15T02/TeamTo/commit/8a55b9dc635bcbb8751036f2b6ce386fb9a7dc86)

**Type Checking:**
Suggested we split up onOptionsItemSelected which didn't seem to make any sense so we did not do the suggestions.

Suggested we make different classes for each claim based on status. This seems reasonable however it ended up introducing many bugs that we did not have time to fix.

**Feature Envy:**
Thought dialogs should be set in the controller. This seemed unreasonable because dialogs are clearly part of the view.

Most of the other suggestions would have violated MVC.