# Revision History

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

# Design Details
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
![er](https://user-images.githubusercontent.com/62166790/97389591-09428600-191e-11eb-9951-298457bd6c6b.png)

## REST API Spec
[v1.0.0](https://app.swaggerhub.com/apis-docs/ddongminstar/coding-mbti/1.0.0)
***


# Implementation Plan
Features that must be implemented are separated into a few main categories. Each of our team members will be responsible for one of these main categories of features in every sprint. The given part of each member is rotated for every sprint since we want to make our all team members to deeply understand our overall implementation and the system architecture.

Choi - Linbeom Choi
Dong - Dongmin Kim
Kwon - Sunbin Kwon
Kyung - Kyunghawn Kim 

# Front-end
|Tasks|Time(days)|Difficulty(1 to 5)|Sprint(2,3,4,5)|Expected Challenge|Assigned to|
|----------|--|--|--|-----|--|
|implement 'home' page|3|3|2|web IDE import, include testing component|Kwon|
|implement 'sign in' page|1|2|2|| Kyung|
|implement 'sign up' page|1|2|2|| Kyung|
|implement navigation bar|1|2|2|router should work correctly| Kwon|
|implement 'group analysis' page|2|3|4|include 'group member' component|Choi|
|implement 'group member' component|1|2|3||Choi|
|implement 'managing group' page|2|3|4||Kyung|
|implement 'private message' page|2|3|4|include 'message' component|Kwon|
|implement 'message' component|1|2|3||Kwon|
|implement 'test result' page|2|3|4|include 'pentagon graph' component| Dong|
|implement 'pentagone graph' component|1|2|3||Dong|
|implement 'my page' page|2|3|3|include 'tried problems', 'info', 'settings' component|Choi|
|implement 'my page's components" |3|3|4||Kyung|
|implement 'authentication' page|2|3|4|import Email Auth|Dong|
|implement 'find teammates' page|2|3|3|include 'coder' component|Kwon|
|implement 'user info' page|2|3|3||Choi|


# Back-end
Tasks|Time(days)|Difficulty(1 to 5)|Sprint(2,3,4,5)|Expected Challenge|Assigned to|
|------|---|---|---|---|--|
|implement 'user' model-view|3|3|3|login&session functionality, dealing csrf token and security problems|Dong|
|implement 'group' model-view|3|3|3|implement connecting user using foreign keys|Kwon|
|implement 'problem' model-view|3|2|3|providing personalized solution |Kyung|
|implement 'chat' model-view|3|3|3|Each user has their personal chat & public chat room |Kwon|
|implement 'report' model-view|3|3|3|sending MBTI test's solution of coder to our model, getting output from model after processed |Choi|
|Django Admin Settings|1|2|3|should include all models so that we can visually check|Kyung|


# ML Feature
Tasks|Time(days)|Difficulty(1 to 5)|Sprint(2,3,4,5)|Expected Challenge|Assigned to|
|------|---|---|---|---|--|
|data crawling|2|3|2||Kwon|
|integration of each classification model|3|3|4||Dong|
|'algorithm complexity' binary classification model|3|4|3|model construct, train, & test |Choi|
|'keyboard input' binary classification model|3|4|3|model construct, train, & test |Kwon|
|'style' binary classification model|3|4|3|model construct, train, & test |Dong|
|'human vs computer efficiency' binary classification model|3|4|3|model construct, train, & test |Kyung|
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
