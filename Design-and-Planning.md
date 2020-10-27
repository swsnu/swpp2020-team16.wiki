# Revision History

author-[chullino] date-[2020 Tue Oct 27 17:07:34]<br/>
author-[chullino] date-[2020 Tue Oct 27 15:40:24]<br/>
author-[chullino] date-[2020 Tue Oct 27 15:00:33]

# System Architecture

The overall system architecture of CodingMBTI is represented as follows. Before we introduce our system architecture in detail, we would like to present our server's achievements. The CodingMBTI server achieved three main goals.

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
3.  UML Diagram
4.  Try to use standard architectural elements (e.g., pipe-and-filter, client-server, event-based, model-view-controller).
5.  Make sure to describe the major interfaces between components.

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
