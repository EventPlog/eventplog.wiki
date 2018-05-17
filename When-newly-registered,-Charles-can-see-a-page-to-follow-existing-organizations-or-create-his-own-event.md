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
|Project Mgt Board | [##3973198](https://www.pivotaltracker.com/n/projects/2171549/epics/3973198)


## Goals

Better onboard Charles into EventPlog by allowing him see a page to follow existing organizations or create his own event.


## Background and strategic fit

To help Charles become an active part of the ecosystem, we should show him organizations he might want to follow or help him create a new event, so he can see an events page populated with events from communities he cares about.

## Assumptions (Product and Dev)
* New signups are either Prosper or Charles (organizer or participant in the ecosystem).


## Requirements

Actions flow charts => 

System architecture overview =>

UML Diagram =>

## Mockups

To view an image full screen, right click on it and click on 'Open image in new tab'

### Join-a-community page - Desktop HD

![](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/Join%20a%20community%20page%20-%20desktop.png)

|# | Title | User Story | Details |
|---|---|---|----|
|1. |When Charles has no event or isn't following any group, Charles can sign into the app and be redirected to the `/join-a-community` route. | As a user who has no event or community, when I log into app, then I will be redirected to the `/join-a-community` route to see a static page that matches mockup | <ul><li>Page should be deployed in staging.</li></ul>|
|2. |Charles can visit the `/join-a-community` route and see a page that dynamically shows suggestions of communities to join. | As a user, when I  visit the `/join-a-community` route, then I should see a dynamically loaded list of communities to join. | <ul><li>Community list should match available community list on the backend.</li><li>Feature should be available on staging for User Acceptance Test (UAT). </li></ul>|
|3. |Charles can visit the `/join-a-community` route and click on a join button beside the name of a community to join it. | As a user, when I visit the `/join-a-community` route, then I should be able to click a button to join a community | <ul><li>Feature should be available on staging for UAT.</li></ul>|
|4. |Charles can visit the `/join-a-community` route and click a button to be taken to `/events/new` page. | As a user, when I  visit the `/join-a-community` route, then I should be able to click a button to be taken to the `events/new` page | <ul><li>Feature should be available on staging for User Acceptance Test (UAT). </li></ul>|
|5. |Charles can visit the `/join-a-community` route and click a `Done` button to be taken to `/events` page. | As a user, when I  visit the `/join-a-community` route, then I should be able to click a `Done` button to be taken to the `events` page | <ul><li>Feature should be available on staging for User Acceptance Test (UAT). </li></ul>|
