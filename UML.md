![UML Diagram](https://github.com/CMPUT301W15T02/TeamTo/blob/master/doc/UML/TeamToUMLv2.png)
      
    
Our design uses Active MVC where the view is updated by the model and the model is manipulated by a controller. We achieved this pattern by making use of the Observer/Observable relationship.    
  
  
This design is likely to change slightly, adding a user manager and a ClaimsManager that will be responsible for loading and saving their respective objects to local storage and the network.