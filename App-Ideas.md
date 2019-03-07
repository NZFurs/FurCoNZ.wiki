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
* When a new "update" is made, it's done by taking the "seed" JSON and applying every action to it until it is mutated to the result
  * The next version repeats the above
* Could possibly broadcast encrypted updates via BTLE in situations where reception sucks
  * Need to provision encryption keys per device, maybe broadcast message containing message key encrypted with device keys?

## Example JSON:

### General messages (sent to all)
```json
{
    "version": 559,
    "rules": "html",
    "events":
    [
        {
            "name": "some event",
            "start": "2020-01-20T15:00:00+1300",
            "stop": "2020-01-20T16:00:00+1300",
            "notes": "html"
        },
        {
            "name": "some other event",
            "start": "2020-01-20T17:00:00+1300",
            "stop": "2020-01-20T18:00:00+1300",
            "notes": "html"
        }
    ],
    "annoucements": [
        {
            "announced_at": "2020-01-20T17:00:00+1300",
            "message": "Chicken nuggets are being replaced with an alternative food tonight. Someone let TC into the freezer and they have all disappeared."
        }
    ]
}
```

### Staff-only JSON
```json
// tbd
```

### User-specific JSON
```json
{
    "my_ticket": {
        "id": "983297dbc123aef3092",
        "ticket_id": 3,
        "furry_name": "Staff Meow"
    },
    "contacts":
    [
        {
            "id": "ab9309712bef28912d",
            "ticket_id": 45,
            "furry_name": "TC Foxtaur",
            "detailed_shared":
            [
                {
                    "field": "telegram",
                    "value": "tcfox"
                },
                {
                    "field": "twitter",
                    "valuoe": "tcfoxtaur"
                }
            ]
        }
    ]
}
```

### Action (sent by app to server)

```json
{
    "action": "offsite_update",
    "subject": "a902348dbae45",
    "timestamp": "2020-02-20T19:05:45+1300",
    "params": [
        {
            "key": "status",
            "value": "AWAY",
        }
    ]
}