# Test Case ID: CREATE_PROJECT

**Reference to Requirement:** 1.3.11.2.1.1.

**Module Name:** Project

**Priority:** High

**Title:** Project Creation Test Case

**Designed by:** Muhammed Emin Ayar

**Tested by:** 

**Design Date:** 01.04.2018

**Test Date:**

**Preconditions:** User shall be signed in and in client mode.

Case ID | Test Scenario | Steps of Testing | Test Input | Expected Output | Actual Output | Pass\Fail
------------ | ------------- | ------------- | ------------ | ------------- | ------------- | -------------
CREATE_PROJECT_V | Create a project with valid parameters | <ul> <li>Go to home page as a client</li> <li>Click on create project</li> </ul> | <ul> <li>Project Title: Snapchat Clone </li> <li>Description: I want to marry a Victoria's Secret model so i need a snapchat clone app asap </li> <li> Tags: ios,android </li><li> Budget: 2500$ </li><li> Deadline:01.04.2019 </li><li> Attachments: Adriana_Lima.png </li> </ul> | Project will be created |  |
CREATE_PROJECT_I | Try creating a project without entering budget |<ul> <li>Go to home page as a client</li> <li>Click on create project</li> </ul>  |  <ul> <li>Project Title: Snapchat Clone </li> <li>Description: I want to marry a Victoria's Secret model so i need a snapchat clone app asap </li> <li> Tags: ios,android </li><li> Deadline:01.04.2019 </li><li> Attachments: Adriana_Lima.png </li> </ul> | Project creation will fail |  |
CREATE_PROJECT_I | Try creating a project with invalid deadline |<ul> <li>Go to home page as a client</li> <li>Click on create project</li> </ul>  |  <ul> <li>Project Title: Snapchat Clone </li> <li>Description: I want to marry a Victoria's Secret model so i need a snapchat clone app asap </li> <li> Tags: ios,android </li><li> Budget: 2500$ </li><li> Deadline:01.04.2017 </li><li> Attachments: Adriana_Lima.png </li> </ul> | Project creation will fail |  |

# Test Case ID: BID_ON_PROJECT

**Reference to Requirement:** 1.3.11.1.7, 2.3.1.2

**Module Name:** Project

**Priority:** High

**Title:** Bid On Project

**Designed by:** Alp Kaan Usen

**Tested by:** 

**Design Date:** 31.03.2018

**Test Date:**

**Preconditions:** User shall be signed in and in freelancer mode.

Case ID | Test Scenario | Steps of Testing | Test Input | Expected Output | Actual Output | Pass\Fail
------------ | ------------- | ------------- | ------------ | ------------- | ------------- | -------------
BID_ON_PROJECT_V | Try to bid on a project with valid input | <ul> <li>Open an available project's view page</li> <li>Input price and note</li> <li>Click place bid button</li> </ul> | <ul> <li>Bid price: 100</li> <li>Note: "Pick me!"</li> </ul> | Bid will be placed |  |
BID_ON_PROJECT_I | Try to bid on a project with invalid input | <ul> <li>Open an available project's view page</li> <li>Input price and note</li> <li>Click place bid button</li> </ul> | <ul> <li>Bid price: -100</li> <li>Note: "I will give you money if you choose me!"</li> </ul> | Bid will not be placed |  |

# Test Case ID: ADD_FUNDS

**Reference to Requirement:** 1.3.3.1.

**Module Name:** Project

**Priority:** Low

**Title:** Add Funds To The Wallet

**Designed by:** Muhammed Emin Ayar

**Tested by:** 

**Design Date:** 01.04.2018

**Test Date:**

**Preconditions:** User shall be signed in.

Case ID | Test Scenario | Steps of Testing | Test Input | Expected Output | Actual Output | Pass\Fail
------------ | ------------- | ------------- | ------------ | ------------- | ------------- | -------------
ADD_FUNDS_V | Add funds with valid credit card information | <ul> <li>Go to the wallet page </li> <li> Click on add funds</li> <li> Type the amount of money </li> </ul> | <ul> <li>Credit Card Holder: Mete Kocaman </li> <li>Credit Card Number: 5269 1234 0769 5500 </li> <li> Expiration Date: 07/2022 </li><li> Security Code: 123 </li>| Funds will be added |  |
ADD_FUNDS_I | Try adding funds with invalid credit card information |<ul> <li>Go to the wallet page </li> <li> Click on add funds</li> <li> Type the amount of money </li> </ul> | <ul> <li>Credit Card Holder: Mete Kocamann </li> <li>Credit Card Number: 5269 1234 0769 550 </li> <li> Expiration Date: 07/2017 </li><li> Security Code: 123 </li>| Funds will not be added |  |

# Test Case ID: BID_NOTIFICATION

**Reference to Requirement:** 2.3.1.1.1, 2.3.1.2

**Module Name:** Project

**Priority:** High

**Title:** Bid Notification

**Designed by:** Alp Kaan Usen

**Tested by:** 

**Design Date:** 01.04.2018

**Test Date:**

**Preconditions:** 
* Two different users shall be signed in, one in freelancer mode and the other in client mode.
* For BID_NOTIFICATION_F_W and BID_NOTIFICATION_F_L, freelancer shall have a bid placed on the project that is the subject of the test.
* For BID_NOTIFICATION_F_W and BID_NOTIFICATION_F_L, there shall be other bids on the project.
* For BID_NOTIFICATION_C, the freelancer shall not have placed a bid on the project previously.

Case ID | Test Scenario | Steps of Testing | Test Input | Expected Output | Actual Output | Pass\Fail
------------ | ------------- | ------------- | ------------ | ------------- | ------------- | -------------
BID_NOTIFICATION_F_W | Notify the freelancer when the project's bidding period has ended | <ul> <li>Open the project view page as the client, who created the project</li> <li>Accept the freelancer's bid</li> </ul> | - | The freelancer will receive a notification, stating that they have won the bid |  |
BID_NOTIFICATION_F_L | Notify the freelancer when the project's bidding period has ended | <ul> <li>Open the project view page as the client, who created the project</li> <li>Accept the a bid other than the testing freelancer</li> </ul> | - | The freelancer will receive a notification, stating that the bidding period is over |  |
BID_NOTIFICATION_C | Notify the client when the freelancer places a bid on the project | <ul> <li>Open the project view page as the freelancer</li> <li>Input price and note</li> <li>Click place bid button</li> </ul> | <ul> <li>Bid price: 100</li> <li>Note: "Choose me!"</li> </ul> | The client will receive a notification, stating that a bid has been placed on their project |  |

# Test Case ID: RECOMMEND_PROJECTS

**Reference to Requirement:** 1.3.11.1.2  ,  2.1.2

**Module Name:** Project

**Priority:** High

**Title:** Recommend Projects To Freelancers

**Designed by:** Muhammed Emin Ayar

**Tested by:** 

**Design Date:** 01.04.2018

**Test Date:**

**Preconditions:** Users shall be signed in and in Freelancer mode.<ul><li> For RECOMMEND_PROJECT_P The user shall have python semantic tag and python projects in his/her portfolio. </li><li> For RECOMMEND_PROJECT_A The user shall have android semantic tag and android projects in his/her portfolio. </li></ul>

Case ID | Test Scenario | Steps of Testing | Test Input | Expected Output | Actual Output | Pass\Fail
------------ | ------------- | ------------- | ------------ | ------------- | ------------- | -------------
RECOMMEND_PROJECT_P | See recommended projects | <ul> <li>Go to home page </li> </ul> | <p align="center">none</p> | Recommended Project List: <ul> <li>Social Media Monitoring Backend API</li><li>...</li><li>Backend To A School APP </li><ul> |  |
RECOMMEND_PROJECT_A | See recommended projects | <ul> <li>Go to home page </li> </ul> | <p align="center">none</p> | Recommended Project List: <ul> <li>Snapchat Clone</li><li>...</li><li>App To See Where My Boyfriend Is</li></ul> |  |


# Test Case ID: SEARCH_FOR_PROJECTS_BY_RANKING

**Reference to Requirement:** 1.1.7., 1.2.6., 1.3.4., 2.1.1.6.

**Module Name:** Project

**Priority:** High

**Title:** Search for Projects by Ranking according to Deadline

**Designed by:** Güliz İrem Gökçeler

**Tested by:**

**Design Date:** 01/04/2018

**Test Date:**

**Preconditions:** Every user(registered or guest) is able to do search operation

| Case ID | Test Scenario | Steps of Testing | Test Input | Expected Output | Actual Output | Pass\Fail | 
| --------- | ---------------------------------- | --------- | --------- | --------- | --------- | --------- |
| SEARCH_FOR_PROJECTS | Search for a project with a keyword | <ul><li>Click search bar</li><li>Input a keyword</li><li>Click on search button</li><li>Select the ranking type</li></ul> | <ul><li>Keyword:"backend"</li><li>Rank by: deadline</li></ul>| Search results will be displayed  |  |  |

# Test Case ID: FINISH_PROJECT_GIVE_COMMENT&RATE

**Reference to Requirement:** 1.3.11.2.7

**Module Name:** Project

**Priority:** High

**Title:** Finish Project and Give Comment&Rate

**Designed by:** Enis Simsar

**Tested by:** 

**Design Date:** 01.04.2018

**Test Date:**

**Preconditions:** User shall be signed in and in client mode.

Case ID | Test Scenario | Steps of Testing | Test Input | Expected Output | Actual Output | Pass\Fail
------------ | ------------- | ------------- | ------------ | ------------- | ------------- | -------------
FINISH_PROJECT_GIVE_COMMENT&RATE_V | Finish the project having a freelancer, and can give a comment and rate. | <ul> <li>Open her/his open project’s view page</li> <li>Click finish project Button</li> <li>Open a window with project’s freelancer information.</li> <li>Choose rate and type comment</li> <li>Click send rate&comment button</li> </ul> | <ul> <li>rate: 4.5</li> <li>Comment: “Good Job!”</li> </ul> | Rating will be send and affect the freelancer rating. |  |
FINISH_PROJECT_GIVE_COMMENT&RATE_I | Finish the project not having a freelancer, and cannot give a comment and rate. | <ul> <li>Open her/his open project’s view page</li> <li>Click finish project Button</li> <li>Open a window with a message “this project does not have a freelancer”.</li> </ul> |  | Client will not rate. |  |

# Test Case ID: RECOMMEND_FREELANCERS

**Reference to Requirement:** 1.3.11.1.7, 2.3.1.2

**Module Name:** Project

**Priority:** High

**Title:** Recommend Freelancers

**Designed by:** Batuhan Enes Çağlayan

**Tested by:** 

**Design Date:** 31.03.2018

**Test Date:**

**Preconditions:** 

* User shall be signed in and in client mode.
* For RECOMMEND_FREELANCERS_JS, user should have a project with the semantic tag "Javascript" and there should exist a user with the semantic tag "Javascript" in his/her portfolio.
* For RECOMMEND_FREELANCERS_IOS, user should have a project with the semantic tag "iOS" and there should exist a user with the semantic tag "iOS" in his/her portfolio.
 
Case ID | Test Scenario | Steps of Testing | Test Input | Expected Output | Actual Output | Pass\Fail
------------ | ------------- | ------------- | ------------ | ------------- | ------------- | -------------
RECOMMEND_FREELANCERS_JS | Client is offered  with recommended freelancers on home page | 1. Go to home page | None | Recommended Freelancers List: <ul> <li>Ryan O' Reily</li><li>...</li><li>Ivan Locke</li><ul> |  |
RECOMMEND_FREELANCERS_IOS | Client is offered with recommended freelancers on home page | 1. Go to homepage | None | Recommended Freelancers List: <ul> <li>Tony Sopranos</li><li>...</li><li>Ivan Karamazov </li><ul> |  |

# Test Case ID: CONNECT_LINKEDIN_PROFILE #

**Reference to Requirement:** 1.3.11.1.6.

**Module Name:** Project

**Priority:** High

**Title:** Connect Linkedin Account

**Designed by:** Güliz İrem Gökçeler

**Tested by:**

**Design Date:** 01/04/2018

**Test Date:**

**Preconditions:**  
* User shall have a valid Linkedin account and in freelancer mode.
* User shall be signed in and on his/her profile page. User will see a link to add a Linkedin account to his profile.

| Case ID | Test Scenario | Steps of Testing | Test Input | Expected Output | Actual Output | Pass\Fail | 
| --------- | ---------------------------------- | --------- | --------- | --------- | --------- | --------- |
| CONNECT_LINKEDIN_PROFILE_V | He/she wants to connect his/her Linkedin profile to his/her account | <ul><li>Click on "Add a Linkedin Account" </li><li>Enters his/her Linkedin email</li><li>Enters the password </li><li>Clicks connect</li></ul> | <ul><li>Email:"mertkizil@gmail.com"</li><li>Password: mert0Kizil4</li></ul>| Connection is succesfull.  |  |  |
| CONNECT_LINKEDIN_PROFILE_I | He/she wants to connect his/her Linkedin profile to his/her account | <ul><li>Click on "Add a Linkedin Account" </li><li>Enters non-existing email</li><li>Enters the password </li><li>Clicks connect</li></ul> | <ul><li>Email:"mrtkizil@gmail.com"</li><li>Password: mert0Kizil4</li></ul>| System will show an error message.   |  |  |


# Test Case ID: SEND_MESSAGE #

**Reference to Requirement:** 1.3.7.

**Module Name:** Project

**Priority:** High

**Title:** Send Message to a User

**Designed by:** Güliz İrem Gökçeler

**Tested by:**

**Design Date:** 01/04/2018

**Test Date:**

**Preconditions:**  
* User shall be signed in and on his/her profile page.
* User shall not be blocked by the user whom want to send message.
* Input username shall be valid and exist on the system.

| Case ID | Test Scenario | Steps of Testing | Test Input | Expected Output | Actual Output | Pass\Fail | 
| --------- | ---------------------------------- | --------- | --------- | --------- | --------- | --------- |
| SEND_MESSAGE_V | User wants to send a message to another user. | <ul><li>Clicks on message button </li><li>Enters the username whom message will be sent</li><li>Enters the text </li><li>Clicks send button</li></ul> | <ul><li>To:"Deniz Duran"</li><li>Text:"Hello!"</li></ul>| System will send the message succesfully  |  |  |
| SEND_MESSAGE_I | User tries to send message to a non-existant user | <ul><li>Clicks on message button </li><li>Enters non-existant username </li><li>Enters the text </li><li>Clicks send button</li></ul> | <ul><li>To:"Derya Deniz"</li><li>Text:"Hello!"</li></ul>| System will show:"No such an user exists!"   |  |  |
| SEND_MESSAGE_I | User tries to send message to an user that blocked him earlier. | <ul><li>Clicks on message button </li><li>Enters the username </li><li>Enters the text </li><li>Clicks send button</li></ul> | <ul><li>To:"Mete Kocaman"</li><li>Text:"Hello!"</li></ul>| System will show:"You can not message to that user!"   |  |  |

