Use Cases

|01.01 AddHabit|   |
| --- | --- |
| Actors | User |
| Goal | Add a new habit |
| Trigger | User clicks on add habit button |
| Precondition | None |
| Postcondition | new habit is displayed in the list |
| Basic Flow | 1. user tells system that they wish to add a new habit |
|            | 2. system prompts user to enter the habit details |
|            | 3. user enters the habit details |
|            | 4. systems returns to main screen |
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |
    
     
| 01.02 ViewHabitDetail |    |
| --- | --- |
| Actors | User |
| Goal | to view the details of a habit |
| Trigger | user clicks on the habit |
| Precondition | there is an existing habit | 
| Postcondition | habit details are displayed |
| Basic Flow | 1. user tells system that they wish to view a habit |
|            | 2. system takes user to the detailed habit screen |
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |
   
    
| 01.03 EditHabit |    |
| --- | --- |
| Actors | User |
| Goal | to modify the details of a habit |
| Trigger | user clicks on edit habit button |
| Precondition | there is an existing habit |
| Postcondition | habit displays new details |
| Basic Flow | 1. user tells system they wish to edit a habit |
|            |2. system prompts user to edit the details of the habit, with cirrent details prepopulated. |
|    | 3. user changes the details that they want changed. |
|    | 4. system returns to main screen |
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |
   
    
| 01.04 DeleteHabit |   |
| --- | --- |
| Actors | User |
| Goal | to delete an existing habit |
| Trigger | user clicks on the delte button |
| Precondition | there is an existing habit |
| Postcondition | the habit is no longer displayed |
| Basic Flow | 1. user tells system they wish to delete a habit |
|   | 2. system asks user to confirm deletion |
|   | 3. system returns user to main screen |
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |
  
    
| 01.05 ViewHabitList |   |
| --- | --- |
| Actors | User |
| Goal | to view the lis of habits |
| Trigger |    | 
| Precondition | there are existing habits |
| Postcondition | the habits are displayed |
| Basic Flow | 1. user opens app |
|    | 2. system shows main screen |
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |
  
   
| 02.01 AddHabitEvent |    |
| --- | --- |
| Actors | User |  
| Goal | User creates HabitEvent |  
| Trigger | User selects AddHabbitEvent | 
| Precondition | There is an existing Habit. | 
| Postcondition | An existing Habit has a new HabitEvent, which has a name, the habit being done and other optional properties. |
| Basic Flow |  1 User tells System that they want a new HabitEvent |
|   | 2 System displays AddHabitEvent screen and prompts User for Name, HabitType, Comment(optional), and Photograph(optional). |
|   | 3 User enters Name(required), HabitType(required), Comment(optional), and Photograph(optional). | 
|    | 4 System adds HabitEvent to HabitHistory, which the Event is also linked to HabitType. | 
|   | 5 System brings User to HabitHistory |
| Exceptions |  1 There is no HabitType to assign HabitEvent to. |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |
    
   
| 02.02 ViewHabitEventDetail |   |
| --- | --- |
| Actors | User | 
| Goal | User looks at HabitEvent details | 
| Trigger | User selects HabitEvent in HabitHistory |  
| Precondition | There is an existing Habit and an existing HabitEvent. | 
| Precondition | HabitEvent details are displayed | 
| Basic Flow | 1 User selects HabitEvent | 
|    | 2 System grabs HabitEvent details and displays it on screen | 
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |
  

| 02.03 DeleteHabitEvent |     | 
| --- | --- |
| Actors | User |  
| Goal | User deletes a HabitEvent | 
| Trigger | User selects DeleteHabitEvent | 
| Precondition | There is an existing Habit and an existing HabitEvent, User knows which HabitEvent to delete, HabitEvent that is going to be deleted exists. |  
| Postcondition | HabitEvent is removed from HabitHistory. | 
| Basic Flow | 1 User selects HabitEvent |  
|    | 2 User selects DeleteHabitEvent |  
|    | 3 System removes HabitEvent from HabitHistory | 
|    | 4 System displays updated HabitHistory without deleted HabitEvent |
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |   

  
| 03.01 Login |     |
| --- | --- |
| Actors | User |  
| Goal | User creates HabbitRabbit identifier |  
| Trigger | User installs and opens HabbitRabbit app for the first time |  
| Precondition | None |
| Postcondition | User has unique identifier which is saved on their phone as long as the app is extant | 
| Basic flow | 1 System displays login screen and prompts User for username | 
|   | 2 User enters username | 
|    | 3 System checks that the username is not taken | 
|    | 4 System saves username for this device and brings User to Main | 
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |

   
| 04.01 ViewHistory |   |  
| --- | --- |
| Actors | User |  
| Goal | User views a list of past habit events |  
| Trigger | User selects History option |  
| Precondition | None | 
| Postcondition | Habit history is displayed |  
| Basic flow | 1 User selects History option | 
|      | 2 System lists all habit events |
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |   

   
| 04.02 FilterHistory |    | 
| --- | --- |
| Actors | User |  
| Goal | System displays all habit events matching a certain habit type |  
| Trigger | User selects Search option in Habit History |    
| Precondition | User knows which habit type they are searching for |   
| Postcondition | Filtered habit history is displayed |  
| Basic flow | 1 User selects History option | 
|   | 2 System lists all habit events |  
|   | 3 User selects Search option | 
|    | 4 System prompts user to enter a keyword or select a habit type from list |   
|    | 5 User selects habit type from list of types |  
|    | 6 System presents list of all habit events matching that type |  
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    | 
  

| 04.03 SearchHistory |   |  
| --- | --- |
| Actors | User |   
| Goal | System displays all habit events with a certain keyword in their comment |   
| Trigger | User selects Search option in Habit History |   
| Precondition | User knows keyword they are looking for |  
| Postcondition | Habit events with a matching comment are displayed |  
| Basic flow | 1 User selects History option |  
|   | 2 System lists all habit events |  
|    | 3 User selects Search option |  
|    | 4 System prompts user to enter a keyword or select a habit type from list |   
|    | 5 User submits a keyword |   
|   | 6 System presents list of all habit events with a comment matching the keyword |  
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |

| 05.01 RequestFollow |   |  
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
| Exceptions | 5 If the user id typed in is not matching to any user. |  
| Qualities | The user who receives the request should have the exact user id. |  
| Constraints | None |  
| Extends |    |
| Related Artifacts |    |
| Notes |    |


| 05.02 PermitFollow |    |    
| Actors | User |   
| Goal | User gives the permission to another user to follow or declines the follow request |   
| Trigger | User clicks the request button in Friends page. |   
| Precondition | None |  
| Postcondition | System shows a list of requests sent out from different users |  
| Basic Flow | 1 User clicks the request button in Friends page |       
|    | 2 System lists all the requests sent out from different users |    
|    | 3 User clicks the accept button besides the request from one user |     
|    | 4 System allows the user(who sent the request) to keep track of user’s habits, habits’ statues and most recent event of each habit |     
|    | 5 System removes the request from request list |      
|     | 6 User clicks the decline button besides the request from one user |       
|    | 7 System removes the request from request list |      
| Exceptions | 2 No one sends a request to user |        
| Qualities | None |     
| Constraints | None |
| Extends |    |
| Related Artifacts |    |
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
| Exceptions | 2 User does not follow any user |       
| Qualities |     |      
| Constraints | None |
| Extends |    |
| Related Artifacts |    |
| Notes |    |  


06.01 ViewHabbitMap
Actors: user
Goal: View a map of habit events with location by user filter/ select friends/ self habit events or participants habit events with in 5km of current location. 
Trigger: User click button “map” either in “Friends” page or “Habit History” page
Precondition: User has friends or habit history. 
Postcondition: All habit events user wants to show with location will showed on map

Basic Flow:
1. user clicks the “map” button
2. system shows a map. 
3. user can select to show which person’s habit event location by select Friends’ location/ participants closed.
4. system will show locations of habit events user want to show.

Exceptions:
3 If user has friends or participants following 
3.1 system might remind user he/she does not have friends or just show an empty map.


06.02 ViewFriendMap
Actor: user
Goal: View map of friends habit events with location. 
Trigger: User in the page “Friends”, click button “map” and click button “Friends’ location” 
Precondition: User has friend. 
Postcondition: All habit events of friends with location will showed on map. 

Basic Flow:
1. user clicks the button “Friends’ location”.
2. system finds all habit events from friends with location. 
2. system will show locations on map.


06.03 HighlightCloseHabbits
Actor: user
Goal: View map of user self or participants within 5km of user current location. 
Trigger: User in the page “Friends”, click button “map” and click button “people closed”
Precondition: There are self/ participants habit events with location in 5km
Postcondition: All habit events satisfy those condition will showed on map.

Basic Flow:
1. user clicks button “people closed”
2. system gets user’s current locations
3. system gets self/participants following habit event with location in 5km of current location
4. system will show locations on map

Exception:
2 If system cannot get user’s current locations
2.1 System display an error