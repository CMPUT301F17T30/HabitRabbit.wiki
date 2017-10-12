Use Cases

01.01 AddHabit  
01.02 ViewHabitDetail  
01.03 EditHabit  
01.04 DeleteHabit   
01.05 ViewHabitList  

02.01 AddHabitEvent  

Actors: User  
Goal: User marks a task as done  
Trigger: User clicks the Add button on a habit in Main  
Precondition: None  
Postcondition: A new event is created for the habit, and habit is marked as done  

Basic flow:  
1 System displays the HabitEvent screen with options to add location, picture and comment   
2 User chooses to enter or not to enter location, picture and comment   
3 User presses Done button on HabitEvent screen  
4 System creates new HabitEvent   
5 System adds new event to habit history  
6 System marks habit as done   
7 System returns user to Main  

02.02 ViewHabitEventDetail  

Actors: User   
Goal: User views the details of a specific HabitEvent  
Trigger: User clicks on an event displayed in habit history  
Precondition: User knows the date and type of event they want to see  
Postcondition: User sees the details of a Habit     

Basic flow:  
1 System displays HabitEvent screen with all the information of the Habit (type, photo, comment, location)  
2 User views screen
3 User clicks Done to return to Main 


02.03 DeleteHabitEvent  

Actors: User   
Goal: User deletes HabitEvent which is then removed from history
Trigger: User long clicks on an event displayed in habit history  
Precondition: User knows the date and type of event they want to delete 
Postcondition: Event is deleted from habit history 

Basic flow:  
1 System opens popup asking user if they want to delete event  
2 User confirms delete
3 System returns user to Main

02.04 EditHabitEvent

Actors: User   
Goal: User edits details of a specific HabitEvent
Trigger: User clicks on the Edit button in a HabitEvent detailed view
Precondition: User knows the date and type of event they want to edit
Postcondition: Information of event is updated and all views reflect new information      

Basic flow:  
1 System displays HabitEvent screen with all the information of the Habit (type, photo, comment, location)  
2 User edits details of the habit (type, photo, comment, location) as they wish
3 User clicks Done to save changed
4 System saves changes and updates all dependant objects accordingly 
5 System returns User to Main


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