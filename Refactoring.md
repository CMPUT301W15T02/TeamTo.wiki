** Must include at least one paragraph on changes made / not made using JDeoderant**

Consolidated threading from different activities to all happen in the mainManager. For threads that would affect the UI, made use of the callback pattern by passing in a reference to the handler for that activity.   [Commit](https://github.com/CMPUT301W15T02/TeamTo/commit/244e1e82f243f758b6fd37d93d2f752537f4545c)  


Split the different classes into separate modules to make it easy to find a particular class.