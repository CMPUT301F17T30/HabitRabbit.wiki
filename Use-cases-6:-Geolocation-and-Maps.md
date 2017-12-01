| 06.01 ViewHabitMap |   |
| --- | --- |
| Actors | user |
| Goal | View a map of habit events with location of user. | 
| Trigger | User click button “map” either in “Habit History” page |
| Precondition | User login successfully. | 
| Postcondition | All habit events of user will show on map |
| Basic Flow | 1. user clicks the “map” button |
|    | 2. system shows a map with location. | 
| Exceptions | 1 If user does not have Internet |
|    | 1.1 System will not show map |
|    | 1.2 System will display an error |
|    | 2 If user does not have habit event with location |
|    | 2.1 system will only show map with out any location. |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |  US06.02   |
| Notes |    |


| 06.02 ViewFriendMap |   |
| --- | --- |
| Actor | user |
| Goal | View map of friends most recent habit events with location. |
| Trigger | User in the page “Friends”, click button “map” | 
| Precondition | User log in | 
| Postcondition | All recent habit events of friends with location will show on map. | 
| Basic Flow | 1. user clicks the button "map" in "Friends" page. |
|      | 2. system finds all recent habit events from friends with location. | 
|     | 3. system will show locations on map. |
| Exceptions | 1 If user does not have Internet |
|    | 1.1 system will not show map |
|    | 1.2 system will display an error |
|    | 2 If user does not have friends |
|    | 2.1 system will only show map with out any location. |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |  US06.03  |
| Notes |    |


| 06.03 HighlightCloseHabits |     |
| --- | --- |
| Actor | user |
| Goal | View map of user self or frients within 5km of user current location. |
| Trigger | User in the page “Friends”, click button “map” and click button “See friend in 5km” or user in "History" page and click "map" and click "See habit event in 5km". |
| Precondition | user login and system can get user current location |
| Postcondition | All habit events satisfy those condition will showed on map. |
| Basic Flow | 1. user clicks button “See friend in 5km” or "See habit event in 5km" |
|     | 2. system gets user’s current locations |
|     | 3. system gets the habit events of users with location or get friends recent habit events in 5km of current location |
|     | 4. system will highlight those locations with stars on map |
| Exceptions | 1 If user does not have Internet |
|    | 1.1 system will not show map |
|    | 1.2 system will display an error |
|    | 2 If system cannot get user’s current locations |
|     | 2.1 System display an error |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |  US06.04  |
| Notes |    |  