| 05.01 RequestFollow |   |  
| --- | --- |
| Actors | User |  
| Goal | User finds another user and sends out a follow request to this user |  
| Trigger | User clicks the add button in Friends page |  
| Precondition | User knows the user’s id he or she wants to follow. |  
| Postcondition | None |  
| Basic Flow | 1 User clicks the add button in Friends page |  
|     | 2 System prompts the user to input the user id |  
|     | 3 User types the user’s id he/she wants to follow |  
|     | 4 User clicks the add button in Add Friend’s page |  
|      | 5 System sends out a follow request to the user that has the user id |  
| Exceptions | 4 User is offline |
|    | 4.1 System will send the request when it goes online |
|        | 5 If the user id typed in is not matching to any user or user |  
|     | 5.1 System returns an error saying "no such a user |
| Qualities | The user who receives the request should have the exact user id. |  
| Constraints | None |  
| Extends |    |
| Related Artifacts | US 5.01   |
| Notes |    |


| 05.02 PermitFollow |    |  
| --- | --- |  
| Actors | User |   
| Goal | User gives the permission to another user to follow or declines the follow request |      
| Trigger | User clicks the request button in Friends page. |     
| Precondition | None |    
| Postcondition | System shows a list of requests sent out from different users |   
| Basic Flow | 1 User clicks the request button in Friends page |       
|    | 2 System lists all the requests sent out from different users |     
|    | 3 User clicks the accept button besides the request from one user |   
|    | 4 System saves the user id into the local File "Friends" |  
|    | 5 System allows the user(who sent the request) to keep track of user’s habits, habits’ statues and most recent event of each habit |        
|    | 6 System removes the request from request list |         
|     | 7 User clicks the decline button besides the request from one user |          
|    | 8 System removes the request from request list |         
| Exceptions | 2 No one sends a request to user or user is offline| 
|     | 2.1 System shows no users |       
| Qualities | None |       
| Constraints | None |   
| Extends |    |   
| Related Artifacts | US 5.02, US 7.01   |  
| Notes |    |  

    
| 05.03 ViewFriendHabits |    |
| --- | --- |        
| Actors | User, other following users |       
| Goal | User can see a list of habits statues of the following users |          
| Trigger | User clicks the Friend button in Main. |         
| Precondition | None |         
| Postcondition | System shows a list |         
| Basic Flow | 1 User clicks the Friend button in Main |        
|    | 2 Systems lists the habit statues and most recent event of the following user and they are ordered by users’ id then habit title |        
| Exceptions | 2 User does not follow any user or user is offline |
|     | 2.1 System lists nothing on the screen |          
| Qualities |     |         
| Constraints | None |    
| Extends |    |    
| Related Artifacts | US 5.03   |   
| Notes |    |      
