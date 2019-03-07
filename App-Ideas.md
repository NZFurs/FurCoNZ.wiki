None of these things will necessarily happen. This is a stretch goal.

# Attendees
* Show ticket
* Update profile
* Let staff know they're arriving/going off site
  * This should also work via SMS (i.e. send "159 AWAY" or "45 HERE" to +64210987654)
* Site Map
* Schedule (with alerts)
* Announcements
* FAQ / Rules
* Allow attendees to scan other's badges via QR code (or NFC?) 
  * _This sends a request to the other party to allow/deny their choice of contact details to be shared into a "contact book"

# Staff
* Allows reg staff to check in attendees
* Allows staff to see list of all attendees
* Allows all staff to scan badges (or click in list) to show profile:
  * Attendee name
  * Ticket status
  * Allergens/Dietary Requirements
  * Staff notes
  * Photo?
* Allows staff to see who is off-site (and update this list)
* Request attendee location? (only available on request, opt-in)

----

# Technical details
* App needs to work offline due to likely poor reception:
  * Downloads a "database" of the following things:
    * General (any authed attendee) info
      * Rules
      * Map
      * Announcements
      * Events
    * Staff only info
      * Attendee list
      * Off-site attendees list
      * Staff notes
      * Staff announcements
    * User-specific info
      * Ticket deets
      * Users in personal contact list (+ their shared deets)
  * Uploads a list of "actions" for the server to process in order, such as
      * User heading off-site/coming back
      * User reged by staff
      * Staff note added to user
      * User requests another user's details