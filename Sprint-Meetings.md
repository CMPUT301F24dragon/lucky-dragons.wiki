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
