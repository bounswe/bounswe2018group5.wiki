# Customer Meeting 1 - 15.02.2018

## Agenda
* Ask the questions about project to clarify every detail that we thought about

## Meeting Details
|||
|---------------|------------|
|Meeting Time | 16:00 - 17:20|
|Location | BM A4, North Campus|

### Attendees
* [[Enis Simsar]]
* [[Guliz Irem Gokceler]]
* [[Muhammed Emin Ayar]]
* [[Muhammed Emin Güre]]
* [[Alp Kaan Usen]]
* [[Oğuzhan Kırlar]]

## Meeting in Minutes

### Some Notes About The Project
* The main language of the project will be Java or Python.
* User can get his portfolio from third party applications.
* Instead of a single payment, clients can make seed payments. After a project is done, there will be link to the project in the both freelancer's and client's page.
* When a client creates a project the recommendation system will show him a number of freelancers according to his budget. This goes the same for a freelancer meaning when he opens the home page, he should see some recommended projects satisfying his salary range.   


### General
* Talked about the flow of the course semester long
	* No coding. 
	* Requirements -> use cases -> use case diagrams -> mock-ups -> ...
	* A homework about using APIs
* Focused on the importance of issues, weekly personal logs, and organization over the content of personal logs.
* The first requirement will be draft and it will iteratively be updated with the feedbacks.

### Project Q&A
> The meeting was open to any other group with the same project. So, the questions here are a combined version of the questions asked from everybody in the meeting.

* Will the project be open for any job or limited job categories?
	* It will be limited to the jobs like software development, design etc. will be the aim of the project. Not like housekeeping or sth like that.
	 
* Will there be any blocking for outlier jobs posted?
	* No. But if flagging those jobs will be available, it would be good to isolate those spams.

* Will all jobs be visible to everyone?
	* Hiding parts of content like attachments by the creator of job would be good.

* How will the conflicts between freelancers and clients be solved?
	* There might be a system as support ticket or report functionality. But use predefined topics like
		* Client didn't send the money
		* I didn't like the final submission of the project
		* Client always asks for more
		* Deadline passed
		* Other (It must be an option as well)
* Should we delete accounts with low ratings?
	* No. Let the project be at liberty.
* Can the deadlines be changed at the time of bidding period?
	* Yes. 
* There will be a price up-limit for the jobs. But will the bids over that price be visible and available to the client?
	* Yes. They might agree on any other price. There is no limit on the system side.
* How will the recommendation system be?
	* There should be a recommendation engine that works with the parameters like related tags, budget. Freelancer should also see a digest on the homepage with the jobs from recommendation system.
* How should be the user roles? Should every user choose a user type?
	* No. A feature like switching between user types without creating a new user should be available.
* How will we progress throughout the semester?
  * We won't be coding this semester. However there may be a homework to learn how to use several APIs. Mainly we will decide requirements, analyse use cases, create use case diagrams etc.
* How will the application look like to a guest user?
  * It's up to you. However there should be some differences between a registered user and a guest. It would be better if you have something to attract a guest user though.
* How will semantic tagging work ?
  * Every tag has a keyword and a context. You will use some APIs to define these contexts. Recommendation and search mechanisms will use these tags. You should list the results of these mechanisms in a context related system( list the first level relational results first then the second level and so on ). An example would be like this: when user types python you ask the keyword to the API and show the user suggested contexts.
* After bidding phase of a project is done, can the owner change the project?
  * If this happens you will suspend the project and send notification to the bidder. If they agree to proceed with the new version, project continues.
* Should the system include instant messaging feature?
  * No, messaging would be better if it is like mailing system.
* Will there be a user verification system?
  * Not necessarily but you can do mail verification if you like.
* After taking a job a user wants to complaint. What kind of complaint mechanism should we have?
  * Complaint system consists of pre-defined problems. But also an _other_ option with a text box to define the problem.
* If a user is rated by few people and has high rating it doesn't sounds right to put him on the top of the list. What can we do about this ?
  * To prevent this you can come up with a function which gives a high weight to the number of users rated that person.
* Should all the communication be through our system?
  * It would be better that way since it enable us to keep track of the conversations and we can evaluate complaints easily.
* Should we consider admin as a user type and include it in requirements?
  * Yes.
* Should we exaggerate the requirements part?
  * Write everything you can accomplish and even put some on top of it.
* How will the payment system work?
  * We will simulate a payment system.
* When creating a job can a user suggest it to a specific user?
  * Yes.
