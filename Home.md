Welcome to E-Shop Wiki

E-Shop - Micro-services architecture pattern based web app hosted on Cloud
Task to tackle:

To design and develop a cloud native application that is implemented using the Micro-services architecture pattern and leverages on features of Amazon Web Services and Docker container technology.

Functional Features:
An e-commerce platform where
•	Users can register with an email-id & password – implemented
•	Users receive a registration email - implemented
•	Users can login with the email-id & password - implemented
•	Users can view the products catalog on home page - implemented
•	Users can click on a particular product and view the product & inventory and review details – implemented
•	Users can place an order – implemented not integrated
•	Users can review products – not implemented not integrated

Solution Design:
Planned: To implement the micro-service architecture, each service module will be deployed on different Docker containers. Each of the micro-services will have their own database components and will interact with each other only via rest api calls. The web-tier will interact only with a gateway service. The gateway service will then integrate data from the individual micro services and respond to the client call.

Implemented: To implement the micro-service architecture, each service module is deployed on different Docker containers. The databases and messaging queues server are also deployed as Docker containers. I have also implemented an API gateway for the web-app to interact with backend application as a whole instead of having direct Client‑to‑Micro-service communication. All the micro-services, api- gateway and the web app are hosted on AWS EC2 instances.

Domain Understanding:
In contrast with a traditional monolithic application where the main thread communicates with a single system/engine, the micro-services approach scales out the engine across a distributed topology to increase availability. The trade-off here is that the business services are implemented in a way to balance performance by reduced consistency or eventual consistency. The key difference here by splitting the system into components is that, each component shares some portion of the information, but have their own distinct parts that they own. Such an application may have latency issues, but this could be addressed using Caching techniques. The microservices applications typically are a decomposition of a layered or a hexagonal architecture. Docker containers make it possible to have services multi-hosting on single cloud instances.

Existing works:
“Most large scale web sites including Netflix, Amazon and eBay have evolved from a monolithic architecture to a microservices architecture” quoted by Chris Richardson in Microservices.io

Project Architecture Diagram:


