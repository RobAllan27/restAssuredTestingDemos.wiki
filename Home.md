Welcome to the restAssuredTestingDemos wiki!

# RESTAssured Overview

This set of code accompanies traning materials that Rob Allan has been providing around test tools.

There are several parts to this section
•	Example Simple Cases
•	Change Header and URL data, including OAuth headers
•	Using Test data
•	Verifying the responses - headers, status lines, message body
•	Extracting Information from one test and using it in further tests
REST Assured takes a gherkin style (BDD) style.
given().
when().
then().

The API is fluent – i.e. parts are added to the flow for the specification. The HTTP method to be used is stated and multiple assertions may be added to the ‘then’ clause.  

Test code for REST message testing is provided in Package restAssuredAPIDemosPackage and generally the test class BasicAPITest and is available at https://github.com/RobAllan27/restAssuredTestingDemos.git

## Example Simple Cases

Basic Cases Cto hange Header and URL Data

3 examples are provided.
•	Example 1 - URL Changes Passing parameters and Updating the Path of the requested object
•	Example 2 - Updating headers and cookies
•	Example 3 - Updating Oauth headers
Further examples are provided to cover.
•	URL and params
•	Headers and Cookies
•	OAuth 2 can be set as a header  
•	Basic Authentication
•	Data provider – providing several sets of data that can be used across multiple REST Test cases. See Package dataProvider ExcelFileReader
•	Request Specification - providing standard templates for checking responses
•	Response Specification - providing standard templates for checking responses

## Manipulating JSON Message Bodies
This section explores 3 methods to control JSON message bodies  

Method 1 - Full Programmatic control based on sample JSON document. This section will look at a use case where the tester is given a URL and a sample JSON message, and then is asked to change values in the JSON message – The JSON message is turned into a set of POJO classes, manipulated and then passed as message body.

In Method 2, a Data provider provides several sets of values and a parameter in the JSON message - simply edit the JSON string and pass the valuein the message. The test classes provide example of using an Excel file reader. 

Method 3 A simpler alternative is to use a more static file - simply inserting a message body - this however does not lend itself to Data Driven Testing. This is essentially method 2 but without the message contents.

## Manipulating YAML Message Bodies
There are other message body formats - this section covers YAML, whilst XML is covered in the next section. At this stage, the author could not find a suitable YAMLPath type library to allow one to navigate to specific part of document (like JSONPath (TBC) or XMLPATH). This section therefore covers how 
•	one may create a YAML message, that is then inserted into an outgoing REST message body.
•	one may create parse a REST message, in an incoming REST message body. 

The dependencies for this are provided through SnakeYAML

There are 2 parts to this section – 
•	Part 1 - encoding of YAML message bodies within sent REST messages
•	Part 2 - receipt and verification of YAML message bodies within REST messages

Part 1 - encoding of YAML message bodies within sent REST messages
This this case assume that you are provided with a base YAML document. One may wish to further manipulate this message and send in a REST message body and validate the response.
The testRESTYAMLGenerator() and is uspporetd by the class myBasicSNAKEYAMLCreator
		  
Part 2 Receipt and verification of YAML message bodies within REST messages
The code for this test is in the class, see test class BasicAPITest and within method RESTYAMLTester().

## Manipulating XML Message Bodies
Sample classes are provided that cover the manipulation of XML message bodies and these are then inserted into JSON message bodies.

## JSON and XPath Validations

It is possible to extract data from JSON or XML message sets, and allows the tester to rapidly iterate around the document. This section shows how data can be extracted and validated using simple ‘Path’ type statements. This is done in both JSON and XML message bodies.

Example code to verify the following is defined 

| Aim	| Sample JSON Test Method	| Sample XML Test Method|
|---------------|---------------------|-------------------------|
| Get the first book category:	| checkJSONFor1stBookCategory	| checkXMLForBooks1stBookCategory |
| Get the nth book category:	| checkJSONForBooks3rdBookCategory	| checkXMLForBooks3rdBookCategory |
| Get the last book category:	| checkJSONForBooksLastBookCategory	| checkXMLForBooksLastBookCategory
| Count the number of occurrences for that fulfil a condition	| checkJSONCountNumberofActionBooks	| checkXMLCountNumberofActionBooks |
| Count the number of occurrences for that fulfil one of 2 conditions (OR statement)	| checkJSONCountNumberofBooksORstatement	| checkXMLCountNumberofBooksORstatement |
| Count the number of occurrences for that fulfil 2 conditions (AND statement)	| checkJSONCountNumberofBooksANDstatement	| checkXMLCountNumberofBooksANDstatement |
| Count the number of occurrences that do not match a single value.	| checkJSONCountNumberofBooksNOTstatement	| checkXMLCountNumberofBooksNOTstatement |
| Count the number of occurrences in a set	| checkJSONCountNumberofBooksInaSet	| checkXMLCountNumberofBooksInaSet |
| Get all books with price between 5 and 15:	heckJSONCountNumberofBooksPriceRange	| checkXMLCountNumberofBooksPriceRange |
| Count all Item numbers in the range between 22 and 27.	| checkJSONCountNumberofBooksItemRange	| checkXMLCountNumberofBooksItemRange |
| Get response then run separate validations	| checkJSONExectueOperationThen|checks |	


## Wiremock and Service Virtualisation 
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

