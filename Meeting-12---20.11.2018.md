# Meeting 12 - 20.11.2018

## Agenda
* Discuss Endpoints
* Discuss work done in Backend
* Discuss API documentation


## Meeting Details
|||
|---------------|------------|
|Meeting Time | 15:00 - 17:00|
|Location | BM A6, North Campus|

### Attendees
* [[Muhammed Emin Güre]]
* [[Enis Simsar]]
* [[Bahadir Oncel]]
* [[Muhammed Emin Ayar]]


## Meeting in Minutes
* We discussed the endpoints we currently have, went over each of them one by one, and decided to rename a couple of them:
  * remove `get` from endpoints wherever it was used
* We decided to add 2 endpoints for bidding:
  * POST /bid/add
    * Accepts a body with `project_id`, freelancer_id`, `offer`, `note`
  * POST /bid/accept
    * Accepts a body with `project_id`, `freelancer_id`
* We decided that delete endpoints should be soft delete because we might use the data for training our recommendation engine.
* We decided that search endpoint should accept the query with a query parameter.
* We decided to add 1 endpoint for rating:
  * POST rating/add
    * Accepts a body with `project_id`, `value`, `comment`
* We decided to add 2 endpoints for portfolio:
  * POST portfolio/add
  * DELETE portfolio/delete
* We decided to start researching WikiData for annotations.
* We decided to add project/finish endpoint for closing a project after it's done.
* We decided to add milestones property to project objects.

## Action Items
Person | Action Item | Deadline
------------ | ------------- | -------------
Backend Team | Implement changes | December 1