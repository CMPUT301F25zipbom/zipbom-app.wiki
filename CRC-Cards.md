# Entrant
| **Responsibilities** | **Collaborators** |
|------------------------|-------------------|
| Join / leave event waiting list |Event|
| Update personal information |User|
| Accept or decline invitations to register |QR Scanner|
| Scan event QR code | Waiting List |
| Recieve notifications from the events| Notification |

# User
| **Responsibilities** | **Collaborators** |
|------------------------|-------------------|
| Store personal info of the entrant like name, phone, email, and preferences | Entrant |
| Allow updates or delete of account | Event |
| Keep track of past registration and results | Database |

# Organizer
| **Responsibilities** | **Collaborators** |
|------------------------|-------------------|
| Create and manage events by setting dates and details | Event |
| Upload and update event posters | QR Scanner|
| Make QR codes for events | Notification |
| Notify all entrants on the event's invitee list| Database |
| Manage cancellations, replacements, and final lists | Lottery System |


# Notification
| **Responsibilities** | **Collaborators** |
|------------------------|-------------------|
| Send notifications to entrants and organizers | Entrant |
| Handle opting in and out settings for entrants | Organizer |
| Keep track and maintain logs of all notifications sent| Admin |
| Provide message templates for whether you win or lose and reminders | Lottery System |

# Lottery System
| **Responsibilities** | **Collaborators** |
|------------------------|-------------------|
| Randomly select entrants from the waiting list | Event |
| Handle redraws correctly when an entrant cancels or declines | Waiting List|
| Send notifications to entrants and organizers of the results | Notification| 
| Log selections to keep track | Organizer |
|| Database |
|| Entrant |

# QR Scanner
| **Responsibilities** | **Collaborators** |
|------------------------|-------------------|
| Generate a unique QR code to link evenet details | Event |
| Decode QR codes to get event details | Organizer |
||Admin|
||Lottery System|

# Event
| **Responsibilities** | **Collaborators** |
|------------------------|-------------------|
| Store event data like name, date, location, etc | Organizer|
| Track status of the lottery | Waiting List|
| Provide event details through QR codes | QR Scanner |

# Database
| **Responsibilities** | **Collaborators** |
|------------------------|-------------------|
| Handle all database operations | Event |
| Store QR data and event info | Organizer |
| | Admin |
|| Notification |
|| Entrant |
|| Waiting List |

# Admin
| **Responsibilities** | **Collaborators** |
|------------------------|-------------------|
| Remove events, profiles, images, QR data, facilities | Event|
| Browse and moderate all data | Database |
| View logs and notifications | Notification|

# Waiting List
| **Responsibilities** | **Collaborators** |
|------------------------|-------------------|
| Stores and manages list of entrants interested in an event |Event|
| Handles adding and removing entrant operations | Entrant|
||Lottery System|
| | Database| 