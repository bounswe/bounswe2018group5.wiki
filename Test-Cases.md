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
