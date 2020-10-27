# Revision History

author-[chullino] date-[2020 Tue Oct 27 18:55:45]<br/>
author-[chullino] date-[2020 Tue Oct 27 18:14:41]<br/>
author-[chullino] date-[2020 Tue Oct 27 17:07:34]<br/>
author-[chullino] date-[2020 Tue Oct 27 15:40:24]<br/>
author-[chullino] date-[2020 Tue Oct 27 15:00:33]


# System Architecture

To give a brief introduction of our architecture, we offer two different approaches. 

**The First Approach is the Interactions Between Components.**
  - We introduce major interfaces and interactions between components in a form of the client-server sequence diagram.
  - You can understand how users can interact with our system.

**The second Approach is the Specific Details Of Each Component.**
  - We introduce the specific achievements of our frontend, backend, and ML server component itself.
  - You can understand how our server component is configured.


## The First Approach: 3 types of Interactions Between Components

We defined three types of User; Coder, Manager, and Researcher. 

- Coder,
  - comes to get an analysis of their code.
- Manager,
  - comes to get an analysis of the Coder group which he/she is managing.
- Researcher,
  - comes to get data of coders.

The Client-Server interaction diagrams for each type are represented as follows.

***

### (type - 1) Coder

- Coder type of user writes code in the web IDE we offer.

- When the Coder submits his/her code, 
    - the external IDE server checks if the code is valid and compiled without error. 
      - If there is no error, then the code scripts are sent to the backend server.
        - The Backend server saves the log of the coder, then sends it to the ML server for analysis.
        - The ML server analyze codes, and then sends back to the Backend server, to the backend server can save.
        - The Backend server then returns the analysis to the client.
      - If there is an error, then the Coder sees an error logs why the compiling process failed.


![Sequence diagram](https://user-images.githubusercontent.com/40787830/97277747-36d6f300-187c-11eb-99c2-6f9b57dc7670.png)

***

### (type - 2) Manager

- Manager type of user manages a group of the Coders.

- When the Manager accesses the group analysis, 


***

### (type - 3) Researcher

- Researcher type of user can access the raw data of our service.

- When the Researcher accesses the research center,


***

## The second Approach: Specific Details Of Each Component.

The system architecture of CodingMBTI contains three major components, and one external minor component. The three major components are the Frontend, Backend, and ML server. The one minor component is External Web IDE Server. Because the minor component is exploited as an External API and not developed by ourselves, we are going to introduce only the three major components in detail.

we would like to present our server's achievements. The CodingMBTI server achieved three main goals.

1. **reproducibility**
    - _In All Of The Frontend, Backend, ML server,_
      - We exploited docker service so that we can reproduce our server anytime.
      - We documented all the annoying and teasing EC2 installing works into shell scripts.

2. **scalability**
    - _In All Of The Frontend, Backend, ML server,_
      - We exploited NGINX service so that we can get concurrent requests up to 1K.
    - _In The Backend server,_
      - We exploited AWS Lambda service so that we can run concurrent analysis requests without any bottleneck.
    - _In The ML server,_
      - We exploited Elasticsearch service so that we can search and preprocess code data in blazingly fast speed.

3. **resiliency**
    - _In All Of The Frontend, Backend, ML server,_
      - We exploited blue-green deployment technique to reduce server downtime.

If you are curious about how these achievements could be made, Let's do the deep-dive into the details.

> As the idiom tells, "The devil is in the detail".

## Full System Architecture

CodingMBTI service consists of three main components: frontend, backend and ML(machine learning) server.

TODO
1.  어떤 방식으로 코드 분석이 가능한가?
   - 코드 analysis
2.  어떤 방식으로 유저와 interact하나?
   - 코드 writing IDE
   - 비슷한 유저 찾기
4.  Try to use standard architectural elements (e.g., pipe-and-filter, client-server, event-based, model-view-controller).

![Full Architecture](https://user-images.githubusercontent.com/40787830/97268974-1739cd80-1870-11eb-80c3-0f8eb2017cd4.jpg)

## Frontend Arthitecture

![Frontend](https://user-images.githubusercontent.com/40787830/97268977-19039100-1870-11eb-9563-32d9cfd34191.jpg)

## Backend Arthitecture

![Backend](https://user-images.githubusercontent.com/40787830/97268978-1a34be00-1870-11eb-80f6-317592de6833.jpg)

## ML Arthitecture

![ML](https://user-images.githubusercontent.com/40787830/97268983-1b65eb00-1870-11eb-82c7-cfb8980b3d4b.jpg)

## 

# Design Details

# Implementation Plan

# Testing Plan

# Registering Issues
