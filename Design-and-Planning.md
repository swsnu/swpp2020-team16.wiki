# Revision History

[author[ddongminstar] updated wiki at date[2020 Sat Oct 31 12:39:01]](https://github.com/swsnu/swpp2020-team16/wiki/Design-and-Planning/8f38a85af2fa1f7c95999ced809663ac1836299b)<br/>
[author[qwerq123456] updated wiki at date[2020 Sat Oct 31 12:26:30]](https://github.com/swsnu/swpp2020-team16/wiki/Design-and-Planning/237fc1581f7c56b5f06745c16f8cb8d7c6833aff)<br/>
[author[Kwon,] updated wiki at date[2020 Wed Oct 28 22:41:09]](https://github.com/swsnu/swpp2020-team16/wiki/Design-and-Planning/000ba4545136176256b1030e00910779485e1f97)<br/>
[author[ddongminstar] updated wiki at date[2020 Wed Oct 28 13:06:32]](https://github.com/swsnu/swpp2020-team16/wiki/Design-and-Planning/55d5c9b584d09194881e7f1f1aec9fc9cf2bfa6a)<br/>
[author[chullino] updated wiki at date[2020 Wed Oct 28 06:39:48]](https://github.com/swsnu/swpp2020-team16/wiki/Design-and-Planning/de85b774c7bce67412d73b3c3d7cc3d855798750)<br/>
[author[chullino] updated wiki at date[2020 Wed Oct 28 06:27:02]](https://github.com/swsnu/swpp2020-team16/wiki/Design-and-Planning/e715ddfcdcc20f621a9496cec2e1422796d3de85)<br/>
[author[chullino] updated wiki at date[2020 Wed Oct 28 06:07:28]](https://github.com/swsnu/swpp2020-team16/wiki/Design-and-Planning/a4025ac710d222d3263318df0382bf4c54465182)<br/>
[author[chullino] updated wiki at date[2020 Wed Oct 28 02:38:49]](https://github.com/swsnu/swpp2020-team16/wiki/Design-and-Planning/975429ccc8eae78a517d5d12732a79f20c105578)<br/>
author-[chullino] date-[2020 Wed Oct 28 01:46:22]<br/>
author-[Kwon,] date-[2020 Tue Oct 27 19:22:22]<br/>
author-[Kwon,] date-[2020 Tue Oct 27 19:18:03]<br/>
author-[Kwon,] date-[2020 Tue Oct 27 19:16:39]<br/>
author-[chullino] date-[2020 Tue Oct 27 18:55:45]<br/>
author-[chullino] date-[2020 Tue Oct 27 18:14:41]<br/>
author-[chullino] date-[2020 Tue Oct 27 17:07:34]<br/>
author-[chullino] date-[2020 Tue Oct 27 15:40:24]<br/>
author-[chullino] date-[2020 Tue Oct 27 15:00:33]<br/>


# System Architecture

To give a brief introduction of our architecture, we offer two different approaches. 

**The First Approach is the bird's-eye view.**
  - We introduce major interfaces and interactions between components in a form of the AWS Cloudcroft diagram.
  - You can understand how the whole system is configured.

**The Second Approach is a detailed view.**
  - We introduce the specific achievements of our frontend and backend server component itself.
  - You can understand how our specific EC2 backend/frontend server component is configured.

## The First Approach: the bird's-eye view

The system architecture of CodingMBTI contains two major components and one external minor component. The two major components are the frontend server and the backend server. Each is set up in an independent EC2 instance. The one minor component is External Web IDE Server. Because the minor component is exploited as an External API and not developed by ourselves, we are going to introduce only the two major components and its interactions in detail.

The whole system architecture is configured as below.

***

![Web App Reference Architecture (1)](https://user-images.githubusercontent.com/40787830/97357704-8c8fb780-18dd-11eb-9176-0910df533371.png)

***

Let's look at the interactions between each component of architecture.

- For the frontend server, 
  - We configured,
    - **auto-scaling-enabled ec2 instances** to run the frontend app.
  - It interacts with,
    - (1) **the EC2 backend server**, 
      - to enable saving/loading clients' data.
    - (2) **the S3**, 
      - to enable the EC2's AWS CodeDeploy service to receive newly pushed source codes.
    - (3) **the External Web IDE server**, 
      - to enable code validity check whether it is compilable.
    

- For the backend server, 
  - We configured,
    - (1) **auto-scaling-enabled ec2 instances** to run the backend app.
    - (2) **the RDS Service** for PostgreSQL database.
    - (3) **Elasticsearch Service** for preprocessing data from our external data source(the AIZU code problem-solving website).
    - (4) **API Gateway & AWS Lambda Service** to ensure safe, fast, and concurrent user requests.
  - It interacts with,
    - (1) **the EC2 frontend server**, 
      - to enable saving/loading clients' data.
    - (2) **the S3**, 
      - to enable the EC2's AWS CodeDeploy service to receive newly pushed source codes.

## The Second Approach: a detailed view of frontend and backend server instances.
Let's have a closer look inside frontend/backend EC2 instances. Each of the frontend/backend EC2 instances is configured to achieve three important goals; Reproducibility, Scalability, and Resiliency.

***

![Full Architecture](https://user-images.githubusercontent.com/40787830/97359070-8b5f8a00-18df-11eb-879b-44157fa12469.png)

***

Each of the frontend/backend EC2 instances is configured to achieve three important goals.

1. reproducibility
    - _In All of the frontend and backend server,_
      - We exploited **the docker service** so that we can reproduce our server anytime.

2. scalability
    - _In All of the frontend and backend server,_
      - We exploited **the NGINX service** so that we can get concurrent requests up to 1K.

3. resiliency
    - _In All of the frontend and backend server,_
      - We exploited **blue-green deployment technique** to reduce server downtime.
# View
#### Here is user interfate for view design
![UI Requirements](https://user-images.githubusercontent.com/62416479/97768736-98db7500-1b68-11eb-8a0d-7516b1cdf60c.png)
#### The functionality and the requirement for each page are described as below.

1. Home page (‘/‘)
  - Can take test with web ide
  - Upper bar changes according to the user’s signin status

2. Sign in page(‘/signin’)
  - Sign in
  - Get ‘email’, ‘password’ as user inputs

3. Sign up page(‘/signup’)
  - Sign up a new user
  - Get ‘email’, ‘nickname’, ‘password’, ‘password_check’, ’user_type’ as user inputs

4. Managing Groups page(‘/manage_group’)
  - Can see group list
	
5. Private message page(‘/message/:id’)
  - Can chat with the matched person
  - id : matched user id

6. Group Analysis page(‘/group_analysis’)
  - Can see group member list
  - Can see member’s stat using chart
  - Member changes when you click other member button
			

7. Invite Member page(‘/invite_member’)
  - Invite member to group by entering his/her nickname.

8. Feature Statistic(‘/feature_statistic’)
  - Shows a list of users in order of strong specific feature
  - Select features by clicking button
  - For researchers, this data will be of interest

9. Mypage(‘/my_page’)
  - Handle the information of my account
  - According to button’s clicked in side bar, ‘My page’ changes into ‘Analysis’, ‘Tried problems’, ‘Manage group’, ‘Info, settings’
		
10. Test result page(‘/test_result’)
  - Show test result using ‘analysis’ component, 
  - Can share result with other people by clicking ‘Copy link’ button. When clicking this button, copy url.
  - If you take test without signing in, you can signin or signup.


11. Get authentication as Researcher page(‘/get_auth’)
  - Get authentication as researcher
  - Get ‘Email’, ‘Affiliation’, ‘Reason’ as user inputs

12. Find teammates page.(‘/find_teammates’)
  - Must took a test to find teammates
  - People having similar styles will be recommended

# Design Details

## Frontend Component

1. Upper bar
- isSignin()
  - Called when accessing ‘Home’ page
  - Action: 
    - If signed in, Upper bar has ‘Find People’, ‘My page’, ‘Private Message’, ‘Log out’ buttons
	- If not signed in, Upper bar has ‘Sign in’, ‘Sign up’ buttons
	
- onClickSigninButton()
  - Called when ‘Sign in’ button clicked
  - Action: Redirect to ‘Sign in’ page
	
- onClickSignupButton()
  - Called when ‘Sign up’ button clicked
  - Action: Redirect to ‘Sign up’ page

- onClickFindPeopleButton()
  - Called when ‘Find People’ button clicked
  - Action: Redirect to ‘Find People’ page

- onClickMyPageButton()
  - Called when ‘My Page’ button clicked
  - Action: Redirect to ‘My Page’ page 

- onClickPrivateMessageButton()
  - Called when ‘Private Message’ button clicked
  - Action: Redirect to ‘Private Message’ page

2. Test
- onChangeCode()
  - Called when ‘code’ input typed
  - Action: change the ‘code’ state of the container

- onClickRunButton()
  - Called when ‘Run’ button clicked
  - Action: Send ‘code’ input to server

- onClickSubmitButton()
  - Called when ‘Submit’ button clicked
  - Action: 
    - if code has error, prompt “The answer is not correct. Will you skip?”
    - If code has no error and there is next problem, prompt “Go to the nextproblem?”
    - if code has no error and there is no problem, prompt “Will you complete the test?”

3.  Sign in
- onChangeEmail()
  - Called when ‘email’ input typed
  - Action: change the ‘email’ state of the container
	
- onChangePassword()
  - Called when ‘password’ input typed
  - Action: change the ‘password’ state of the container
	
- onClickSigninButton()
  - Called when ‘email’ and ‘password’ input typed, and ‘sign in’ button clicked
  - Action:
    - if ‘email’ and ‘password’ input is valid, log in with given email and password input
    - if ‘email’ and ‘password’ input is invalid, alert ‘Email or password is wrong
- onClickSignupButton()
  - Called when ‘Sign up’ button clicked
  - Action: Redirect to ‘Sign up’ page

4. Sign up
- onChangeEmail()
  - Called when ‘email’ input typed
  - Action: change the ‘email’ state of the container
	
- onChangeNickname()
  - Called when ‘nickname’ input typed
  - Action: change the ‘nickname’ state of the container

- onChangePassword()
  - Called when ‘password’ input typed
  - Action: change the ‘password’ state of the container

- onChangePasswordCheck()
  - Called when ‘password_check’ input typed
  - Action: change the ‘password_check’ state of the container

- onChangeUserType()
  - Called when ‘User type’ input changed
  - Action: change the ‘User type’ state of the container

- onClickSignupButton()
  - Called when ‘Sign up’ button clicked
  - Action: 
    -  if all inputs are valid, submit and create new user with given information
    -  if inputs are invalid, alert ‘check input’

5. Group
 - state
  - group_name: group name(button)
  - users: list of user id
	
6. User
- state
  - user_id: user_id
  - email: email
  - password: password
  - nickname: nickname(button)
  - num_solved_problems: number of problems that coder solved
  - stat: [Overall, Computation Efficiency, Carefulness, Time Complexity, Space, Complexity, Code style]
  - group: group
  - matched_coder: matched_coder
  - user_type: user_type
  - is_researcher : if user get authenticated as researcher be true
  - is_Manager : if user get authenticated as manager be true


7. GroupList
- Call Group component
	
- onClickGroupButton()
  - Called when ‘group’ button clicked
  - Action: redirect to ‘Group Analysis’ page

- onClickCreateGroupButton()
  - Called when ‘create group’ button clicked
  - Action: redirect to ‘Create group’ page


8. Message
- state
  - title: title(button)
  - addressee: addressee
  - sender: sender
  - text: text
  - is_checked: if user check message, be true


9. MessageBox
- Call Message component

  - onChangeReceiveingUser()
  - Called when ‘Receiving User’ input changed
  - Action: change the ‘Receiving User’ state of the container

-  onChangeMessageInput()
  - Called when ‘Message input’ input changed
  - Action: change the ‘Message input’ state of the container

- onClickSendButton()
  - Called when ‘send’ button Clicked
  - Action: submit given message

10. GroupMemeberList
- Call User Component

- Call UserStat Component

- onClickGroupMemberButton()
  - Called when ‘nickname’ button clicked
  - Action: show UserStat component

11. UserStat
-  userRadarChart = Chart{cox, { type: ‘radar’, data: user.stat, options: options});


12. GroupAnalysisSideBar
- onClickGroupPageButton()
  - Called when ‘Group Page’ button clicked
  - Action: show Group Members component

- onClickInviteMemberButton()
  - Called when ‘Invite Member’ button clicked
  - Action: prompt “Input Inviting Member Nickname” 

13. InviteMember
- onChangeMemberNickname()
  - Called when ‘member_nickname’ input typed
  - Action: change the ‘member_nickname’ state of the container
	
- onClickConfirmButton()
  - Called when ‘Confirm’ button clicked
  - Action: 
    - if there is user that user.nickname is same as input, invite given member in group
    - if there is no user that user.nickname is same as input, alert ‘Member Does Not Exist’

14. FeatureStatistic
- state
  - choosed_criteria: choosed criteria

15. UserListAccordingToStatisitic
- state
  - choosed_criteria: choosed criteria according to this state value, Call List Component
  - have_next: if there is more users next become true else false
  - if this state is false, ‘next’ button is disabled
  - have_prev: 
    - if there is users before, become true else false
    - if this state is false ‘previous’ button is disabled
		
- onClickPreviousButton()
  - Called when ‘Previous’ button clicked
   -Action: show previous 10 problem list

- onClickNextButton()
  - Called when ‘Next’ button clicked
  - Action: show next 10 problem list

16. OverallList
- Call User Component

17. ComputationEfficiencyList
- Call User Component

18. CarefullnessList
- Call User Component

19. TimeComplexityList
- Call User Component

20. SpaceComplexityList
- Call User Component

21. CodeStyleList
- Call User Component

22. Mypage
- state
  - select_tab: select component to be displayed on ‘My Page’
    - If this.select_tab === ‘analysis’ call Analysis Component
    - If this.select_tab === ‘tried problem’ call TriedProblems Component
    - If this.select_tab === ‘info’ call InfoSettings Component

23. MyPageSideBar
- onClickAnalysisButton()
  - Called when ‘Analysis’ button clicked
  - Action: this.state.select_tab=‘analysis’

- onClickTriedProblemsButton()
  - Called when ‘Tried problems’ button clicked
  - Action: this.state.select_tab=‘tried problem’

- onClickManageGroupButton()
  - Called when ‘Managing Groups’ button clicked
  - Action: Redirect to ‘Managing Groups’ page

- onClickInfoSettingsButton()
  - Called when ‘Info, settings’ button clicked
  - Action: this.state.select_tab=‘info’

- onClickGetAuthenticatedAsResearcherButton()
  - Called when ‘Get Authenticated as Researcher’
  - Action: Redirect to ‘Get authentication as Researcher’ page

24. Analysis
	
- Call UserStat Component

25. TriedProblems
- state
  - have_next: 
    - if there is more problems next become true else false
    - if this state is false, ‘next’ button is disabled
  - have_prev: 
    - if there is problems before, become true else false
    - if this state is false ‘previous’ button is disabled
		
- Call Problem Component
	
- onClickProblemTitleButton()
    - Called when ‘problem title’ button clicked
    - Action: Redirect to ’Problem Solving Page’ page

- onClickPreviousButton()
  - Called when ‘Previous’ button clicked
  - Action: show previous 10 problem list

- onClickNextButton()
  - Called when ‘Next’ button clicked
  - Action: show next 10 problem list

26. InfoSettings
- Call User
	
  - onClickChangePasswordButton()
    - Called when ‘Change password’ button clicked
    - Action: Call ChagePassword Component

  - onClickResetPasswordButton()
    - Called when ‘Reset password’ button clicked
    - Action: Call ResetPassword Component
		
  - onClickWithdrawButton()
    - Called when ‘Withdraw’ button clicked
    - Action: Call Withdraw Component
27.  ChangePassword
- onChangeCurrentPassword()
  - Called when ‘Current password’ input typed
  - Action: change the ‘Current password’ state of container
	
- onChangeNewPassword()
  - Called when ‘New password’ input typed
  - Action: change the ‘New password’ state of container

- onChangeNewPasswordCheck()      
  - Called when ‘New password check’ input typed
  - Action: change the ‘New password check’ state of container

- onClickChangePasswordButton()
  - Called when ‘Change password’ button clicked
  - Action: 
    - if ‘Current password’ input is same as user password, and ‘Newpassword’ input and ‘New password check’ input is same, prompt ‘Do youwant to change the password?’
    - if ‘Current password’ input is same as user password, and ‘Newpassword’ input and ‘New password check’ input is not same, alert ‘Check new password.’
    - if ‘Current password’ input is not same as user password, alert ‘Checkcurrent password.’

28. ResetPassword
- onChangeEmail()
  - Called when ‘Email’ input typed
  - Action: change the ‘Email’ state of container
	
- onChangeNickname()
  - Called when ‘Nickname’ input typed
  - Action: change the ‘Nickname’ state of container

- onClickResetPasswordButton()
  - Called when ‘Reset password’ button clicked
  - Action:
    - if ‘Email’ and ‘Nickname’ input is vaild, prompt “Do you want to Reset thepassword?”
    - if input is invalid, alert “check email and nickname”

29. WithDraw
- onChangeCurrentPassword()
  - Called when ‘Current password’ input typed
  - Action: change the ‘Current password’ state of container

- onClickWithDraw()
  - Called when ‘Withdraw’ button clicked
  - Action:
    - if ‘Current password’ input is same as user password, prompt ‘Do you want to withdraw?’
    - if ‘Current password’ input is not same as user password, alert ‘Check current password.’

30. Problem
- state
  - title: title(button)
  - problem: problem
  - answer: answer

31. Result
- state
  - is_signed_in : if this state is true, ‘Sign in’ and ‘Sign up’ buttons are disabled

- Call Analysis Component
	
- onClickCopyLinkButton()
  - Called when ‘Copy link’ button clicked
  - Action: copy url and alert ‘Link copied’ and Redirect to Test result page
	
- onClickSigninButton()
  - Called when ‘Sign in’ button clicked
  - Action: Redirect to ‘Sign in’ page
	
- onClickSignupButton()
  - Called when ‘Sign up’ button clicked
  - Action: Redirect to ‘Sign up’ page

32. GetAuthenticationAsResercher
- onChangeCheckEmail()
  - Called when ‘Check Email’ input typed
  - Action: change the ‘Check Email’ state of container

- onChangeAffiliation()
  - Called when ‘Affilliation’ input typed
  - Action: change the ‘Affilliation’ state of container

- onChangeReason()
  - Called when ‘Reason’ input typed
  - Aciton: change the ‘Reason’ state of container

- onClickGetAuthenticationButton()
  - Called when ‘Get Authentication’ button clicked
  - Action: submit given inputs to manager

33.   SimilarUser
- state:
  - user_1 : similar user
  - user_2 : similar user
  - user_3 : similar user

34. FindMyTeamates
- state:
  - is_tested :
    - if user finished test, be true else false
	
  - If is_tested === true Call SimilarUser Component

  - Else Alert “You should test your coding style first”

## 3 types of User

We defined three types of User; Coder, Manager, and Researcher. 

- Coder,
  - comes to get an analysis of their code.
- Manager,
  - comes to get an analysis of the Coder group which he/she is managing.
- Researcher,
  - comes to get data of Coders.

The Client-Server interaction diagrams for each type are represented as follows.

***

### (type - 1) Coder

- Coder type of user writes code in the web IDE we offer.

- When the Coder submits his/her code, 
    - the external Web IDE server checks if the code is valid and compiled without error. 
      - If there is no error, then the code scripts are sent to the backend server.
        - The Backend server saves the log of the coder, then sends it to the ML server for analysis.
        - The ML server analyze codes, and then sends back to the Backend server, to the backend server can save.
        - The Backend server then returns the analysis to the client.
      - If there is an error, then the Coder sees an error logs why the compiling process failed.


![Sequence diagram](https://user-images.githubusercontent.com/40787830/97277747-36d6f300-187c-11eb-99c2-6f9b57dc7670.png)

***

### (type - 2) Manager

- Manager type of user manages a group of the Coders.

- When the Manager accesses the group page, 


***

### (type - 3) Researcher

- Researcher type of user can access the raw data of our service.

- When the Researcher accesses the research page,

## Entity Relation Diagram
![ER](https://user-images.githubusercontent.com/62166790/97770361-e4e0e680-1b75-11eb-8d6c-1e7c71310ddd.jpg)
## REST API Spec
[v1.0.0](https://app.swaggerhub.com/apis-docs/ddongminstar/coding-mbti/1.0.0)
***


# Implementation Plan
Features that must be implemented are separated into a few main categories. Each of our team members will be responsible for one of these main categories of features in every sprint. The given part of each member is rotated for every sprint since we want to make our all team members to deeply understand our overall implementation and the system architecture.

Choi - Linbeom Choi
Dong - Dongmin Kim
Kwon - Sunbin Kwon
Kyeong - Kyeonghawn Kim 

# Front-end
|Tasks|Time(days)|Difficulty(1 to 5)|Sprint(2,3,4,5)|Expected Challenge|Assigned to|
|----------|--|--|--|-----|--|
|implement 'home' page|3|3|2|web IDE import, include testing component|Kwon|
|implement 'sign in' page|1|2|2|| Kyeong|
|implement 'sign up' page|1|2|2|| Kyeong|
|implement navigation bar|1|2|2|router should work correctly| Kwon|
|implement 'group analysis' page|2|3|4|include 'group member' component|Choi|
|implement 'group member' component|1|2|3||Choi|
|implement 'managing group' page|2|3|4||Kyeong|
|implement 'private message' page|2|3|4|include 'message' component|Kwon|
|implement 'message' component|1|2|3||Kwon|
|implement 'test result' page|2|3|4|include 'pentagon graph' component| Dong|
|implement 'pentagone graph' component|1|2|3||Dong|
|implement 'my page' page|2|3|3|include 'tried problems', 'info', 'settings' component|Choi|
|implement 'my page's components" |3|3|4||Kyeong|
|implement 'authentication' page|2|3|4|import Email Auth|Dong|
|implement 'find teammates' page|2|3|3|include 'coder' component|Kwon|
|implement 'user info' page|2|3|3||Choi|


# Back-end
Tasks|Time(days)|Difficulty(1 to 5)|Sprint(2,3,4,5)|Expected Challenge|Assigned to|
|------|---|---|---|---|--|
|implement 'user' model-view|3|3|3|login&session functionality, dealing csrf token and security problems|Dong|
|implement 'group' model-view|3|3|3|implement connecting user using foreign keys|Kwon|
|implement 'problem' model-view|3|2|3|providing personalized solution |Kyeong|
|implement 'chat' model-view|3|3|3|Each user has their personal chat & public chat room |Kwon|
|implement 'report' model-view|3|3|3|sending MBTI test's solution of coder to our model, getting output from model after processed |Choi|
|Django Admin Settings|1|2|3|should include all models so that we can visually check|Kyeong|


# ML Feature
Tasks|Time(days)|Difficulty(1 to 5)|Sprint(2,3,4,5)|Expected Challenge|Assigned to|
|------|---|---|---|---|--|
|data crawling|2|3|2||Kwon|
|integration of each classification model|3|3|4||Dong|
|'algorithm complexity' binary classification model|3|4|3|model construct, train, & test |Choi|
|'keyboard input' binary classification model|3|4|3|model construct, train, & test |Kwon|
|'style' binary classification model|3|4|3|model construct, train, & test |Dong|
|'human vs computer efficiency' binary classification model|3|4|3|model construct, train, & test |Kyeong|
|make pipeline (server API)|5|4|3,4|get MBTI test result from Analysis model, feed coder's MBTI test result into trained model, send back output of model |Kwon|




# Testing Plan
## Unit Testing

All modules for front-end(components, containers, action creators, router and reducers) and back-end(urls, views, and models) are going to be tested. These tests should reach coverage of 90% by the end of every sprint.

- Front-end(React): Jest & Enzyme 
- Back-end(Django): Python unit test

## Functional Testing

All of our RESTful APIs are going to be tested. Functional testing would be started when every implementation and unit testing is done.

- Front-end(React): Jest & Enzyme 
- Back-end(Django): Python unit test

## Acceptance & Integration Testing

All user interfaces and scenarios(written in the Requirements and Specification document) are going to be tested. 

- Travis CI

# Deployment Plan
We are going to deploy our app using AWS Code Deploy. Using Travis CI trigger event, AWS Code Deploy is automated.

- Travis CI
- AWS Code Deploy

# Registering Issues
