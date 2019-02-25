# FurCoNZ Site Requirements

## Basic

- Front Page - supports posts, aggregation of Instagram, Facebook, twitter
- Static Pages - Ability to build static pages, turn them off and on "published" or "unpublished" - allowing us to build the pages and test as admins, then publish once they're ready.
- Login - Federation to Facebook, Google (federated to nzfurs login)
- Forms - can submit form and be added to the MailChimp lists for volunteers and activities
- Support Pictures and Albums - users expect to see pictures of the accommodation on the ticket type.
- User Picture - User can select from a number of pre-made icons to represent themselves - would prefer 0 uploads from users.
- User Information - Gather Legal First Name, Legal Last Name, Preferred Name, Furry Name - automatically fill in furry name when completing order.  We found furry name and preferred name crucial because some individuals would refuse to use RL name or had a deadname they no longer preferred.
- Capcha on any submission form - some verification, furconz.co.nz is yearly hit bigtime with bots and capcha seems to stem the tide
- Pronouns in profile - We'd like to be sure of people's pronouns when addressing them.
- Easily Skinnable with CSS or something like Bootstrap


## Ticketing System

- Multiple Ticket - users can check out with multiple tickets but require a username or email address against each one.
- SKUs for Tickets - Users can select different tiers of tickets, ticket options gives different SKUs.  Example: FCNZ20REGULAR
- Meals - Selections for Different Meal Types - Vegetarian, Gluten Free, Dairy Free - possibly a combination of those options - these selections could change dependent on the venue.  We will have to go with their catering options.
- Allergies - fish. Nut. capture allergies and or other medical information.  Allergy information needs to be gathered separately from Meal constraints.
- Cabin Assignments on Tickets - we'd like to be able to put cabin assignments on ticket info.  Display cabin assignment on the ticket. Allow attendees and be able to see who's rooming with them.
- Group together - groups like to room together, give them some sort of way to see who's rooming with them (username?)
- Descriptions for each type of ticket - plain HTML, just need some place to describe what's included in each ticket.
- Store "page" that just lists all the ticket types - we'll keep t-shirts and things printed on demand with PrintMighty or similar.


## Checkout System

- Cart System - ability to add items to cart and checkout.
- Inventory System - ability to hide products based on their inventory (Inventory 0 hides product, can't check out if a product has no inventory, hides "add to cart")
- Allow others to pay for another's ticket.  Redeemable ticket links sent to individuals who had their tickets purchased for them.


## Order System

- Order View - ability to see orders, order status, manually change order statuses, add products. We liked being able to sort the order list.  Date, email, Status, owing (if they paid in a series of deposits we were able to see how much was left owing) � Maybe break it down by ticket so we have a comprehensive list, especially if tickets are being paid by another person.
- Drill Down into Each Order - being able to look into each order
- Export attendees in excel. First name, Last name, Furry Name, Preferred Name, Cabin Assignment, Meal Preference, Ticket Type.

## Payment System

- Support Bank Transfer - this is still our #1 way of getting payments to and from the site.  In the past we had the last page the bank transfer details if they selected Bank Transfer - people weren't paying attention to the page and it needed to be emailed out - so we made it available on every invoice.
- Paypal or Stripe - this may be a challenge due to rules and financial constraints, one or the other.  This payment type will need to add the 2.5+.$30 for Stripe and the 3% charge for Paypal if we're allowed to use this again.
- Collect and Register manual payments - Bank Transfer needs manual payments.  We liked the ability to register a payment on the order, how much it was, and then calculate how much is still owing.


## Checkout

- Checkout Line by Line - Piecemeal information input (expose inputs as they're completed)
- Cart reminders that tickets have not been paid for, if cart is abandoned.  Countdown timer perhaps?
- Empty Carts - empty cart at the end of a period of time - may have a countdown.  Ideally we'd like to not tie up tickets any more than 30 minutes.
- Staff discount?

## Email Invoices

- Email Invoice to User via email - advise how much is still owing (if any), Bank Transfer details.

## Age Verification

- Capture age over 18 or under. 18 and over. 16 and 17. 15 and under.  15 and under are not allowed to stay at the campsite without an adult.
- Minors under 15 must be accompanied by an adult.  We'd like to automatically send out the parental consent form for anyone under 18.
- Ideally if we could force Minors 15 and under to add a ticket that matches their own ticket type - Day Pass for a Day Pass, and fill in their parents information on that second ticket, or prevent them from checking out until they have a ticket matching their ticket type. Minors 15 and under must have a parent accompany them.

## Volunteering

- Coordinating Volunteers was sort of last minute, we'd like to build it in from the start.  We're currently using a mailchimp form (and bot) to pass on volunteer information.
Ideally we'd like people to see what they've volunteered for and what time slot so they know when to show up.

## Events

- Timetables never worked for us - COD had issues with NZ/US time and would always try to convert to UTC (it was horrific). Ideally we'd have some set "rooms" with times from 8 AM to 12 PM. Games Room, Artist Alley, Media Room, Lecture Hall, Cafeteria. We may need to change the names based on the location.
- Events - we'd like to make a list of events and have users see what they volunteered to run.  We have a list of basics that we gather - preferred date/time, technology requirements, etc. We'd like to associate it with a user - breaking out to a page we had the Title, Description, person running, and the track
- Tracks - We'd like to group some items by track - Outdoor, Games, Arts and Crafts, Social - it'd just be another way of grouping the events/activities

## Nice to Have

- Ticketing - PDF "ticket" with their details and cabin assignment
- App - allow users to download their ticket offline, maybe the map of the campsite offline.  It'd be great if we could automatically download the map, conbook, schedule of events - allow them to carry information with them and not rely on printouts.
- Badges - Badges if attendees have attended years prior.  Automatically add a badge for anyone who has a paid and completed ticket for the current year.
