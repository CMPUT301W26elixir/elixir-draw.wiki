## Actor Classes

### Class: Entrant

| Responsibility | Collaborators |
| :--- | :--- |
| - Maintain personal profile <br> - Scan QR codes to view event details <br> - Join/Leave a Waiting List for an event <br> - Provide geolocation data when joining if required <br> - Accept or decline an invitation after being chosen <br> - View status (Waiting, Selected, Cancelled) | - Profile <br> - QRScanner <br> - WaitingList <br> - GPSManager <br> - Notification <br> - EntrantLocation |

---

### Class: Organizer

| Responsibility | Collaborators |
| :--- | :--- |
| - Create and publish new events <br> - Generate QR codes for event promotion <br> - Set lottery constraints (Capacity, Deadlines) <br> - Trigger the sampling/drawing process <br> - Manage the final attendee list and cancel participants | - Event <br> - QRCodeGenerator <br> - LotteryEngine <br> - WaitingList <br> - EnrolledList |

---

### Class: Administrator

| Responsibility | Collaborators |
| :--- | :--- |
| - Manage system-wide infrastructure <br> - Remove inappropriate events or profiles <br> - Oversee system integrity and roles | - FirebaseManager <br> - Event <br> - Entrant <br> - Organizer |

---

## Core Logic & Data Classes

### Class: Event

| Responsibility | Collaborators |
| :--- | :--- |
| - Store metadata (Name, Price, Dates, Poster) <br> - Link to a specific Organizer <br> - Track registration status (Open/Closed) <br> - Maintain references to all associated lists | - ImageUploader <br> - Organizer <br> - LotteryEngine <br> - WaitingList <br> - EnrolledList <br> - InvitedList <br> - CancelledList |

---

### Class: WaitingList

| Responsibility | Collaborators |
| :--- | :--- |
| - Hold a collection of interested Entrants <br> - Store geolocation data for each entrant entry <br> - Provide a pool of candidates for selection | - Entrant <br> - GPSManager <br> - LotteryEngine |

---

### Class: InvitedList

| Responsibility | Collaborators |
| :--- | :--- |
| - Track Entrants who have been selected by the lottery <br> - Monitor acceptance/decline responses from Entrants <br> - Trigger redraws when an Entrant declines | - LotteryEngine <br> - Notification |

---

### Class: EnrolledList

| Responsibility | Collaborators |
| :--- | :--- |
| - Store Entrants who accepted their invitation <br> - Enforce capacity limits for the event <br> - Provide enrolled data for export | - InvitedList <br> - Event <br> - DataExporter |

---

### Class: CancelledList

| Responsibility | Collaborators |
| :--- | :--- |
| - Track Entrants who declined or were removed <br> - Notify affected Entrants of their cancellation | - InvitedList <br> - Notification |
---

### Class: LotteryEngine

| Responsibility | Collaborators |
| :--- | :--- |
| - Randomly select participants from the Waiting List <br> - Move selected Entrants to the Invited List <br> - Ensure selection fairness and capacity limits | - WaitingList <br> - InvitedList <br> - Event |

---

## Infrastructure Classes

### Class: FirebaseManager

| Responsibility | Collaborators |
| :--- | :--- |
| - Synchronize event and user data in real-time <br> - Handle authentication and role-based access <br> - Store and retrieve event poster images | - Event <br> - Entrant <br> - Organizer <br> - Administrator <br> - ImageUploader |

---

### Class: NotificationService

| Responsibility | Collaborators |
| :--- | :--- |
| - Alert Entrants when they are sampled <br> - Alert Entrants if they were not selected <br> - Remind Entrants of upcoming deadlines | - LotteryEngine <br> - Entrant <br> - Event |

---

### Class: Notification

| Responsibility | Collaborators |
| :--- | :--- |
| - Store the content and type of a single notification <br> - Track whether the notification has been read <br> - Link notification to a relevant event or list | - NotificationService <br> - Entrant <br> - Event |

---

## Utility & Supporting Classes

### Class: QRScanner

| Responsibility | Collaborators |
| :--- | :--- |
| - Interface with device camera to capture codes <br> - Decode QR data into a usable Event ID <br> - Handle errors for invalid or corrupted codes | - Event <br> - Entrant |

---

### Class: ImageUploader

| Responsibility | Collaborators |
| :--- | :--- |
| - Compress and format images for storage <br> - Retrieve image URLs for display in the app | - FirebaseManager <br> - Event |

---

### Class: GPSManager

| Responsibility | Collaborators |
| :--- | :--- |
| - Request and verify device location permissions <br> - Capture current latitude/longitude coordinates | - EntrantLocation <br> - Event |

---

### Class: EntrantLocation

| Responsibility | Collaborators |
| :--- | :--- |
| - Store latitude/longitude for a specific Entrant entry <br> - Compare stored location against event geo-requirements <br> - Provide location data to the Waiting List entry | - Entrant <br> - Event <br> - WaitingList |

---

### Class: QRCodeGenerator

| Responsibility | Collaborators |
| :--- | :--- |
| - Convert Event metadata into a unique QR code image <br> - Save generated QR codes to the device or cloud | - Event <br> - FirebaseManager |

---

### Class: Profile

| Responsibility | Collaborators |
| :--- | :--- |
| - Display and edit user data (Name, Email, etc.) <br> - Display event participation history | - FirebaseManager <br> - NotificationList |

---

### Class: NotificationList

| Responsibility | Collaborators |
| :--- | :--- |
| - Store all notifications for a given Entrant <br> - Mark notifications as read or dismissed <br> - Provide notification history for profile display | - Notification <br> - Entrant <br> - Profile |

---

### Class: DataExporter

| Responsibility | Collaborators |
| :--- | :--- |
| - Compile enrolled Entrant data into CSV format <br> - Trigger the Android system Share or Save intent | - EnrolledList |

---