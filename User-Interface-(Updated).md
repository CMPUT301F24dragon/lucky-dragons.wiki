Notes:
- The major pages and dialogs section was removed from this updated UI page. The original UI page is still available on this wiki and includes that section.
- Some storyboards were only partially implemented in the first half. For these storyboards, the pages that have been implemented were updated but those that were not remain the original designs.
- Some storyboards were not implemented at all in the first half, so the original storyboards remain.

# Storyboards
Some storyboards show user stories that have already been demonstrated in previous storyboards. For example, User Storyboard 4 shows US 01.01.01 (As an entrant, I want to join the waiting list for a specific event), US 01.06.01 (As an entrant I want to view event details within the app by scanning the promotional QR code), and a couple other user stories that were already shown in User Storyboard 1. For conciseness and simplicity, redundant user stories that were already shown in previous storyboards were omitted from later storyboards. So, User Storyboard 4 only lists US 01.01.02 (As an entrant, I want to leave the waiting list for a specific event) despite showing several other previously mentioned user stories as well.
## User Storyboard 1
This storyboard shows the workflow a user would use to sign up to attend an event.
### User Stories Shown:
* US 01.01.01 As an entrant, I want to join the waiting list for a specific event
* US 01.05.02 As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event
* US 01.05.03 As an entrant I want to be able to decline an invitation when chosen to participate in an event
* US 01.06.01 As an entrant I want to view event details within the app by scanning the promotional QR code
* US 01.06.02 As an entrant I want to be able to be sign up for an event by scanning the QR code
* US 01.07.01 As an entrant, I want to be identified by my device, so that I don't have to use a username and password
### Diagram:
![User Storyboard 1](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/user-storyboard1-updated.png)

## User Storyboard 2
This storyboard shows the workflow of a user entering personal information and adding/removing/viewing their profile picture.
### User Stories Shown:
* US 01.02.01 As an entrant, I want to provide my personal information such as name, email and optional phone number in the app
* US 01.02.02 As an entrant I want to update information such as name, email and contact information on my profile
* US 01.03.01 As an entrant I want to upload a profile picture for a more personalized experience
* US 01.03.02 As an entrant I want remove profile picture if need be
* US 01.03.03 As an entrant I want my profile picture to be deterministically generated from my profile name if I haven't uploaded a profile image yet
* US 01.04.03 As an entrant I want to opt out of receiving notifications from organizers and admin
### Diagram:
![User Storyboard 2](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/user-storyboard2-updated.png)
## User Storyboard 3
This storyboard shows the workflow of a user accepting/declining an event invitation after been selected.
### User Stories Shown:
* US 01.04.01 As an entrant I want to receive notification when chosen from the waiting list (when I "win" the lottery)
### Diagram:
![User Storyboard 3](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/user-storyboard-3.png)
## User Storyboard 4
This storyboard shows a user joining the waitlist for an event and then leaving the waitlist.
### User Stories Shown:
* US 01.01.02 As an entrant, I want to leave the waiting list for a specific event
### Diagram:
![User Storyboard 4](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/user-storyboard4-updated.png)

### User Storyboard 5
This storyboard shows a user opening the notification that they lost the lottery and later on they get selected when a spot opened up and they open that notification.
### User Stories Shown:
* US 01.05.01 As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up
* US 01.04.02 As an entrant I want to receive notification of not chosen on the app (when I "lose" the lottery)
### Diagram:
![User Storyboard 5](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/user-storyboard-5.png)

## Organizer Storyboard 1
This storyboard shows the workflow an organizer would use to create a new event.
### User Stories Shown:
* US 02.01.01 As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app
* US 02.03.01 As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list
* US 02.04.01 As an organizer I want to upload an event poster to provide visual information to entrants
* US 02.01.02 As an organizer I want to store hash data of the generated QR code in my database
### Diagram:
![Organizer Storyboard 1](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/organizer-storyboard1-updated.png)

## Organizer Storyboard 2
*Note: These user stories were not implemented in the first half, so the storyboard has not been updated.*

This storyboard shows a workflow an organizer might use to manage their event.
### User Stories Shown:
* US 02.02.01 As an organizer I want to view the list of entrants who joined my event waiting list
* US 02.05.01 As an organizer I want to send a notification to chosen entrants to sign up for events
* US 02.05.03 As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation
* US 02.06.01 As an organizer I want to view a list of all chosen entrants who are invited to apply
* US 02.06.02 As an organizer I want to see a list of all the cancelled entrants
* US 02.06.03 As an organizer I want to see a final list of entrants who enrolled for the event
* US 02.06.04 As an organizer I want to cancel entrants that did not sign up for the event
* US 02.07.01 As an organizer I want to send notifications to all entrants on the waiting list
* US 02.07.02 As an organizer I want to send notifications to all selected entrants
* US 02.07.03 As an organizer I want to send a notification to all cancelled entrants
### Diagram:
![Organizer Storyboard 2](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/organizer-storyboard2.png)

## Organizer Storyboard 3
This storyboard shows an organizer editing their facility.
### User Stories Shown:
* US 02.01.03 As an organizer, I want to create and manage my facility profile
### Diagram:
![Organizer Storyboard 3](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/organizer-storyboard3-updated.png)

## Organizer Storyboard 4
*Note: These user stories were not implemented in the first half, so the storyboard has not been updated.*

This storyboard shows an organizer updating the event poster for one of their events.
### User Stories Shown:
* US 02.04.02 As an organizer I want to update an event poster to provide visual information to entrants
### Diagram:
![Organizer Storyboard 4](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/organizer-storyboard4-updated.png)

## Admin Storyboard 1
This storyboard shows an administrator browsing events and removing one.
### User Stories Shown:
* US 03.01.01 As an administrator, I want to be able to remove events.
* US 03.04.01 As an administrator, I want to be able to browse events.
### Diagram:
![Admin Storyboard 1](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/admin-storyboard1-updated.png)

## Admin Storyboard 2
This storyboard shows an administrator browsing profiles and removing one.
### User Stories Shown:
* US 03.02.01 As an administrator, I want to be able to remove profiles.
* US 03.05.01 As an administrator, I want to be able to browse profiles.
### Diagram:
![Admin Storyboard 1](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/admin-storyboard2-updated.png)

## Admin Storyboard 3
*Note: These user stories were not implemented in the first half, so the storyboard has not been updated.*

This storyboard shows an administrator browsing images and removing one.
### User Stories Shown:
* US 03.03.01 As an administrator, I want to be able to remove images.
* US 03.06.01 As an administrator, I want to be able to browse images.
### Diagram:
![Admin Storyboard 1](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/admin-storyboard3.png)

## Admin Storyboard 4
This storyboard shows an administrator removing hashed QR code data for an event.
### User Stories Shown:
* US 03.03.02 As an administrator, I want to be able to remove hashed QR code data
### Diagram:
![Admin Storyboard 1](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/admin-storyboard4-updated.png)

## Admin Storyboard 5
*Note: These user stories were not implemented in the first half, so the storyboard has not been updated.*

This storyboard shows an administrator removing a facility.
### User Stories Shown:
* US 03.07.01 As an administrator I want to remove facilities that violate app policy
### Diagram:
![Admin Storyboard 1](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/admin-storyboard5.png)