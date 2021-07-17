## Page overview

This page provides overall information about the implementation of Custom Exceptions using Spring framework

## Running this code in Development Environment
Code is runnable on a standalone PC having Java 1.8, STS/Eclipse IDE
1.	Checkout the repository
2.	Import the projects into STS workspace
3.	Do Maven -> Update project
4.	Do Maven build
5.	Run the application as Java application (or) Spring Boot application from Eclipse
6.	Open web browser and type in this GET url - http://localhost:8080/exceptions/v1/test?testInput=spring-boot-exception-tester&exceptionRequired=true

## Out of Scope
Part of test coverage, JUnit test cases will be added to this repository later in sometime

## Sample Output
### HTTP Request

http://localhost:8080/exceptions/v1/test?testInput=spring-boot-exception-tester&exceptionRequired=true

### HTTP Response

> {
>   "error": {
>     "status": "406",
>     "code": "ERROR-406-d357",
>     "name": "TEST_ERROR",
>     "message": "User has requested to test custom exception",
>     "trackingId": "86b2786f-18fc-4d9f-a8b8-2043c63ad357"
>   }
> }

### Explanation

For HTTP request mentioned above, 
1. HTTP Request would be scanned by CustomAuthInterceptor.java and new attribute 'trackingId' would be set back in the HTTP request (refer preHandle method)
2. After preHandle logic, request would hit CustomExceptionController.java
3. PracticeCustomServiceException would be thrown in TestServiceImpl.java
4. Since exception occurred, before sending back HTTP response, request would reach GlobalExceptionHandler.java (@ControllerAdvice)
5. Exception would be customized to the format of ErrorResponse.java with some truncation logic (refer handleCustomException method in GlobalExceptionHandler.java)