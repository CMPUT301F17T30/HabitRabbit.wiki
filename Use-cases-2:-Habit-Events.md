| 02.01 AddHabitEvent |    |
| --- | --- |
| Actors | User |  
| Goal | User creates HabitEvent |  
| Trigger | User selects AddHabbitEvent | 
| Precondition | There is an existing Habit. | 
| Postcondition | An existing Habit has a new HabitEvent, which has a name, the habit being done and other optional properties. |
| Basic Flow |  1 User tells System that they want a new HabitEvent |
|   | 2 System displays AddHabitEvent screen and prompts User for Name, HabitType, Comment(optional), and Photograph(optional). |
|   | 3 User enters Name(required), HabitType(required), Comment(optional), location(using GPS and optional) and Photograph(optional), date(required) within one week before today. | 
|    | 4 System adds HabitEvent to HabitHistory, saves the habit event into the local file and pushes to the internet, which the Event is also linked to HabitType. | 
|   | 5 System brings User to HabitHistory |
| Exceptions |  1 There is no HabitType to assign HabitEvent to. |
|    | 3. User tried to added more than one habit events of one type in same date|
|    | 3.1 system will set an error "You cannot add more than one habit events in same date" |
|   | 3 User tries to enter Name, HabitType or Comment with too many characters or user is offline |
|   | 3.1 system denied user to use GPS function and sends token "no GPS signal" |
|   | 4. user is offline |
|   | 4.1 system saves info and will upload later |
| Qualities |     |
| Constraints | comment no more than 20 characters    |
|   | photograph no larger than 65536 bytes |
| Extends |    |
| Related Artifacts | US 2.01 ,2.02, 2.03, 2.07, 7.01   |
| Notes |    |
    
   
| 02.02 ViewHabitEventDetail |   |
| --- | --- |
| Actors | User | 
| Goal | User looks at HabitEvent details | 
| Trigger | User selects HabitEvent in HabitHistory |  
| Precondition | There is an existing Habit and an existing HabitEvent. | 
| Precondition | HabitEvent details are displayed | 
| Basic Flow | 1 User selects HabitEvent | 
|    | 2 System grabs HabitEvent details from local file and displays it on screen | 
| Exceptions |      |
| Qualities |     |
| Constraints |     |
| Extends |    |
| Related Artifacts | US 2.04, US 7.01   |
| Notes |    |
  

| 02.03 DeleteHabitEvent |     | 
| --- | --- |
| Actors | User |  
| Goal | User deletes a HabitEvent | 
| Trigger | User selects DeleteHabitEvent | 
| Precondition | There is an existing Habit and an existing HabitEvent, User knows which HabitEvent to delete |  
| Postcondition | HabitEvent is removed from HabitHistory. | 
| Basic Flow | 1 User selects HabitEvent |  
|    | 2 User selects DeleteHabitEvent |  
|    | 3 System removes HabitEvent from HabitHistory and also from the local file, and internet | 
|    | 4 System displays updated HabitHistory without deleted HabitEvent |
| Exceptions |3.1 user not online|
|      |     3.2 system will upload data later|
| Qualities |     |
| Constraints | At least one habit event exists   |
| Extends |    |
| Related Artifacts | US 2.06 , 7.01  |
| Notes |    |   


| 02.04 EditHabitEvent |     | 
| --- | --- |
| Actors | User |  
| Goal | to update the details of a habit event | 
| Trigger | User selects edit button| 
| Precondition | There is an existing habit and an existing habit event,user is on detailed habit event screen|  
| Postcondition | detailed habit event page shows updated info | 
| Basic Flow | 1 User selects edit button |  
|    | 2 System displays edit habit event page and prepopulates with current data|  
|    | 3 User enters new data and can input location | 
|    | 4 User hits confirm button |
|    | 5 System updates the habit event in the local file and uploads to internet|
| Exceptions |5.1 user is not online    |
|            |5.2 system saves data and will upload later|
| Qualities |     |
| Constraints | comment no more than 20 characters  |
| Extends |    |
| Related Artifacts | US 2.05 ,2.02, 2.03, 7.01  |
| Notes |    |   
