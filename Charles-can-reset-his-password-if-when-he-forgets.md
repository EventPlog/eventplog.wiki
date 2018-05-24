## 24th May - 28th May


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
|Project Mgt Board | [##3978590](https://www.pivotaltracker.com/n/projects/2171549/epics/3978590)


## Goals

Charles should be able to reset his password if/when he forgets.


## Background and strategic fit

-

## Assumptions (Product and Dev)
* Authentication system is complete.


## Requirements

Actions flow charts => 

System architecture overview =>

UML Diagram =>

## Mockups

To view an image full screen, right click on it and click on 'Open image in new tab'

### Forgot password page

![](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/Forgot%20password%20page.png)

### Reset Password page

![](https://github.com/TechMeetupsNG/frontend-designs/blob/master/eventplog/mockups/Reset%20password%20page.png)

|# | Title | User Story | Details |
|---|---|---|----|
|1. |When Charles visits the login screen, he can click on 'Forgot your password?' and be taken to a static page to reset it. | As Charles, when I click on 'forgot password' on the login screen, then I will be redirected to the `/password/forgot` route to see a static page that matches mockup | <ul><li>Page should be deployed in staging.</li></ul>|
|2. |Charles can visit the `/password/forgot`, submit his email address and receive an email with instructions to reset it. | As Charles, when I  visit the `/password/forgot` route, then I should be able to submit my email address and receive an email with instructions to reset it. | <ul><li>Link on email should redirect to `password/reset` page.</li><li>Feature should be available on staging for User Acceptance Test (UAT). </li></ul>|
|3. |Charles can click on the link on the reset-password email received and be redirected to a static page in `/password/reset` route that matches mockup. | As a user, when I click on the email link, then I should be redirected to a static page in `/password/reset` route that matches mockup. | <ul><li>Feature should be available on staging for UAT.</li></ul>|
|4. |Charles can click on the link on the reset-password email, type in a new password and click submit to reset his password. | As a user, when I click on the link on the reset-password email, then I should be directed to the `/password/reset` so I can type in a new password and click submit to reset my password.| <ul><li>Feature should be available on staging for User Acceptance Test (UAT). </li></ul>|
|5. |Charles should be redirected to the login page after password reset | As a user, when I reset my password, then I should be redirected to mockup. | <ul><li>Feature should be available on staging for User Acceptance Test (UAT). </li></ul>|
