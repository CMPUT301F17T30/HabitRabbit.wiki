Use Cases

01.01 AddHabit  
01.02 ViewHabitDetail  
01.03 EditHabit  
01.04 DeleteHabit   
01.05 ViewHabitList  

02.01 AddHabitEvent  
02.02 ViewHabitEventDetail   
02.03 DeleteHabitEvent   

03.01 Login

Actors: User  
Goal: User creates HabbitRabbit identifier   
Trigger: User installs and opens HabbitRabbit app for the first time   
Precondition: None
Postcondition: User has unique identifier which is saved on their phone as long as the app is extant 

Basic flow:  
1 System displays login screen and prompts User for username  
2 User enters username  
3 System checks that the username is not taken  
4 System saves username for this device and brings User to Main  


04.01 ViewHistory  

Actors: User  
Goal: User views a list of past habit events  
Trigger: User selects History option  
Precondition: None  
Postcondition: Habit history is displayed  

Basic flow:   
1 User selects History option  
2 System lists all habit events   

04.02 FilterHistory  

Actors: User  
Goal: System displays all habit events matching a certain habit type   
Trigger: User selects Search option in Habit History     
Precondition: User knows which habit type they are searching for   
Postcondition: Filtered habit history is displayed   

Basic flow:  
1 User selects History option  
2 System lists all habit events  
3 User selects Search option  
4 System prompts user to enter a keyword or select a habit type from list   
5 User selects habit type from list of types  
6 System presents list of all habit events matching that type  


04.03 SearchHistory  

Actors: User   
Goal: System displays all habit events with a certain keyword in their comment   
Trigger: User selects Search option in Habit History   
Precondition: User knows keyword they are looking for   
Postcondition: Habit events with a matching comment are displayed  
 
Basic flow:   
1 User selects History option  
2 System lists all habit events  
3 User selects Search option  
4 System prompts user to enter a keyword or select a habit type from list   
5 User submits a keyword   
6 System presents list of all habit events with a comment matching the keyword   

05.01 RequestFollow  
05.02 PermitFollow  
05.03 ViewFriendHabits  

06.01 ViewHabbitMap  
06.02 ViewFriendMap  
06.03 HighlightCloseHabbits  