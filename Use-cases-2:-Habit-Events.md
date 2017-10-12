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
