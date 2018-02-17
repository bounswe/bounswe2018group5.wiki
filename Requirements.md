## Functional Requirements

* ### 1. User requirements
    
    * **1.1. Guest User**

        * **1.1.1.** Guest users shall be able to see the total number of jobs, freelancers, clients and total earnings of freelancers.

        * **1.1.2.** Guest users shall be able to view public job offers.

        * **1.1.3.** Guest users shall be able to sign up anytime.

        * **1.1.4.** Guest users shall be able to search job offers according to client, tags, topic, job status (closed or open), estimated budget and deadline.

        * **1.1.5.** Guest users shall not be able to send messages to registered users, using the messaging system of the platform.

        * **1.1.6.** Guest users shall not be able to rate or comment on registered users.

        * **1.1.7.** Guest users shall not be able to report job offers and registered users, and bid on any job offers.

    * **1.2. Admin User**

        * **1.2.1.** Admin users shall be able to view any registered user account, job offer, rating, comment and report.

        * **1.2.2.** Admin users shall be able to block or remove any registered user account.

        * **1.2.3.** Admin users shall be able to view messages between registered users.

        * **1.2.4.** Admin users shall be able to message any registered user.

        * **1.2.5.** Admin users shall be able to edit, block or remove any job offer.

        * **1.2.6.** Admin users should be able to generate a report about jobs, freelancers and clients.

        * **1.2.7.** Admin users should be able to search job offers according to client, tags, topic, job status (closed or open), estimated budget and deadline.

    * **1.3. Registered User**

        * **1.3.1.** Registered users shall be able to login.

        * **1.3.2.** Registered users shall be able to update their personal information and password.

        * **1.3.3.** Registered users shall have a virtual wallet.

            * **1.3.3.1.** Registered users shall be able deposit money to and withdraw money from their virtual wallet.

        * **1.3.4.** Registered users shall be able to switch between two user types, which are freelancer and client.

            * **1.3.4.1. Freelancer**

                * **1.3.4.1.1.** Freelancers shall be able to create a profile page with profile picture, personal information, semantic tags for their interests and skills, and a portfolio.

                * **1.3.4.1.2.** Freelancers shall be able to search for job offers according to client, tags, topic, job status (closed or open), estimated budget and deadline.

                * **1.3.4.1.3.** Freelancers shall be able to view a job offer in its entirety.

                * **1.3.4.1.4.** Freelancers shall be able to receive their payments via the virtual wallet.

                * **1.3.4.1.5.** Freelancers shall be able to view any registered user profile page.

                * **1.3.4.1.6.** Freelancers shall be able to message any registered user.

                * **1.3.4.1.7.** Freelancers shall be able to report any registered user account and any job offers.

                * **1.3.4.1.8.** Freelancers shall be able to see recommended job offers according to their personal information.

                * **1.3.4.1.9.** Freelancers shall be only able to rate and comment on a client after a job is finished.

                * **1.3.4.1.10.** Freelancers should be able to connect their LinkedIn profile to their account.

            * **1.3.4.2. Client**

                * **1.3.4.2.1.** Clients shall be able to create a job offer with topic, semantic tags, deadline, estimated budget, and also upload attachments about the job.

                * **1.3.4.2.2.** Clients shall be able to choose a freelancer's bid for a job offer.

                * **1.3.4.2.3.** Clients shall be able to send a job offer to a specific freelancer.

                * **1.3.4.2.4.** Clients shall be able to change the visibility of their job offers to guest users, choosing either public or private.

                * **1.3.4.2.5.** Clients shall be able to pay freelancers with the balance of their virtual wallet.

                * **1.3.4.2.5.** Clients shall be able to see recommended freelancers, with similar experience, tags and portfolio information to their job offers.

## Non-functional Requirements

* ### 1. Usability

    * **1.1.** The language of the application shall be English.

* ### 2. Availability

    * **2.1.** The system shall have a Web application that supports the latest version of Firefox (currently 58.0.2 Firefox Quantum).

    * **2.2.** The system shall have an Android application that supports the latest version of Android (currently 8.1 
Android Oreo).

* ### 3. Semantic Tagging

    * **3.1.** The system shall utilize semantic tags in compliance with the latest W3C standards (accessed January 2018).

* ### 4. Third Party Integration

    * **4.1.** Python API shall be used for semantic tagging.

    * **4.2.** Android API shall be used for the native Android app.

    * **4.3.** Push notifications shall be used to notify users of possible changes of contracts.

* ### 5. Security

    * **5.1.** The system shall protect user passwords in a database using SHA-256 encryption.

    * **5.2.** The system shall block sources that send more than 5 requests per second, to prevent DDoS attacks.

    * **5.3.** The system shall check user queries for SQL injection attacks.

* ### 6. Reliability

    * **6.1.** The database shall be backed up daily and weekly.
    
        * **6.1.1.** Weekly backups shall be full backups.

        * **6.1.2.** Daily backups shall be differential backups.

    * **6.2.** The system should have monthly maintenance period of 3 hours.

    * **6.3.** The system shall recover fully from a crash in at most 24 hours.

    * **6.4.** The system shall have at least 99% uptime.

* ### 7. Scalability

    * **7.1.** The system should handle at least 10000 registered users.

* ### 8. Performance

    * **8.1.** The system should return all queries within at most 5 seconds to users with at least a 1 Mbps internet connection.

    * **8.2.** The system should not have visible lags while scrolling in the Web client.

* ### 9. Payment Methods

    * **9.1.** The system shall use 3D Secure authentication for payments.

* ### 10. Legal

    * **10.1.** The developers of the system shall not claim ownership of the projects. Clients will be able to choose a license of their choosing for their projects.