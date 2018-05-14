## 3rd Feb - 19th Feb


|Target Release| Incremental demos|
|--------------|------------------|
|Document Status | Draft |
|Document owner | Innocent Amadi |
|Primary stakeholder | A member of the PR team |
|Designer | Unassigned |
|Developers | Sofien, Chineze, Rolake, TJ |
|Senior Engineer | |
|Target Release Date | 29th June, 2017 |
| Tech Team Lead | Sofien |


## Goals

Get test coverage to 50% on the frontend.


## Background and strategic fit

As we move towards faster code delivery to prod, we have to make sure we’re building systems that are reliably and and not in the least fragile.

## Assumptions (Product and Dev)
* Continuous Integration for tests and lints is configured.
* Heroku deployment pipeline is setup.


## Requirements

|# | Title | User Story | Details | Notes |
|---|---|---|----| --- |
|1. |Write tests for events components | Complete tests for all files in `src/js/components/events` | <ul><li>Tests for react components</li><li>Tests for reducers and actions</li></ul>| |
|2. |Write tests for check-ins components | Complete tests for all files in `src/js/components/check-ins` | <ul><li>Tests for react components</li><li>Tests for reducers and actions</li></ul>| |
|3. |Write tests for auth utils | Complete tests for all files in `src/js/auth` | <ul><li>Tests for actions</li><li>Tests for privateActions and index</li></ul>| |
|4. |Write tests for headers components | Complete tests for all components src/js/components/headers | <ul><li>Tests for react components</li></ul>| |
|1. |Write tests for utils | Complete tests for all components src/js/utils | <ul><li>Tests for validator.js</li><li>Tests for webAPI.js</li></ul>| |