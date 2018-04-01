## Glossary

* **User:** A person that opens the Web application or Android client of the system. This person can be registered or unregistered.

* **Guest User:** A user that is unregistered, or not logged in to the system.

* **Admin User:** A user that is specially chosen by the developers, or other Admin Users, in order to maintain the system's content. They have more powers than other users, outlined in the Functional Requirements section below.

* **Registered User:** A user that has logged in to the system. They can be either Freelancers or Clients, explained below.

* **Password:** A string of characters that each Registered User has in order to log in to the system.

* **Valid Password:** A Password that consists of at least 8 alphanumeric characters.

* **Freelancer:** A user that wants to take on Projects for Clients in exchange for payment.

* **Client:** A user that wants post Projects to be done by Freelancers.

* **Project:** A set of tasks defined by a Client to be done by a Freelancer of the Client's choosing (provided that the Freelancer has made a Bid for that Project), before a certain deadline of the Client's choosing.

* **In Progress Project:** A project that has been assigned to a freelancer; a project which the owner (client) chose a freelancer who bidded for it 

* **Virtual Wallet:** A field that signifies how much money a Registered User has in the system.

* **Bid:** The act, performed by Freelancers on available Projects, showing the Freelancer is interested in taking on the Project. Each Bid comes with an amount of money that the Freelancer demands completing the Project.

* **Message:** A method of communication between two Registered Users, visible only to those two Registered Users and Admin Users.

* **Block:** The act, performed by Admin Users, of suspending any activity by or regarding the blocked party. Registered Users and Projects may be blocked.

* **Report:** The act, performed by Registered Users, of calling Admin Users to attention about content violating the Terms of Service.

* **Terms of Service:** The rules of the system that are necessary to accept in order to become a Registered User, and to comply with in order keep Registered User status. (To be defined later.)

* **Rate:** The act, performed by Clients on Freelancers, or by Freelancers on Clients, of giving integer points between 1 and 5 (inclusive), that corresponds to how well the latter adhered to the Project specifications. This is a one-time occurrence at the end of each completed Project.

* **Comment:** The act, performed by Clients on Freelancers, or by Freelancers on Clients, of giving feedback about the Project. This is a one-time occurrence at the end of each completed Project.

* **Profile Page:** A page that contains information about a Freelancer and a Client.

* **Semantic Tag:** A string that signifies some quality of the attached content.

* **Portfolio:** A certain set of Projects that were completed by a Freelancer and past experience of the Freelancer , that the Freelancer chooses to display on their Profile Page.

* **Seed Payment Method:** A payment method where Client sends some part of the total money to the Freelancer when a milestone is reached by the Freelancer.

* **Home Page:** The page that is shown to the Registered User when they log in. 

## A. Functional Requirements

* ### 1. User requirements
    
    * **1.1. Guest User**

        * **1.1.1.** Guest users shall be able to see the total number of projects, freelancers, clients and total earnings of freelancers.

        * **1.1.2.** Guest users shall be able to view public projects.

        * **1.1.3.** Guest users shall be able to sign up anytime.

        * **1.1.4.** Guest users shall be able to see most bided projects.

        * **1.1.5.** Guest users shall be able to see user testimonials.

        * **1.1.6.** Guest users shall be able to see implemented payment methods.

        * **1.1.7.** Guest users shall be able to search for projects.
            *  **1.1.7.1.** Guest users should be able to filter the searching results according to the rating and the price.


    * **1.2. Admin User**

        * **1.2.1.** Admin users shall be able to view any registered user account, project, rating, comment, and report.

        * **1.2.2.** Admin users shall be able to block or remove any registered user account.

        * **1.2.3.** Admin users shall be able to view messages between registered users.

        * **1.2.4.** Admin users shall be able to message any registered user.

        * **1.2.5.** Admin users shall be able to edit, block or remove any project.

        * **1.2.6.** Admin users shall be able to search for projects.

        * **1.2.7.** Admin users should be able to generate a report about projects, freelancers, and clients.

    * **1.3. Registered User**

        * **1.3.1.** Registered users shall be able to log in.

        * **1.3.2.** Registered users shall be able to update their personal information and password.

        * **1.3.3.** Registered users shall have a virtual wallet.

            * **1.3.3.1.** Registered users shall be able to deposit money to and withdraw money from their virtual wallet.
        * **1.3.4.** Registered users shall be able to search for projects and users.
            * **1.3.4.1.** Registered users should be able to filter the searching results according to the rating and the price.

        * **1.3.5.** Registered users shall be able to view a project in its entirety

        * **1.3.6.** Registered users shall be able to view any registered user profile page.

        * **1.3.7.** Registered users shall be able to message any registered user.

        * **1.3.8.** Registered users shall be able to report any registered user account and any projects.

        * **1.3.9.** Registered users on their home page:

            * **1.3.9.1.** Shall be able to access their profile page via a link.

            * **1.3.9.2.** Shall be able to search for projects and users.

            * **1.3.9.3.** Shall be able to see notifications.

            * **1.3.9.3.** Shall be able to access their wallet.

        * **1.3.10.** Registered users shall be able to create a profile page.
            
            * **1.3.10.1.** Registered users shall be able to add a profile picture to their profile page.

            * **1.3.10.2.** Registered users shall be able to share their personal information on their profile page.

                * **1.3.10.2.1.** Registered users shall be able to share their name and surname on their profile page.

                * **1.3.10.2.2.** Registered users shall be able to share their age on their profile page.

                * **1.3.10.2.3.** Registered users shall be able to share their gender on their profile page.

                * **1.3.10.2.4.** Registered users shall be able to share a short text about themselves on their profile page.

        * **1.3.11.** Registered users shall be able to switch between two user types, which are freelancer and client.

            * **1.3.11.1. Freelancer**

                * **1.3.11.1.1.** Freelancers shall be able to create a profile page.

                    * **1.3.11.1.1.1.** Freelancers shall be able to add semantic tags to their profile page for their interests and their skills.

                    * **1.3.11.1.1.2.** Freelancers shall be able to create a portfolio to be added to their profile page upon account creation.

                * **1.3.11.1.2.** Freelancers shall be able to see recommended projects on their home page.

                * **1.3.11.1.3.** Freelancers shall be only able to rate and comment on a client after a project is finished.
                * **1.3.11.1.4.** Freelancers shall be able to receive their payments via the virtual wallet.

                * **1.3.11.1.5.** Freelancers shall be able to choose to add the project to his portfolio after a project is finished.

                * **1.3.11.1.6.** Freelancers should be able to connect their LinkedIn profile to their account.

                * **1.3.11.1.7.** Freelancers shall be able to bid on a project.
                
                * **1.3.11.1.8.** Freelancers shall be able to see their ongoing projects.

            * **1.3.11.2. Client**

                * **1.3.11.2.1.** Clients on their home page:

                    * **1.3.11.2.1.1.** Shall be able to create a project.

                        * **1.3.11.2.1.1.1.** Clients shall be able to choose a topic for their project.

                        * **1.3.11.2.1.1.2.** Clients shall be able to choose a deadline for their project.

                        * **1.3.11.2.1.1.3.** Clients shall be able to specify an estimated budget for their project.

                        * **1.3.11.2.1.1.4.** Clients shall be able to upload attachments about their project.

                        * **1.3.11.2.1.1.5.** Clients shall be able to associate semantic tags with their project.

                    * **1.3.11.2.1.2.** Shall be able to see recommended freelancers.

                    * **1.3.11.2.1.3.** Shall be able to see projects with same or similar semantic tags while creating a project.

                * **1.3.11.2.2.** Clients shall be able to choose a freelancer's bid for a project.

                * **1.3.11.2.3.** Clients shall be able to send a push notification of their project to a specific freelancer.

                * **1.3.11.2.4.** Clients shall be able to change the visibility of their projects to guest users, choosing either public or private.

                * **1.3.11.2.5.** Clients shall be able to pay freelancers with the balance of their virtual wallet.

                * **1.3.11.2.6.** Clients shall be able to see recommended freelancers.

                * **1.3.11.2.7.** Clients shall be able to rate and comment on a freelancer only after their project has been completed by that freelancer.

                * **1.3.11.2.8.** Clients shall be able to change the details of the project within the bidding period.

* ### 2. System requirements

    * **2.1. Search**

        * **2.1.1.** The system shall rank the results for project searches.

            * **2.1.1.1.** The system shall rank the results for project searches according to client name.

            * **2.1.1.2.** The system shall rank the results for project searches according to topic.

            * **2.1.1.3.** The system shall rank the results for project searches according to associated semantic tags.

            * **2.1.1.4.** The system shall rank the results for project searches according to estimated budget.

            * **2.1.1.5.** The system shall rank the results for project searches according to project status.

            * **2.1.1.6.** The system shall rank the results for project searches according to deadline.

        * **2.1.2.** The system shall rank the results for user searches.

            * **2.1.2.1.** The system shall rank the results for user searches according to user name.

            * **2.1.2.2.** The system shall rank the results for user searches according to associated semantic tags.

        * **2.1.3.** The system shall support search with keywords

    * **2.2. Recommendation**

        * **2.1.1.** The system shall generate freelancer recommendations for clients with similar semantic tags and portfolio information to their projects.

        * **2.1.2.** The system shall generate project recommendations for freelancers according to the portfolio information and semantic tags they provided.
    
    * **2.3. Notification**

        * **2.3.1.** The system shall be able to send notifications to:
          * **2.3.1.1.** the freelancer, when:
             * **2.3.1.1.1.** a project that the freelancer bidded finished its bidding period, or the freelancer won the bid for a project that they bidded.
             * **2.3.1.1.2.** the freelancer got a message from a registered user.
             * **2.3.1.1.3.** a client notified the freelancer about a project.
             * **2.3.1.1.4.** a project that the freelancer is involved in changed status.
         * **2.3.1.2.** the client, when:
             * **2.3.1.2.1.** a freelancer bidded to a project that the client opened.
             * **2.3.1.2.2.** the client got a message from a registered user.
             * **2.3.1.2.3.** an in progress project that the client owns changed status.

    * **2.4. Payment**

        * **2.4.1.** The system shall allow users to use seed payment method.

    * **2.5. Wallet**

        * **2.5.1.** The system shall show all the transaction history to the registered users.

        * **2.5.2.** The system shall allow registered users to add funds to their wallet.

## B. Non-functional Requirements

* ### 1. Usability

    * **1.1.** The language of the application shall be English.

* ### 2. Availability

    * **2.1.** The system shall have a Web application that supports:

      * **2.1.1.** Chrome browser version 63 and up
      * **2.1.2.** Firefox browser version 58 and up
      * **2.1.3.** Opera browser version 50 and up

    * **2.2.** The system shall have an Android application that supports version 6.0 Android Marshmallow and later (used by 57.7% of Android Users according to February 5, 2018, Android Dashboard).

* ### 3. Annotations

    * **3.1.** The system shall utilize annotations in compliance with the latest W3C Web Annotation Protocol (accessed January 2018).

* ### 4. Third Party Integration

    * **4.1.** Android API shall be used for the native Android app.

    * **4.2.** Wikidata API shall be used for fetching semantic tags.

    * **4.3.** Push notifications shall be used to notify users of possible changes of contracts.
      * **4.3.1.** Chrome push notifications API for Web
      * **4.3.2.** Google push notifications API for Android 

    * **4.4.** LinkedIn API should be used for connecting user accounts to LinkedIn accounts and fetching information.

    * **4.5.** Smart Moderation API shall be used for preventing swear words on the user's comments.

* ### 5. Security

    * **5.1.** The system shall protect user passwords in a database using SHA-256 encryption.

    * **5.2.** The system shall block sources that send more than 5 requests per second, to prevent DDoS attacks.

    * **5.3.** The system shall check user queries against SQL injection attacks.

    * **5.4.** User account email shall be unique.

    * **5.5.** User account password shall be valid.

    * **5.6.** The system should use 3D Secure Payment for payments.

* ### 6. Reliability

    * **6.1.** The database shall be backed up daily and weekly.
    
        * **6.1.1.** Weekly backups shall be full backups.

        * **6.1.2.** Daily backups shall be differential backups.

    * **6.2.** The system should have monthly maintenance period of 3 hours.

    * **6.3.** The system shall recover fully from a crash in at most 24 hours.

    * **6.4.** The system shall have at least 99% uptime.

* ### 7. Scalability

    * **7.1.** The system should handle at least 10000 online registered users at any time.

* ### 8. Performance

    * **8.1.** The system should return all queries within at most 3 seconds to users with at least an 8 Mbps internet connection.

    * **8.2.** The system should draw every in frame at most 33ms (1000 ms/30 fps) to avoid being perceived as laggy.

* ### 9. Legal

    * **9.1.** Clients shall be able to choose a license for their projects.