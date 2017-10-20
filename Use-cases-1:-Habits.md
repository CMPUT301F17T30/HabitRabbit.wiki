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
|            | 4. system saves the habit details into a local file and also push them to the internet |
|            | 5. systems returns to main screen |
| Exceptions | 4. user is offline or system unable to push the habit details |
|      | 4.1 system shows an error saying "unable to update to the internet" |
| Qualities |     |
| Constraints |habit title no more than 20 characters|
|            |habit reason be no more than 30 characters|
| Extends |    |
| Related Artifacts | US 1.01, US 1.02, US 1.06, US 7.01   |
| Notes |    |
    
     
| 01.02 ViewHabitDetail |    |
| --- | --- |
| Actors | User |
| Goal | to view the details of a habit |
| Trigger | user clicks on the habit |
| Precondition | there is an existing habit | 
| Postcondition | habit details are displayed |
| Basic Flow | 1. user tells system that they wish to view a habit |
|      | 2. system retrieves the detail from local file |
|            | 3. system takes user to the detailed habit screen |
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts | US 1.03, US 1.08, US 7.01  |
| Notes |    |
   
    
| 01.03 EditHabit |    |
| --- | --- |
| Actors | User |
| Goal | to modify the details of a habit |
| Trigger | user clicks on edit habit button |
| Precondition | there is an existing habit |
| Postcondition | habit displays new details |
| Basic Flow | 1. user tells system they wish to edit a habit |
|            |2. system prompts user to edit the details of the habit, with current details prepopulated. |
|    | 3. user changes the details that they want changed. |
|    | 4. system modify the details in local file and also push the change to the internet | 
|    | 5. system returns to main screen |
| Exceptions | 3 User tries to enter a title or reason with too many characters |
|      | 3.1 Systems shows an error saying "too many characters" |
|      | 4. user is offline or system unable to push the habit details  |
|      | 4.1 system shows an error saying "unable to update to the internet" |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |US 1.04, US 1.06, US 7.01 |
| Notes |    |
   
    
| 01.04 DeleteHabit |   |
| --- | --- |
| Actors | User |
| Goal | to delete an existing habit |
| Trigger | user clicks on the delete button |
| Precondition | there is an existing habit |
| Postcondition | the habit is no longer displayed |
| Basic Flow | 1. user tells system they wish to delete a habit |
|   | 2. system asks user to confirm deletion |
|   | 3. system delete the habit from local file |
|   | 4. system also delete the habit online |
|   | 5. system returns user to main screen |
| Exceptions | 4. user is offline |
|     | 4.1 system will try to update the habit list while user log in again |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |US 1.05, US 7.01   |
| Notes |    |
  
    
| 01.05 ViewHabitList |   |
| --- | --- |
| Actors | User |
| Goal | to view the list of habits |
| Trigger |    | 
| Precondition | there are existing habits |
| Postcondition | the habits are displayed |
| Basic Flow | 1. user opens app |
|    | 2. system retrieves habit list from local file |
|    | 3. and shows them on main screen |
| Exceptions |      |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |US 1.07 and 1.08, US 7.01  |
| Notes |    |