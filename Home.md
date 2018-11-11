Welcome to the restAssuredTestingDemos wiki!

This set of code accompanies traning materails that Rob Allan has been providing around test tools.


## Wiremock and Servuice Virtualisation 
Service Virtualisation allows test teams to deal with cases where network dependencies are not available, by creating virtual assets that can be called. This allows test teams to test earlier, find issues earlier. This section explores the use the Wiremock tool, which allows REST based services to be mocked. A separate section covers the Parasoft Virtualize tool.
Wiremock allows the user to create a mocked REST service - and further to update with new values.
The user can update the mock service using Java classes, or alternatively can post updates as JSON documents. The 2nd approach is discussed here, as this does not rely on a code based approach. However, given the JSON documents, the actual sample test cases then post these to the Wiremock, using RestAssured, from within TestNG test cases. The separate JSON documents can be sent using a tool if the tester wished to configure the Mock.
The test code for this section is within the package restwiremock, and is available at https://github.com/RobAllan27/restAssuredTestingDemos.git.
Wiremock is similar to Mocking frameworks discussed in the separate section on Mockito – Mockito allows mocking of unit and integration scenarios. This section covers the following topics
•	Installation - how to install
•	Use of Postman to confirm the state of the wiremock
•	Test case structure used in this section
•	Basic Wiremock interfaces
•	Control of Headers
•	Basic Cases with Dataprovider
•	Default Handling
•	Controlling Delays and Errors
•	Dynamically Return Content
•	Stateful Scenario Handling

