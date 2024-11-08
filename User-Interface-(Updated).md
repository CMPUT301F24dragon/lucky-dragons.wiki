# UI
# Major Pages and Dialogs
## User Event Pages
When a user views an event while its waitlist is open, they will see the event details (event name, facility, date/time, and organizer). The waitlist capacity (which may be set to no limit), attendee capacity, and current waitlist size is also shown. Buttons allow them to view the event poster or to sign up for the waitlist.

![User Event Page: Open](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/user-event-open-page.png)

When the user views an event that they are on the waitlist for, they see a similar page, but the "Sign Up" button becomes a "Cancel" button. This button allows a user to leave the waitlist.

![User Event Page: Waitlisted](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/user-event-waitlisted-page.png)

If a user is selected in the lottery, they will be given a choice to accept or decline the invitation. This choice is presented as two buttons on the event page.

![User Event Page: Accept or Decline](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/user-event-choice-page.png)

If the user has accepted an invitation to an event, they see a confirmation that they are attending the event, the current attendee count, and the attendee capacity. They still have the option to view the event poster if they wish.

![User Event Page: Attending](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/user-event-attending-page.png)

If the user is not attending an event and the opportunity to sign up for the waitlist has passed, they see a message telling them that the waitlist has closed and encouraging them to find another event to sign up for.

![User Event Page: Closed](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/user-event-closed-page.png)

## User Profile
When a user views their profile, they see their personal information (name, email, and phone number) at the top of the screen. There is an edit button that will allow them to make changes if they choose. Below, they can see the events for which they have accepted invitations to attend, the events for which they are currently on the waitlist, and the events that they have attended in the past. The waitlisted events have a "X" button that will allow the user to leave the waitlist for an event from their profile. Clicking on an event will bring the user to its event page.

![User Profile Page](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/user-profile-page.png)

If a user wishes to edit their profile, they can click the edit button to bring up an edit dialog. They can change their name, email, and phone number. They can upload a new profile picture or remove their current one. They can also enable or disable app notifications.

![User Profile Edit Dialog](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/user-profile-edit-dialog.png)

When a user opens the app for the first time, they will be brought to a sign-up page to set their personal information. This page is similar to the profile edit dialog. They can enter their name, email, and phone number. Phone number is an optional field. They can set their profile image and notification preference. After this initial sign-up, the user will be automatically logged in based on their device details.

![User Sign Up Page](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/user-signup-page.png)

## User Notifications
After a lottery occurs, selected individuals receive a notification and the next time they open the app a Notification (Accept/Decline) event layout appears. Individuals not selected for the event also receive a notification giving them an update that if spots open they could still get selected.

![Selected](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/accepted.png) ![Not Selected](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/rejected.png)

## Organizer Profile
When an organizer views their profile, they will see their personal information (name, email, and phone number) at the top of the screen. There is an edit box that will allow them to make changes as they choose. Below, they will see a list of their events with a button to add another. At the bottom, their facility is displayed. An edit button allows them to edit their facility profile if they choose.

![Organizer Profile Page](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/organizer-profile-page.png)

If the organizer clicks the edit facility button, a dialog is brought up allowing them to change their facility details.

![Organizer Edit Facility Dialog](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/organizer-facility-edit-dialog.png)


## Organizer Event Pages
When an organizer wants to create an event, they are brought to a dialog allowing them to input the details for their new event. They can enter the event name, waitlist capacity (optional), and attendee limit. The facility is set to the organizer's facility as set on their profile. They can upload an event poster and enable or disable whether to send notifications for their event. They also must set the date and time for their event. Clicking date or time will bring up an input box allowing them to enter their date and time. See organizer storyboard 1.

![Organizer Create Event Dialog](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/organizer-event-create-dialog.png)

Once the event has been created, the organizer will see an event page with the event details, an edit button, and a display of the waitlist. If the waitlist is empty, a message is shown saying that nobody has signed up yet and encouraging the organizer to share the QR code for their event with potential attendees. If the waitlist is not empty, the names of those on the waitlist will be shown.

![Organizer Event Page: Empty Waitlist](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/organizer-event-emptywaitlist-page.png)

On the event page, the organizer can click the share button (top right corner, next to the event name) to view the QR code generated for their event. They can save it to their phone in order to share it on website, social media, or other channels.

![Organizer Event Page: QR Code](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/organizer-event-qrcode-page.png)

The organizer can send custom notifications to entrants. Once users have signed up for the waitlist, there will be a notification button in the bottom right corner of the event page.

![Organizer Event Page: Nonempty Waitlist](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/organizer-event-nonemptywaitlist-page.png)

After the lottery has been conducted, the event page will show four types of entrants. Attendees are those that were selected and have accepted their invitations. Pending are those that were selected but have not yet responded to their invitations. Waitlisted are those who were not selected and remain on the waitlist. If some of the pending entrants cancel, they may have another chance to be selected to attend. Cancelled are those that declined the invitation or were cancelled by the organizer.

![Organizer Event Page: After Lottery](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/organizer-event-afterlottery-page.png)

Clicking the notification button brings up a notification dialog. The organizer can enter the notification title and body text. They can select the group (e.g. attendees, waitlistees, cancelled entrants) to send the notification to. If the event is still in the waitlist stage (the lottery has not been conducted yet), the only eligible group will be waitlistees (there are no attendees or cancelled entrants yet), so no other choice will be given.

![Organizer Create Notification](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/organizer-notification-dialog.png)

## Administrator
When an administrator views their profile, they are shown their personal information at the top (just like the user and organizer profiles). Below, they have several buttons to perform administrative tasks. They can view all the events in the system, view all the profiles in the system, view all the images in the system, and view all the facilities in the system.

![Admin Profile Page](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/admin-profile-page.png)

If the administrator clicks "View Events", they are brought to a page that allows them to browse all the events in the system. There is a search function to allow them to find events. Clicking on an event will bring them to its event page.

![Admin Browse Events Page](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/admin-browse-events-page.png)

The administrator event page shows the basic event details. There is a button allowing them to delete the event if they wish.

![Admin Event Page](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/admin-event-page.png)

If the administrator clicks "View Profiles", they are brought to a page that allows them to browse all the profiles in the system.
 
![Admin Browse Profiles Page](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/admin-browse-profiles-page.png)

Clicking on a profile brings up a pop-up that displays the profile information for that user. A delete button allows the administrator to delete a profile if they wish.

![Admin View Profile Dialog](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/admin-view-profile-dialog.png)

If the administrator clicks "View Images", they are brought to a page that allows them to browse all the images in the system. 

![Admin Browse Images Page](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/admin-browse-images-page.png)

Clicking on a profile brings up a pop-up that displays a larger version of the image. A delete button allows the administrator to delete an image if they wish.

![Admin Image Dialog](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/admin-image-dialog.png)

If the administrator clicks "View Facilities", they are brought to a page that allows them to browse all the facilities in the system. A search function allows them to find facilities. Each facility has a delete button.

![Admin Browse Facilities Page](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/admin-browse-facilities.png)

Clicking on the delete button for a facility brings up a confirmation dialog for the deletion of that facility.

![Admin Delete Facility Dialog](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/pages/admin-facility-delete-dialog.png)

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
![User Storyboard 1](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/user-storyboard1.png)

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
![User Storyboard 2](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/user-storyboard-2.png)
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
![User Storyboard 4](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/user-storyboard4.png)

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
This storyboard shows an administrator removing a facility.
### User Stories Shown:
* US 03.07.01 As an administrator I want to remove facilities that violate app policy
### Diagram:
![Admin Storyboard 1](https://github.com/CMPUT301F24dragon/lucky-dragons/blob/main/doc/ui/storyboards/admin-storyboard5.png)