## Actor Classes

### **Class: Entrant**
Collaborators: Profile, QRScanner, WaitingList, GPSManager, Notification, EntrantLocation

| Responsibility |
| :--- |
| - Maintain personal profile |
| - Scan QR codes to view event details |
| - Join/Leave a Waiting List for an event |
| - Provide geolocation data when joining if required |
| - Accept or decline an invitation after being chosen |
| - View status (Waiting, Selected, Cancelled) |

---

### **Class: Organizer**
Collaborators: Event, QRCodeGenerator, LotteryEngine, WaitingList, EnrolledList

| Responsibility |
| :--- |
| - Create and publish new events |
| - Generate QR codes for event promotion |
| - Set lottery constraints (Capacity, Deadlines) |
| - Trigger the sampling/drawing process |
| - Manage the final attendee list and cancel participants |

---

### **Class: Administrator**
Collaborators: FirebaseManager, Event, Entrant, Organizer

| Responsibility |
| :--- |
| - Manage system-wide infrastructure |
| - Remove inappropriate events or profiles |
| - Oversee system integrity and roles |

---

## Core Logic & Data Classes

### **Class: Event**
Collaborators: ImageUploader, Organizer, LotteryEngine, WaitingList, EnrolledList, InvitedList, CancelledList

| Responsibility |
| :--- |
| - Store metadata (Name, Price, Dates, Poster) |
| - Link to a specific Organizer |
| - Track registration status (Open/Closed) |
| - Maintain references to all associated lists |

---

### **Class: WaitingList**
Collaborators: Entrant, GPSManager, LotteryEngine

| Responsibility |
| :--- |
| - Hold a collection of interested Entrants |
| - Store geolocation data for each entrant entry |
| - Provide a pool of candidates for selection |

---

### **Class: InvitedList**
Collaborators: LotteryEngine, Notification

| Responsibility |
| :--- |
| - Track Entrants who have been selected by the lottery |
| - Monitor acceptance/decline responses from Entrants |
| - Trigger redraws when an Entrant declines |

---

### **Class: EnrolledList**
Collaborators: InvitedList, Event, DataExporter

| Responsibility |
| :--- |
| - Store Entrants who accepted their invitation |
| - Enforce capacity limits for the event |
| - Provide enrolled data for export |

---

### **Class: CancelledList**
Collaborators: InvitedList, Notification

| Responsibility |
| :--- |
| - Track Entrants who declined or were removed |
| - Notify affected Entrants of their cancellation |

---

### **Class: LotteryEngine**
Collaborators: WaitingList, InvitedList, Event

| Responsibility |
| :--- |
| - Randomly select participants from the Waiting List |
| - Move selected Entrants to the Invited List |
| - Ensure selection fairness and capacity limits |

---

## Infrastructure Classes

### **Class: FirebaseManager**
Collaborators: Event, Entrant, Organizer, Administrator, ImageUploader

| Responsibility |
| :--- |
| - Synchronize event and user data in real-time |
| - Handle authentication and role-based access |
| - Store and retrieve event poster images |

---

### **Class: NotificationService**
Collaborators: LotteryEngine, Entrant, Event

| Responsibility |
| :--- |
| - Alert Entrants when they are sampled |
| - Alert Entrants if they were not selected |
| - Remind Entrants of upcoming deadlines |

---

### **Class: Notification**
Collaborators: NotificationService, Entrant, Event

| Responsibility |
| :--- |
| - Store the content and type of a single notification |
| - Track whether the notification has been read |
| - Link notification to a relevant event or list |

---

## Utility & Supporting Classes

### **Class: QRScanner**
Collaborators: Event, Entrant

| Responsibility |
| :--- |
| - Interface with device camera to capture codes |
| - Decode QR data into a usable Event ID |
| - Handle errors for invalid or corrupted codes |

---

### **Class: ImageUploader**
Collaborators: FirebaseManager, Event

| Responsibility |
| :--- |
| - Compress and format images for storage |
| - Retrieve image URLs for display in the app |

---

### **Class: GPSManager**
Collaborators: EntrantLocation, Event

| Responsibility |
| :--- |
| - Request and verify device location permissions |
| - Capture current latitude/longitude coordinates |

---

### **Class: EntrantLocation**
Collaborators: Entrant, Event, WaitingList

| Responsibility |
| :--- |
| - Store latitude/longitude for a specific Entrant entry |
| - Compare stored location against event geo-requirements |
| - Provide location data to the Waiting List entry |

---

### **Class: QRCodeGenerator**
Collaborators: Event, FirebaseManager

| Responsibility |
| :--- |
| - Convert Event metadata into a unique QR code image |
| - Save generated QR codes to the device or cloud |

---

### **Class: Profile**
Collaborators: FirebaseManager, NotificationList

| Responsibility |
| :--- |
| - Display and edit user data (Name, Email, etc.) |
| - Display event participation history |

---

### **Class: NotificationList**
Collaborators: Notification, Entrant, Profile

| Responsibility |
| :--- |
| - Store all notifications for a given Entrant |
| - Mark notifications as read or dismissed |
| - Provide notification history for profile display |

---

### **Class: DataExporter**
Collaborators: EnrolledList

| Responsibility |
| :--- |
| - Compile enrolled Entrant data into CSV format |
| - Trigger the Android system Share or Save intent |