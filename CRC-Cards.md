Attendees
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Attendees check in to the event by scanning QR codes which adds them to the attendance list.  | Event  |
| Attendees attend the event.  | Camera  |
| Add or edit information such as name, homepage, geolocation settings, and contact information to their profile using the profile system.  | QR Code  |
| Upload or edit a profile picture using the camera or uploading from device.  | Notification System  |
| Browse Events.  | Attendance List  |
| View event details and notifications.  | Map  |
| Attendees receive notifications from the organizer about the event.   | Profile System  |
| Once an attendee checks in their location is shown on a map.  | Scanner  |



Organizers
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Creates a new event.  | Event  |
| Generates a unique QR code for attendee check-ins.  | Notification System  |
| Reuses an existing QR code for attendee check-ins. | Attendees  |
| View the list of attendees who have checked in.| QR code|
| Send notifications to all attendees and receive alerts when milestones are hit.  | Camera |
| Upload an event poster, using a camera or uploading from a device.  | Attendance List |
| Can create a promotional QR code.  | Map  |
| Share a generator QR code image to other apps. | Alert |
| See how many times an attendee has checked into an event using the attendance list. | |



Administrator
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Browse or remove events.  | Event  |
| Browse or remove profiles in the profile system. | Profile System  |
| Browse or remove Images. |   |



Event
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Hold the event details such as title, date, location, pictures, and description.  | Firebase  |
| Attendees attend the event. | Attendees |
| Controlled by the organizer. | Organizer  |
| Monitored by administrator. | Administrator  |
| A QR code is used to see who checks in to the event.  | QR Code  |
| Event details stored in firebase. |   |
| An event can be categorized as either upcoming or past.|  |



Notification System
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Organizers send notifications.  | Organizers |
| Attendees receive the notification.| Attendees |



QR Code
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Sent to attendees by the organizer to check in to the event.  | Attendees |
| Attendees scan the QR Code using the scanner.| Organizer |
| Organizers share a QR code image to other apps.| Other apps|
| Promotional QR codes advertise the event. | Event |
| Once an attendee checks in using a QR code they join the attendance list. | Attendance List |
| Store the QR code in the firebase once it is created.| Firebase |
| Organizers have the option of copying a link to the QR code or printing it. | Scanner |



Attendance List
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Organizers can track attendance.  | Organizer |
| Attendee is added to the list once they check in by scanning the QR code.| QR code |
| Attendance is sent out as an alert to the organizer. | Attendees|
| Stored in the firebase database.  | Firebase|
| Each element of the list contains the attendee name, what time they have checked in, and how many times they have checked in.| Alert |



Map
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Shows the organizer where attendees are checking in from. | Organizer |
|  | Attendees|



Other Apps
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Have QR code shared with them.| QR code |



Firebase
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Storage database for storing event details.| Event |
| Storage database for attendee list.| Attendance List |
| Stores profile information using the profile system.| Profile System |
| Allows for real-time check-in status updates.| QR code |
| Stores QR codes.|  |



Profile System
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Attendees can upload profile pictures using the camera or uploading from device.| Firebase |
| Attendees can update information such as their name, homepage, email, phone number, geolocation, profile, birth date, address, camera permission.|Attendees|
| Firebase stores the profile system information.| Administrator |
| Administrators can browse or remove profiles.| Camera |



Alert
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Organizers can track real-time attendance and receive alerts for important events. | Organizer |
| |Attendance List|



Scanner
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Attendees can use the scanner to scan their QR codes. | Attendees |
| |QR Code|



Camera
***

| Responsibilities | Collaborators |
| ------------- | ------------- |
| Used to take photos.  | Profile System |
| Used by attendees and organizers to take pictures.  | Attendees |
| |Organizer|






