DevOpsHub is a feedback collection system designed using a microservices architecture. The system consists of two separate web applications that share a single Redis database to manage real-time data flow. 

The Objectives:

App 1 (Message Collector): Acts as a Producer. It accepts user feedback and increments a global visit counter every time the page is loaded.

App 2 (Dashboard): Acts as an Observer. It monitors the Redis database to display the total number of messages collected and the total visit count.

Redis: Acts as the Message Queue and Data Store, ensuring that information is shared instantly between the two apps.