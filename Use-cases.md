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
04.02 FilterHistory  
04.03 SearchHistory   

05.01 RequestFollow  
05.02 PermitFollow  
05.03 ViewFriendHabits  

06.01 ViewHabbitMap  
06.02 ViewFriendMap  
06.03 HighlightCloseHabbits  