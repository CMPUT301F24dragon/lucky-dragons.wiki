# CRC
## User
|User| |
| ---------------- | ------------- |
| **Responsibilities**| **Collaborators**
|Stores device ID and basic information like name.|Entrant |
|Manages updating user profile information.|Organizer |
|Allows getting user profile information.|Administrator |

|User|
|---|
|**Details**|
|Superclass of Entrant, Organizer, and Administrator|

## Entrant
|Entrant| |
| ---------------- | ------------- |
| **Responsibilities**| **Collaborators**
|Joining/leaving waiting list for an event.|Event|
|Editing personal information (name, email, phone number).| User |
|Uploading/removing profile picture.| |
|Stores a list of events that they have signed up for and a list of events they have accepted.| |
|Accepting/declining events when chosen to .| |
|Scanning event QR code. | |
|Receives notifications from events.| |

|Entrant|
|---|
|**Details**|
| |

## Organizer
|Organizer| |
| ---------------- | ------------- |
| **Responsibilities**| **Collaborators**
|Creating events.|Facility|
|Creating facilities.|Event |
|Editing facility profile.|User |
|Uploading event poster.| |
|Editing event details (max number of entrants, event poster, geolocation requirement, number of people to sample).| |
|Canceling entrants that did not sign up.| |
|Drawing replacement applicant.| |
|Generate QR code for event.| |
|Send notification to all entrants on event's invitee list.| |


|Organizer|
|---|
|**Details**|
| |

## Administrator
|Administrator| |
| ---------------- | ------------- |
| **Responsibilities**| **Collaborators**
|Removing events.|Event |
|Removing profiles.|Organizer |
|Removing image.|Facility |
|Removing hashed QR code data.|Entrant |
|Removing facilities.| User |

|Administrator|
|---|
|**Details**|
| |

## Event
|Event| |
| ---------------- | ------------- |
| **Responsibilities**| **Collaborators**
|Stores relevant information about the event.|Organizer|
|Manages adding, removing, and getting entrants from the waiting, invitee, and attendee lists.|Facility |
|Adding entrants to the waiting, invitee, or attendee lists.|Administrator |
|Removing entrants from the waiting, invitee, or attendee lists.|Waiting List |
|Getting the list of entrants on the waiting, invitee, or attendee lists.|Invitee List |
|Accept sign ups from entrants.|Attendee List |
|Allow organizer to run lottery to choose entrants.| |

|Event|
|---|
|**Details**|
|The event will have an attribute for stating if it has been called for a sample or not.|
|Will collaborate with the invitee list to handle notifying entrants if they have been sampled.|
|Has a method to check if a user is invited to the event|

## Facility
|Facility| |
| ---------------- | ------------- |
| **Responsibilities**| **Collaborators**
|Stores a list of events for this facility.|Event|
|Adding events to this facility.| |
|Removing events from this facility.| |
|Getting the events in this facility.| |

|Facility|
|---|
|**Details**|
| |

## Waiting List
|Waiting List| |
| ---------------- | ------------- |
| **Responsibilities**| **Collaborators**
|Stores a list of entrants who have signed up for an event.|Event|
|Addinge entrants to the list.| |
|Removing entrants from the list.| |
|Getting entrants from the list.| |
|Drawing a random sample of entrants to be given invitations to the event.| |

|Waiting List|
|---|
|**Details**|
| |

## Invitee List
|Invitee List| |
| ---------------- | ------------- |
| **Responsibilities**| **Collaborators**
|Stores a list of entrants who have received an invitation to the event.|Event|
|Adding entrants to the list.| |
|Removing entrants from the list.| |
|Getting the entrants from the list.| |

|Invitee List|
|---|
|**Details**|
| |

## Attendee List
|Attendee List| |
| ---------------- | ------------- |
| **Responsibilities**| **Collaborators**
|Stores a list of entrants who have accepted an invitation to the event.|Event|
|Adding entrants to the list.| |
|Removing entrants from the list.| |
|Getting the entrants from the list.| |

|Attendee List|
|---|
|**Details**|
| |

