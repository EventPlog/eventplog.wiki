## 24th May - 28th May


|Target Release| Incremental demos|
|--------------|------------------|
|Document Status | Draft |
|Document owner | Innocent Amadi |
|Primary stakeholder | - |
|Designer | Unassigned |
|Developers | Innocent, Oluebube, Anayo |
|Senior Engineer | |
|Target Due Date | 11th June 2018 |
| Tech Team Lead | Innocent Amadi |
|Project Mgt Board | 


## Goals

Charles can login on [Eventplog](eventplog.com) and navigate through the static versions of all pages.


## Background and strategic fit

To move insanely quicker with building out the product before end of June, implementing static versions of the site would be the go-to strategy.

## Assumptions (Product and Dev)
* Authentication system is complete.
* Staging environment is setup and ready to go.


## Requirements

Actions flow charts => 
[User flow prototyping video](https://youtu.be/QYxu60PL8uU)

System architecture overview =>

UML Diagram =>

|# | Title | User Story | Details |
|---|---|---|----|
|1. |When Charles logs in, Charles can be taken to his (static) event page | As Charles, when I login, I will be redirected to the `/events` route to see a [static page that matches my event page mockup](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Charles'%20Events%20Page.png) | <ul><li>Page should be deployed in staging.</li><li>Page should [be responsive](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Charles'%20Event%20Page%20-%20Mobile.png).</li></ul>|
|2. |Charles can click on a community menu on the `/events`  page and be the taken to a static communities page. | As Charles, when I  click on the `communities` menu item or visit the `/communities` route, then I should be taken to a [static communities page that matches mockup](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Communities%20Page.png) | <ul><li>Page should be deployed on staging.</li><li>Page should [be responsive](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Communities%20Page%20-%20Mobile.png). </li></ul>|
|3. |Charles can click on a community to view [the static community page](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Community%20Page.png). | As a user, when I click on a community, then I should be redirected to a static page in `/communities/:id-name` route [that matches mockup](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Community%20Page.png). | <ul><li>Page should be available on staging.</li><li>Page should [be responsive](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Community%20Page%20-%20Mobile.png).</li></ul>|
|4. |Charles can click on an event to view a static event page. | As a user, when I click on an event, then I should be directed to the `/communities/:id-name/events/:id` to view a static page [that matches mockup](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Event%20Page.png).| <ul><li>Feature should be available on staging. </li><li>Page should [be responsive](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Community%20Event%20Page%20-%20Mobile.png).</li></ul>|
|5. |If Charles is part of the organizing team of an event, then he can click on the backstage button on the event page to go backstage. | As part of the organizing team of an event, when I click on the backstage button on the event page then I should be redirected to `/communities/:id-name/events/:id/backstage` to view the static backstage [that matches mockup](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Event%20BackStage%20-%20Planning.png). | <ul><li>Feature should be available on staging</li><li>Page should be responsive.</li></ul>|


## Mockups

To view an image full screen, right click on it and click on 'Open image in new tab'

### Charles' Event Page

![](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Charles'%20Events%20Page.png)

### Charles' Event Page mobile

<img src="https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Charles'%20Event%20Page%20-%20Mobile.png" width="250" />

### Communities Page

![](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Communities%20Page.png)


### Communities Page Mobile

<img src="https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Communities%20Page%20-%20Mobile.png" width="250" />


### Community Page

![](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Community%20Page.png)

### Community Page moibile

<img src="https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Community%20Page%20-%20Mobile.png" width="250" />

### Event Page

![](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Event%20Page.png)

### Event Page Mobile

<img src="https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Community%20Event%20Page%20-%20Mobile.png" width="250" />

### Event Backstage (Planning)

![](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Event%20BackStage%20-%20Planning.png)

### Event Backstage (Guests)

![](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Event%20BackStage%20-%20Guests.png)

### Terms and conditions

![](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/static-pages-epic/Terms%20and%20Conditions%20Page.png)