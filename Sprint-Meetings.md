## Nov 6
### Updates
Tony
* Refactored events activity into MVC.
* Implemented testing with Mockito.
* Added dependency injection for the database.
* Did user stories: US 01.02.01, US 01.05.03, US 01.05.02, US 01.02.02 (user profile, decline invitation, accept invitation, update profile)

Arman
* Did user stories: US 03.05.01, US 03.04.01, US 03.03.02 (admin browse events, profiles, and remove hashed QR)
* Refactored admin activity to MVC.

Ellis
* MVC refactoring for user stories.
* Did user stories: US 01.07.01, US 02.01.03, US 02.03.01, US 02.01.02, US 02.01.01 (deviceId, facility profile, limit entrants, store hash QR data, create new events)

Matthew
* Did user stories: US 01.06.02, US 01.06.01, US 01.01.01 (scan QR code, view event details, join waitlist)

Jerry
* Did user stories: US 01.03.03, US 01.03.01, US 01.03.02 (generate profile picture, upload profile pic, remove profile pic)

Ahmed
* Did user stories: US 02.02.03, US 01.08.01, US 01.01.02 (enable geolocation, warned before joining waitlist, entrant leave waiting list)
* Worked on making UML diagram

Dylan
* No updates!

### Action Items
* For UML, can a user be part of multiple EditFacilityDialogFragments? If we have multiple of them open at the same time for example.
* For UML, can an activity have multiple views open? Does the view need to have 0..* multiplicity?
* For UML, some of our views do not have a direct relationship with the controller. Do we still need an arrow between them like in the active MVC?
* Resolve QR removal conflict (Arman + Matthew) - Matthew will do this
* Fix error with creating events.
* We should split our files into multiple folders: Models, Views, Controllers, Fragment, etc.
* Add checks for firestore errors if the calls fail (onFailureListeners).
* When scanning an event that doesnt exist, the app just crashes. (Matthew)
* Add javadoc for every method and class. (Everyone does their own thing)
* For UML, add 80% of attributes/methods (Ahmed)
* The QR code button in the admin view events page crashes the app. (Arman)
* Admin cannot view an event.
* Outline for buttons is gone in main. (Tony)
* Why is the only way to become an organizer through the firestore??? (Tony signup for organizer)
* Shouldn’t the entrant be able to see which events they are waitlisted, invited, attending? Not sure if this is a 2nd half user story. (Maybe Ahmed)
* Upload this file to github

### User Stories Planned for next week
None, mostly focused on writing tests for current user stories and finalizing first half of project.

## Nov 20
### Updates
Tony
* Plans to finish tests for his user stories: setting up notifications.
* Setup basic notifications functionality.

Arman
* Started work on his 4 stories: browsing/removing images, browsing facilities and removing facilities (removes events)
* Will add tests for these 4 stories and finishing previous unfinished tests

Ellis
* Added geolocation when users sign up.
* Organizers can see waiting list.
* Sampling invitees button.
* Wrote tests for user stories and will continue finishing his tests and merging his PRs.

Matthew
* Picked 4 user stories and will finish them this week + tests.

Jerry
* Plans to do user stories: uploading/editing posters for events, and allowing opt out of notifications + tests.

Ahmed
* Plan to do 4 user stories: drawing a replacement from the waiting list, sending notifications to selected applicants + tests.

Dylan
* Make sure to work together on user stories that depend on each other.

### Action Items
* If an organizer edits facility, it should update the events as well.
* Fix issues on the Github related to the demo.
* Removing commented out blocks of code that are not necessary.

### User Stories Planned for next week
All second half stories.

## Nov 27
### Updates
Tony
* Setup notifications for the app. Store notifications in the database, and whenever the app is opened, it polls to check if any notifications for that user is available, and then displays them then.
* Tried FCM, but was very unreliable so we scrapped it.
* Plan to do tests for notifications.

Arman
* Finished all user stories for admin: removing event poster, removing profile picture, removing facilities, and browsing images.
* Plan to write tests for admin stories.

Ellis
* Did lottery scheduling, date validation for add event.
* Added tests for user stories.
* Plan to check to make sure all requirements are done and updating Figma.

Matthew
* Did 2 user stories: display invited and canceled entrants for Organizer viewing the event page. And wrote tests for user stories.
* Plan to do displaying final list of entrants for Organizer.
* Plan to do user story for canceling entrants.

Jerry
* Did 1 user story: uploading event posters, and added View Poster buttons.
* Fixed a few issues on the GitHub, including QR code off page.
* Plan to fix issue with QR code not showing, and changing XML to add an ImageView for the poster.

Ahmed
* Implemented the replacement attendees.
* Helped with setting up notifications.
* Fixed issue where Organizer page keeps crashing and the userList not being used in the OrganizerEventFragment.
* Plan to make calls to send notifications for all notification user stories + tests + fixing extra issues.

Dylan
* No updates!

### Action Items
* If an organizer edits facility, it should update the events as well.
* Fix issues on the Github related to the demo.
* Removing commented out blocks of code that are not necessary.

### User Stories Planned for next week
Finishing remaining user stories: notification stories, organizer cancel entrants, organizer view final list of entrants.