## **Currently:**
* **Claims:**    
-Need to check start date <= end date  
**Comment:** So what exactly were you thinking? For example if they change the end date to before the start date do we just start adjusting the start date or do we just not make the changes?  
-Can add expenses to a submitted claim    
**Fixing currently**
-Should be able to create a new tag when initially making a claim instead of just from "manage tags" option in first activity? 
**Answer:** the way the dialog is set up is with a fixed array so it doesn't support adding on the fly. While it is something we could do it is not in the specifications so I just dropped it.

* **Expenses:**    
-Need to check start date of claim <= expense date <= end date of claim    
-Need to add functionality to deleting expenses from a claim  
**Answer:** this exists already, try long clicking an expense item in the list.  
-When listing expenses in a claim, need to display incompleteness indicator & photographic receipt as per US 05.01.01?    
-If we edit an expense and press the back button it saves automatically.  I know we've discussed this but I think this may be a bad thing because, say you go to edit an expense and change a bunch of stuff then realize "oh wait, I didn't want to make these changes after all!", so you press back but BAM everything is overwritten anyways.  I just think it's bad because a) that's annoying and b) we already have a very clear SAVE button at the top.  Maybe just save expense edits if user closes app abruptly etc. & not on back button press????  
**Answer:** this has been discussed a lot and might be something we add later but right now to do MVC we need to do changes in place. A solution to this would be to make an exact copy of the expense and save it and if the user presses cancel then we save the previous values. The thing is at this point I don't see why we don't just have save/cancel header? Again though, this is something that can be added if we have time.

