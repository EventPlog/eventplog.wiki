## 14th May - 28th May


|Target Release| Incremental demos|
|--------------|------------------|
|Document Status | Draft |
|Document owner | Innocent Amadi |
|Primary stakeholder | - |
|Designer | Unassigned |
|Developers | Oluebube |
|Senior Engineer | |
|Target Due Date | 28th May 2018 |
| Tech Team Lead | - |


## Goals

Allow Charles easily check into an event by filling a form or scanning a code.


## Background and strategic fit

In our mission to help organizers and guests work together to improve the quality of meetups, we would be improving the quality of check-ins by allowing Charles check into an event by clicking a check-in button or scanning a code on messenger.

## Assumptions (Product and Dev)
* We have a way to import a list of guests that RSVPed with some other platform.
* We have check-in by scanning code satisfactorily functional.
* Prosper would prefer to give priority check-in to people who RSVPed.
* For people who didn’t bring their devices, Prosper wouldn’t mind their friends helping them check-in by filling the form on their own devices.
* Prosper would love to send a personalized onboarding message to guests as soon as they check into an event.
* It might be convenient for Charles to leverage an application he already uses - messenger - to sign in.


## Requirements

Actions flow charts => 

System architecture overview =>

UML Diagram =>

|# | Title | User Story | Details | Notes |
|---|---|---|----| --- |
|1. |Charles can scan a code on messenger to check into an event. | As a user, I can scan a code on messenger to check into an event. | <ul><li>We need to note when Charles signs in with the bot.</li><li>When Charles signs in, he should see the event-specific onboarding message, or a default if the former doesn’t exist.</li></ul>| |
|2. |Prosper can visit the `/events/:id/guests` route and see a dynamic list of guests, and their checked-in status | As a user, when I click on the `/events/:id/guests` route, then I should see a list of guests and their checked-in status | <ul><li>Static page should match mockup</li></ul>| |
|3. |Admin can visit fb analytics and see how much views the guests page is getting | As an admin, I can visit the fb analytics page and see how much views the guests page is getting | <ul><li>Admin can make a funnel and draw insight from data collected from fb analytics</li><li>Organizers can also know where a check-in happened from.</li></ul>| |
|4. |Prosper can visit  the `/events/:id/guests` route and see a dashboard of how many invited guests exists, how many are checked in (further breaking this into bot and form), how many have given feedback. | As an organizer, I can visit the event guests route and see a dashboard of how many invited guests exists, how many are checked in (further breaking this into bot and form), how many have given feedback. | <ul><li>Event list should be paginated at 25 by default.</li></ul>|Discuss with Product on this. |