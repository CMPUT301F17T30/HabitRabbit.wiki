| 04.01 ViewHistory |   |  
| --- | --- |
| Actors | User |  
| Goal | User views a list of past habit events |  
| Trigger | User selects History option |  
| Precondition | There is at least one existing habit event. | 
| Postcondition | Habit history is displayed |  
| Basic flow | 1 User selects History option | 
|      | 2 System lists all habit events |
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts | US 4.01   |
| Notes |    |   

   
| 04.02 FilterHistory |    | 
| --- | --- |
| Actors | User |  
| Goal | System displays all habit events matching a certain habit type |  
| Trigger | User selects Search option in Habit History |    
| Precondition | User knows which habit type they are searching for ||
||  at least one habit event exists |   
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
| Related Artifacts | US 4.02   |
| Notes |    | 
  

| 04.03 SearchHistory |   |  
| --- | --- |
| Actors | User |   
| Goal | System displays all habit events with a certain keyword in their comment |   
| Trigger | User selects Search option in Habit History |   
| Precondition | User knows keyword they are looking for |  
|     |  At least one habit event exists |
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
| Related Artifacts |  US 4.03  |
| Notes |    |