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

**Priority:** High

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

