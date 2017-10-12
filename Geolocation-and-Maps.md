| 06.01 ViewHabbitMap |   |
| --- | --- |
| Actors | user |
| Goal | View a map of habit events with location by user filter/ select friends/ self habit events or participants habit events with in 5km of current location. | 
| Trigger | User click button “map” either in “Friends” page or “Habit History” page |
| Precondition | User has friends or habit history. | 
| Postcondition | All habit events user wants to show with location will showed on map |
| Basic Flow | 1. user clicks the “map” button |
|    | 2. system shows a map. | 
|     | 3. user can select to show which person’s habit event location by select Friends’ location/ participants closed. |
|     | 4. system will show locations of habit events user want to show. |
| Exceptions | 3 If user has friends or participants following |
|    | 3.1 system might remind user he/she does not have friends or just show an empty map. |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |


| 06.02 ViewFriendMap |   |
| --- | --- |
| Actor | user |
| Goal | View map of friends habit events with location. |
| Trigger | User in the page “Friends”, click button “map” and click button “Friends’ location” | 
| Precondition | User has friend. | 
| Postcondition | All habit events of friends with location will showed on map. | 
| Basic Flow | 1. user clicks the button “Friends’ location”. |
|      | 2. system finds all habit events from friends with location. | 
|     | 3. system will show locations on map. |
| Exception |     |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |


| 06.03 HighlightCloseHabbits |     |
| --- | --- |
| Actor | user |
| Goal | View map of user self or participants within 5km of user current location. |
| Trigger | User in the page “Friends”, click button “map” and click button “people closed” |
| Precondition | There are self/ participants habit events with location in 5km |
| Postcondition | All habit events satisfy those condition will showed on map. |
| Basic Flow | 1. user clicks button “people closed” |
|     | 2. system gets user’s current locations |
|     | 3. system gets the habit events of the following users with location in 5km of current location |
|     | 4. system will show locations on map |
| Exception | 2 If system cannot get user’s current locations |
|     | 2.1 System display an error |
| Qualities |     |
| Constraints |    |
| Extends |    |
| Related Artifacts |    |
| Notes |    |  