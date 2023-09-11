* Spring Cloud functions promote the implementation of business logic via functions.

* Enable Spring Boot features (auto-configuration, dependency injection, metrics) on serverless providers, as well as the ability to run standalone (locally or in a PaaS).

* It abstracts away all of the transport details and infrastructure, allowing the developer to keep all the familiar tools and processes, and focus firmly on business logic.

* Adapters for AWS Lambda, Microsoft Azure, Apache OpenWhisk and possibly other "serverless" service providers. 


## Spring Cloud Functions with AWS Lambda
* SAM - Serverless Application Model is to create infrastructure for Lambda functions like an IaaS (cloudformation,Pulumi)
* AWS Lambda Sanpstart - Will store the runtime image in Encrypted Store and when it need to be scaled it will run image to save the initialization time. It also store it in Low latency cache to make available faster. it's an optional check box in AWS.
* AWS Serverless Java container  
                HTTP Request -> API GateWay -> Lambda  ( AWS Request Adapter will convert lambda request to HTTPServerlet Request and hand over to Dispatcher Servlet of Spring MVC to process and respond) 
