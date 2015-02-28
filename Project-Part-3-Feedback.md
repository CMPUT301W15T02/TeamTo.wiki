# OOA -- Good (2/3)
  * The model, view, and controller classes are very nicely identified
  * looks like you have the entities you need
  * smells mvcish
  * you are missing the relationship between the models and views. The views need to be updated when the model changes, and this flow of information doesn't pass through the controller. (Observer pattern) Currently your views don't know about the models. Once you change this, the filter method may not belong in the controller, but rather the view only (unless the controller changes the model to fit the filter criteria and the view sees the change through the model). 
  * the views should show the reference to the controllers within the class diagram since you are using strong association links.
  * your claim and expense controllers seem to be lacking functionality. Especially the expense controller which only has a getter? Will getters be needed once the views see the models?
  * Do you have to login through the network to get into the app? what about offline editing?
  * a good start!

# Responding to Feedback -- Excellent (1/1)
  
# Summary -- (3/4)