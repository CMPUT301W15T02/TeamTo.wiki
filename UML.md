![UML Diagram](https://github.com/CMPUT301W15T02/TeamTo/blob/master/doc/UML/TeamToUMLv2.png)
      
    
Our design uses Active MVC where the view is updated by the model and the model is manipulated by a controller. We achieved this pattern by using an observer pattern, utilizing a custom Listener interface. 

Our design also utilizes the singleton design pattern to make it easier to pass things from activity to activity.

For the threading, we utilized a callback pattern when the UI thread was being updated by passing a handler into the thread that would then update the UI.