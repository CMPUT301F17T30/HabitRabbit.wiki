| 03.01 Login |     |
| --- | --- |
| Actors | User |  
| Goal | User creates HabbitRabbit identifier |  
| Trigger | User installs and opens HabbitRabbit app for the first time |  
| Precondition | User is not already logged in |
| Postcondition | User has unique identifier which is saved on their phone as long as the app is extant | 
| Basic flow | 1 System displays login screen and prompts User for username | 
|   | 2 User enters username | 
|    | 3 System checks that the username is not taken | 
|    | 4 System saves username for this device and brings User to Main | 
| Exceptions |3. Username is taken     |
| Qualities |     |
| Constraints |  Username no longer than 20 characters  |
| Extends |    |
| Related Artifacts |  US 3.01  |
| Notes |    |

| 03.02 Sign Out|    |
| --- | --- |
| Actors | User |
| Goal | User signs out of HabitRabbit, off of phone. |
| Trigger | User decides to log off of HabitRabbit. |
| Precondition | User has to be logged on an account on phone |
| Postcondition | User is logged off of account on phone, go back to Log In activity |
| Basic Flow | 1 User opens menu |
|    | 2 User selects log off |
|    | 3 System prompts User if they want to log off |
|    | 4 User selects yes |
|    | 5 System logs off account on phone and shows Log In activity |
| Exceptions |    |
| Qualities |    |
| Constraints |    |
| Extends |    |
| Related Artifacts | US 3.01 |
| Notes |    |