# CRC
## User
|User| |
| ---------------- | ------------- |
| Responsibilities| Collaborators
|-Stores device ID and basic information like name.|- Entrant, Organizer, Administrator|

|User|
|---|
|Details|
|-Superclass of Entrant, Organizer, Administrator|

## Entrant
|Entrant| |
| ---------------- | ------------- |
| Responsibilities| Collaborators
|-Joining/leaving waiting list for an event|Event|
|-Editing personal information (name, email, phone number)| |
|-Uploading/removing profile picture| |
|-Stores a list of events that they have signed up for and a list of events they have accepted.| |
|-Accepting/declining events when chosen to .| |
|-Scanning event QR code| |

|Entrant|
|---|
|Details|
| |

## Organizer
|Organizer| |
| ---------------- | ------------- |
| Responsibilities| Collaborators
|-Creating events|Facility, Event|
|-Creating facilities| |
|-Editing facility profile| |
|-Uploading event poster| |
|-Editing event details (max number of entrants, event poster, geolocation requirement, number of people to sample)| |
|-Canceling entrants that did not sign up| |
|-Drawing replacement applicant| |

|Organizer|
|---|
|Details|
| |

## Administrator
|Administrator| |
| ---------------- | ------------- |
| Responsibilities| Collaborators
|-Removing events|-Event, Organizer, Facility, Entrant|
|-Removing profiles| |
|-Removing image| |
|-Removing hashed QR code data| |
|-Removing facilities| |

|Administrator|
|---|
|Details|
| |

## Event
|Event| |
| ---------------- | ------------- |
| Responsibilities| Collaborators
|-Stores relevant information about the event.|-Organizer, Facility, Waiting List, Invitee List, Attendee List, Administrator|
|-Manages adding, removing, and getting entrants from the waiting, invitee, and attendee lists.| |
|-Accept sign ups from entrants.| |
|-Allow organizer to run lottery to choose entrants.| |

|Event|
|---|
|Details|
|-The event will have an attribute for stating if it has been called for a sample or not.|
|-Will collaborate with the invitee list|
|-Has a method to check if a user is invited to the event|

## Facility
|Facility| |
| ---------------- | ------------- |
| Responsibilities| Collaborators
|-Stores a list of events for this facility.|Event|
|-Adding events to this facility.| |
|-Removing events from this facility.| |
|-Getting the events in this facility.| |

|Facility|
|---|
|Details|
| |

## Waiting List
|Waiting List| |
| ---------------- | ------------- |
| Responsibilities| Collaborators
|-Stores a list of entrants who have signed up for an event.|Event|
|-Addinge entrants to the list.| |
|-Removing entrants from the list.| |
|-Getting entrants from the list.| |
|-Drawing a random sample of entrants to be given invitations to the event.| |

|Waiting List|
|---|
|Details|
| |

## Invitee List
|Invitee List| |
| ---------------- | ------------- |
| Responsibilities| Collaborators
|-Stores a list of entrants who have received an invitation to the event.|-Event|
|-Adding entrants to the list.| |
|-Removing entrants from the list.| |
|-Getting the entrants from the list.| |

|Invitee List|
|---|
|Details|
| |

## Attendee List
|Attendee List| |
| ---------------- | ------------- |
| Responsibilities| Collaborators
|-Stores a list of entrants who have accepted an invitation to the event.|Event|
|-Adding entrants to the list.| |
|-Removing entrants from the list.| |
|-Getting the entrants from the list.| |

|Attendee List|
|---|
|Details|
| |

