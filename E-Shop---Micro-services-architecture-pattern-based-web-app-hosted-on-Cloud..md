Welcome to E-Shop Wiki

## **Task to tackle:**

To design and develop a cloud native application that is implemented using the Micro-services architecture pattern and leverages on features of Amazon Web Services and Docker container technology.  

## Functional Features:  

An e-commerce platform where  
* Users can register with an email-id & password – implemented
* Users receive a registration email - implemented
* Users can login with the email-id & password - implemented
* Users can view the products catalog on home page - implemented
* Users can click on a particular product and view the product & inventory and review details – implemented
* Users can place an order – implemented not integrated
* Users can review products – not implemented not integrated

## Solution Design:

To implement the micro-service architecture, each service module is deployed on different Docker containers. The databases and messaging queues server are also deployed as Docker containers. I have also implemented an API gateway for the web-app to interact with backend application as a whole instead of having direct Client‑to‑Micro-service communication. All the micro-services, api- gateway and the web app are hosted on AWS EC2 instances.

## Domain Understanding:
In contrast with a traditional monolithic application where the main thread communicates with a single system/engine, the micro-services approach scales out the engine across a distributed topology to increase availability. The trade-off here is that the business services are implemented in a way to balance performance by reduced consistency or eventual consistency. The key difference here by splitting the system into components is that, each component shares some portion of the information, but have their own distinct parts that they own. Such an application may have latency issues, but this could be addressed using Caching techniques. The microservices applications typically are a decomposition of a layered or a hexagonal architecture. Docker containers make it possible to have services multi-hosting on single cloud instances.

## Existing works:
“Most large scale web sites including Netflix, Amazon and eBay have evolved from a monolithic architecture to a microservices architecture” quoted by Chris Richardson in Microservices.io

## Project Architecture Diagram:

![EShop-Architecture](https://github.com/Sandyarathi/eshop-microservice/blob/master/wiki-images/Architecture.png)

### Database Tier: 
Hosted as Docker containers on AWS EC2 instances
* NoSQL 
* Used Apache Cassandra for Customer data
* Used MongoDB for Product & Inventory data

###Middle Tier:
All services and messaging queues are hosted as Docker container on AWS
* **api-gateway-microservice:** Spring boot Java application that receives requests from the Web-app and then initiates the necessary individual service rest calls and then aggregates data and sends a single response to the client. Hosted as Docker container on AWS. The gateway service acts as the entry point to the application.
* **customer-microservice**: Spring boot Java application that exposes rest api’s, to the gateway service, to receive and respond to any customer related requests like
  * CREATE customer details
  * AUTHENTICATE customer login
  * SEND Email Task to messaging queue  
This micro-service interacts with Cassandra database server to store and retrieve all customer related information. This microservice also sends email tasks to a RabbitMQ messaging queue server, upon successful customer registration.
* **email-microservice:** Spring boot java application that acts as a Rabbit MQ message queue task listener and sends registration email to the customers registered email id.
 * RECEIVE Email Task from messaging queue
 * SEND EMAIL using Java messaging service(JMS)
* **product-microservice:** Spring boot java application that exposes rest api’s to the gateway service to receive and respond to any request about product basic information like
 * GET basic product info
 * GET list of all products
 * CREATE product data  
This microservice interacts with the Mongo database server to store and retrieve the product basic information.
* **inventory-microservice:** Spring boot java application that exposes rest api’s to the gateway and product microservice to receive and respond to any request about product inventory information like available stock.
 * GET available stock
 * CREATE inventory data

###Web-Tier:  
Spring boot java application that invokes rest calls to the api gateway service and interprets the JSON response data and displays it on a Web browser using AJAX, jQuery, HTML & CSS.


