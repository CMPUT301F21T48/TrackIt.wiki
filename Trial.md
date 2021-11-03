AddNewHabit
ViewHabit
EditHabit
DeleteHabit
ViewTodaysHabits
ViewHabitOverview
AddHabitEvent
ViewHabitEvent
EditHabitEvent
DeleteHabitEvent
AddUserAccount
ViewHabitHistory
ViewFilteredHabitHistory
ViewSearchedHabitHistory
ViewMappedHabitHistory
ViewMappedFriendsHabitHistory
ViewMappedLocalHabitHistory
SearchForFriends
SendFollowRequest
ApproveFollowRequest
ViewFriendsHabitHistory



AddNewHabit
-------------------------
Use Case 1 |------------| AddNewHabit --------------------|
| Related User Story  |	US 01.01.01, US 01.02.01, US 01.06.01
Participating Actors |	User    |
Goal	| User adds a new type of Habit
Trigger	| User chooses the Add New Habit option
Precondition |	
1. User knows the name of the Habit, reason for the Habit, a date to start, and what days of the week it should occur
2. User must be online
Postcondition	On success, new Habit is stored and a success message is displayed
Basic Flow	1. The system prompts the User to enter a name for the Habit
2. The User enters a name for the Habit
3. The system prompts the User to enter a reason for the Habit
4. The User enters a reason for the Habit
5. The system prompts the User to enter a start date for the Habit
6. The User selects a start date for their Habit from a calendar
7. The system prompts the User to select the days of the week for the Habit to occur
8. The User selects which days of the week the Habit should occur
9. System stores habit information
10. System displays success message
Exceptions	| If a Constraint is violated, the System displays an error message and prompts the User to correct their inputs before proceeding.
Qualities	| System is responsive and reactive.
Constraints	| 
2a. Habit name is required
2b. Habit name must be unique
2c. Habit name must not be more than 20 characters
4a. Habit reason is required
4b. Habit reason must not be more than 30 characters
6a. Start date is required
6b. Start date must be on today's date or later
8a. At least one day of the week must be selected
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	


ViewHabit
Use Case 2	ViewHabit
Related User Story	US 01.03.01
Participating Actors	User
Goal	User views Habit details
Trigger	User chooses the View Habit option
Precondition	User knows which Habit they want to view; Habit must exist
Postcondition	On Success the user views the details of the Habit
Basic Flow	1. System displays Habit info
Exceptions	
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
EditHabit
Use Case 3	EditHabit
Related User Story	US 01.04.01, US 01.06.01
Participating Actors	User
Goal	User edits a Habit
Trigger	User chooses the Edit Habit option
Precondition	1. User knows which habit they want to edit
2. The Habit exists
3. User must be online
Postcondition	On success, modified Habit is stored and a success message is displayed
Basic Flow	1. System displays Habit name
2. User optionally modifies Habit name
3. System displays Habit reason
4. User optionally modifies Habit reason
5. System displays Habit start date
6. User optionally modifies Habit start date
7. System displays Habit days of the week
8. User optionally modifies Habit days of the week
9. System stores habit info
10. System displays success message
Exceptions	If a Constraint is violated, the System displays an error message and prompts the User to correct their inputs before proceeding.
Qualities	System is responsive and reactive.
Constraints	2a. Habit name is required
2b. Habit name must be unique
2c. Habit name must not be more than 20 characters
4a. Habit reason is required
4b. Habit reason must not be more than 30 characters
6a. Start date is required
6b. Start date must be on original start date or later
8a. At least one day of the week must be selected
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
DeleteHabit
Use Case 4	DeleteHabit
Related User Story	US 01.05.01
Participating Actors	User
Goal	The selected Habit is deleted
Trigger	User chooses the Delete Habit option
Precondition	1. User knows which Habit they want to delete
2. The Habit exists
3. User must be online
Postcondition	On success:
1. The Habit is deleted
2. Any HabitEvents associated with the Habit are deleted
Basic Flow	1. System warns User that any HabitEvents associated with the Habit will also be deleted
2. System prompts User to proceed
3. System removes Habit
4. System removes all associated HabitEvents
5. System displays success message
Exceptions	2. User cancels the deletion
* System returns to the previous screen
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
ViewTodaysHabits
Use Case 5	ViewTodaysHabits
Related User Story	US 01.07.01
Participating Actors	User
Goal	User views Habits that they have to do for today
Trigger	User chooses the View Today's Habits option
Precondition	Habit(s) is/are set for a day of the week that corresponds to today
Postcondition	On success, User views the Habit list for today
Basic Flow	1. System displays Habits
Exceptions	1. No Habits are set for today
* System displays a message stating that no Habits are set for today
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
ViewHabitOverview
Use Case 6	ViewHabitOverview
Related User Story	US 01.08.01
Participating Actors	User
Goal	User views a graphical and statistical Habit status indicator
Trigger	User choose the View Habit Overview option
Precondition	User has Habits
Postcondition	On success, User views the stats of their Habits
Basic Flow	1. System displays User Habit statistics
Exceptions	
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
AddHabitEvent
Use Case 7	AddHabitEvent
Related User Story	US 02.01.01, US 02.03.01, US 02.07.01, US 06.01.01, US 07.01.01
Participating Actors	User, System Administrator
Goal	User adds a HabitEvent
Trigger	User chooses the Add HabitEvent option
Precondition	User knows the Habit for which they want to add a HabitEvent
Postcondition	On success, new HabitEvent is stored and a success message is displayed
Basic Flow	1. System prompts the User to select the corresponding Habit for the HabitEvent
2. User selects the HabitEvent
3. System prompts the User to enter a comment
4. User optionally enters a comment
5. System prompts the user to attach a photograph
6. User optionally attaches a photograph from the camera or photo library
7. System prompts the user to identify a location
8. User optionally enables location tagging
9. System creates and stores HabitEvent
10. System displays success message
Exceptions	4. Comment contains inadmissible characters
* System displays an error message and prompts the User to correct the comment input
6. Photo is corrupt or cannot be attached
* System displays an error message and prompts the User to select another photo
8. Location data is disabled or cannot be retrieved
* System displays an error message and notifies the User that location tagging was unsuccessful
If any of the Constraints are violated, System displays an error message and prompts the User to correct their inputs before proceeding.
Qualities	System is responsive and reactive. If offline, system stores data locally to sync when connectivity is restored.
Constraints	4a. Comment must be no more than 20 characters
6a. Photo must be less than 65536 bytes
8a. Location data must be active and available
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
ViewHabitEvent
Use Case 8	ViewHabitEvent
Related User Story	US 02.04.01
Participating Actors	User
Goal	User views the details of a HabitEvent
Trigger	User choose the View HabitEvent option
Precondition	1. User knows which HabitEvent they want to view
2. The HabitEvent exists
Postcondition	On success, User views the details of the HabitEvent
Basic Flow	1. System displays HabitEvent details
Exceptions	
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
EditHabitEvent
Use Case 9	EditHabitEvent
Related User Story	US 02.05.01, US 02.02.01, US 02.03.01, US 02.07.01, US 06.01.01, US 07.01.01
Participating Actors	User, System Administrator
Goal	User edits the details of a HabitEvent
Trigger	User chooses the Edit HabitEvent option
Precondition	1. User knows which HabitEvent they want to edit
2. The HabitEvent exists
Postcondition	On success, the HabitEvent is updated and a success message is displayed
Basic Flow	1. System displays Habit that the HabitEvent is associated with
2. User optionally modifies the Habit to categorize the HabitEvent as
3. System displays HabitEvent comment
4. User optionally modifies the HabitEvent comment
5. System displays the HabitEvent photograph
6. User optionally modifies the HabitEvent photograph
7. System displays the HabitEvent location, if any
8. User optionally modifies the HabitEvent location
9. System updates HabitEvent info
10. System displays success message
Exceptions	4. Comment contains inadmissible characters
* System displays an error message and prompts the User to correct the comment input
6. Photo is corrupt or cannot be attached
* System displays an error message and prompts the User to select another photo
8. Location data is disabled or cannot be retrieved
* System displays an error message and notifies the User that location tagging was unsuccessful
If any of the Constraints are violated, System displays an error message and prompts the User to correct their inputs before proceeding.
Qualities	System is responsive and reactive. If offline, system stores data locally to sync when connectivity is restored.
Constraints	4a. Comment must be no more than 20 characters
6a. Photo must be less than 65536 bytes
8a. Location data must be active and available
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
DeleteHabitEvent
Use Case 10	DeleteHabitEvent
Related User Story	US 02.06.01, US 07.01.01
Participating Actors	User
Goal	The selected HabitEvent is deleted
Trigger	User chooses the Delete HabitEvent option
Precondition	1. User knows which HabitEvent they want to delete
2. The HabitEvent exists
Postcondition	On success:
1. The HabitEvent is deleted
Basic Flow	1. System warns User that HabitEvent will be deleted
2. System prompts User to proceed
3. System removes HabitEvent
4. System displays success message
Exceptions	2. User cancels the deletion
* System returns to the previous screen
Qualities	System is responsive and reactive. If offline, system stores data locally to sync when connectivity is restored.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
AddUserAccount
Use Case 11	AddUserAccount
Related User Story	US 03.01.01
Participating Actors	User
Goal	User defines their UserAccount
Trigger	User chooses the Add UserAccount option
Precondition	User must be online.
Postcondition	On success, the new UserAccount is created
Basic Flow	1. System prompts User to enter a username
2. User enters a username
3. System prompts User to enter their real name
4. User enters their real name
5. System prompts User to attach a profile photo
6. User optionally attaches a profile photo
7. System creates UserAccount
8. System displays success message
Exceptions	5. Photo is corrupt or cannot be attached
* System displays an error message and prompts the User to select another photo
If a Constraint is violated, System displays an error message and prompts the User to correct their inputs before proceeding
Qualities	System is responsive and reactive.
Constraints	2a. Username must be unique
2b. Username must be no more than 15 characters
2c. Username must begin with a character
2d. Username must not contain illegal characters
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
ViewHabitHistory
Use Case 12	ViewHabitHistory
Related User Story	US 04.01.01
Participating Actors	User
Goal	User views their Habit history
Trigger	User chooses the View Habit History option
Precondition	
Postcondition	On success, System displays a reverse chronological order of the Habit history
Basic Flow	1. System displays the list of HabitEvents in reverse chronological order; or if no HabitEvents exist for the User, a message stating that they have no history
Exceptions	
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
ViewFilteredHabitHistory
Use Case 13	ViewFilteredHabitHistory
Related User Story	US 04.02.01
Participating Actors	User
Goal	User views their Habit history filtered by Habit
Trigger	User applies a filter to the Habit History
Precondition	User knows the Habit by which to filter their Habit History
Postcondition	On success, System displays a reverse chronological order of the Habit history, filtered to only include the Habit by which the User filtered
Basic Flow	1. System displays the list of HabitEvents in reverse chronological order filtered by chosen Habit; or if no HabitEvents exist in that Habit for the User, a message stating that they have no history for that Habit
Exceptions	
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	ViewHabitHistory
Related Artifacts	
Notes	
Open Issues	
ViewSearchedHabitHistory
Use Case 14	ViewSearchedHabitHistory
Related User Story	US 04.03.01
Participating Actors	User
Goal	User views a filtered Habit history based on a string to search in HabitEvent comments
Trigger	User applies a Searched to the Habit History
Precondition	User knows which string they want to search in HabitEvent comments.
Postcondition	On success, System displays a reverse chronological order list of HabitEvent which contain the specified string in its comment
Basic Flow	1. System displays the list of HabitEvents in reverse chronological order filtered by matched search string in comment; or if no HabitEvents exist with that search string in the comment for the User, a message stating that no HabitEvents were found
Exceptions	
Qualities	System is responsive and reactive.
Constraints	Search string must be less than 20 characters.
Includes	
Extends	ViewHabitHistory
Related Artifacts	
Notes	
Open Issues	
ViewMappedHabitHistory
Use Case 15	ViewMappedHabitHistory
Related User Story	US 06.02.01
Participating Actors	User
Goal	User views a map with their Habit history mapped onto it
Trigger	User choose the View Mapped Habit History option
Precondition	
Postcondition	On success, System displays a map with the User's HabitEvents' locations mapped onto it
Basic Flow	1. System displays a map with HabitEvent location information mapped onto it.
Exceptions	1. No HabitEvents with location data exist for the User
* System displays an error message stating that no location information has been saved, and the User's current location will be displayed on the map, or if location data is disabled, a zoomed out world map
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
ViewMappedFriendsHabitHistory
Use Case 16	ViewMappedFriendsHabitHistory
Related User Story	US 06.03.01
Participating Actors	User
Goal	User views a map with their Friends’ Habit history mapped onto it
Trigger	User choose the View Mapped Friends' Habit History option
Precondition	User must be online to access other UserAccounts' data
Postcondition	On success, System displays a map with their Friends' Habit history mapped onto it
Basic Flow	1. System displays a map with their friends’ HabitEvents mapped onto it.
Exceptions	1. User has no Friends
* System displays an error message stating that there are no Users on the User's Friends list, and the User's current location will be displayed on the map, or if location data is disabled, a zoomed out world map
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
ViewMappedLocalHabitHistory
Use Case 17	ViewMappedLocalHabitHistory
Related User Story	US 06.04.01
Participating Actors	User
Goal	User views a map of a 5 km radius from their current location with their own Habit history and their Friends' Habit history mapped onto it
Trigger	User choose the View Mapped Local History option
Precondition	1. User's current location data can be retrieved
2. User must be online to access other UserAccounts' data.
Postcondition	On success, System displays a map of a 5 km radius from User's current location with their own Habit history and their Friends' Habit history mapped onto it
Basic Flow	1. System displays a map with User's and Friends' HabitEvents which have a location tag within 5 km of the User's current location mapped onto it
Exceptions	1. No HabitEvents with location data exist for the User and their Friends
* System displays an error message stating that no location information has been saved for their own HabitEvents or any of their Friends', and the User's current location will be displayed on the map, or if location data is disabled, a zoomed out world map
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
SearchForFriends
Use Case 18	SearchForFriends
Related User Story	US 05.01.01
Participating Actors	User
Goal	User finds a list of potential Friends to follow
Trigger	User chooses the Search For Friends option
Precondition	1. User knows who they want to search for, either by username or real name
2. User must be online to access other UserAccounts' data
Postcondition	On success, a list of matches for the search is displayed.
Basic Flow	1. System prompts the User to enter a search string to find other Users
2. User enters a search string - username or real name
3. System searches for matches in UserAccounts in both usernames and real names
4. System displays the search results
Exceptions	If any Constraints are violated, System displays an error message and prompts the User to correct their inputs before proceeding
Qualities	System is responsive and reactive.
Constraints	2. Search string must be fewer than 15 characters
2. Search string must not contain inadmissible characters
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	
SendFollowRequest
Use Case 19	SendFollowRequest
Related User Story	US 05.01.01
Participating Actors	User
Goal	User sends a follow request to another User
Trigger	User sends a Follow Request after searching for friends
Precondition	1. User knows to which UserAccount they want to send follow request
2. User must be online to access other UserAccounts' data
Postcondition	On success, System displays success message that the follow request was sent
Basic Flow	1. User selects the UserAccount they wish to follow
2. System registers the follow request
3. System displays success message
Exceptions	
Qualities	System is responsive and reactive. If offline, system stores data locally to sync when connectivity is restored.
Constraints	
Includes	
Extends	SearchForFriends
Related Artifacts	
Notes	
Open Issues	
ApproveFollowRequest
Use Case 20	ApproveFollowRequest
Related User Story	US 05.02.01
Participating Actors	User
Goal	User approves a follow request from another UserAccount
Trigger	User chooses the Approve Follow Request option
Precondition	1. Another UserAccount has sent a follow request to the User
2. User must be online to access other UserAccounts' data
Postcondition	System displays success message
Basic Flow	1. System prompts User to approve a follow request
2. User approves the request
3. System adds the User to the requesting UserAccount's Friend list
4. System displays success message
Exceptions	2. User denies the request
* System deletes the follow request
Qualities	System is responsive and reactive.
Constraints	
Includes	
Extends	SendFollowRequest
Related Artifacts	
Notes	
Open Issues	
ViewFriendsHabitHistory
Use Case 21	ViewFriendsHabitHistory
Related User Story	US 05.03.01
Participating Actors	User
Goal	User views the Habit history of all of the Friends they are following
Trigger	User choose the View Friends' Habit History option
Precondition	User must be online to access other UserAccounts' data
Postcondition	System displays Habit statistics of all Friends
Basic Flow	1. System displays Habit statistics of Friends ordered by username, with the Habits of each Friend ordered by Habit name
Exceptions	1. User has no Friends
* System displays an error message stating that no Friends were found
Qualities	System is responsive and reactive. If offline, system stores data locally to sync when connectivity is restored.
Constraints	
Includes	
Extends	
Related Artifacts	
Notes	
Open Issues	