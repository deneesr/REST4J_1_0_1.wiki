# Introduction
REST4J framework allows connect any amount of controllers to web-application without servlets issues, also framework provides an opportunity to invoke any of your controllers just specify path and http method in configuration xml file. 

# Integration
Framework integration is provided by include REST4J servlet into projects web.xml and added configuration xml file. This configuration xml file should be in WEB-INF directory and should be called like "Example-config-mapping.xml". Your configuration file should look like at example below (see drawing 2). REST4J framework include a servlet that analyze the incoming requests in REST format. The request can contain payload data for HTTP METHOD (GET, POST, PUT, DELETE). After analyzing the request, depending on the PATH ("/example/example") and HTTP METHOD (GET, POST, PUT, DELETE) the necessary method in controller is called and as result will be sent a response. For the possibility of using annotation (since version 1.0.1) you can  mark controllers class with annotation @Controller and @Path (see drawing 1) and tag <auto-scan> with packages to scan in configuration xml file (see drawing 2), in that case rest4j framework recognize class as controller class and will search in this class for annotation @Path. Also annotation @Path contain two fields to explain framework path of controller's method and httpMethod, besides you can use a several http methods in @Path annotation like at example below.

`@Controller`

`public class ControllerAnnotationClassTest {`

    `@Path(value = "/getTest", methods = {"GET"})`

    `public String getTest(HttpServletRequest request) {`

        `return "Hello GET";`

    `}`

    `@Path(value = "/getPost", methods = {"POST"})`

    `public String getPost(HttpServletRequest request) {`

        `return "Hello POST";`

    `}`

`}`

**Drawing 1 - Example of using annotation**
At the Drawing 1 represented example of using new functional abilities of the framework (since version 1.1.0) this is about @PathParam and @QueryParam. These parameters are comfortable tool for development that may be used in more complicated projects requiring to use parameters into queries.   

`<configuration>`

    `<auto-scan packages="ua.com.as.service.controller1, ua.com.as.service.controller2"/>`

    `<controller fullClassName="ua.com.as.service.ControllerClassTest">`

        `<rest path="/getTest" action="GET">`

            `<method name="getTest">`

            `</method>`

        `</rest>`

        `<rest path="/postTest" action="POST">`

            `<method name="postTest">`

            `</method>`

        `</rest>`

     `</controller>`

`</configuration>`

**Drawing 2 - Example of configuraion xml file.**
As for web.xml file, so to add framework in your project you have to specify framework's servlet that called "DispatcherManager" and bielongs to package "com.dev2.rest4j" like at example below (see drawing 3). 

`<servlet>`

    `<servlet-name>ExampleServlet</servlet-name>`

    `<servlet-class>com.dev2.rest4j.DispatcherManager</servlet-class>`

`</servlet>`

`<servlet-mapping>`

     `<servlet-name>ExampleServlet</servlet-name>`

     `<url-pattern>examplePath/*</url-pattern>`

`</servlet-mapping>`

**Drawing 3 - web.xml parameters.**
Follow the instructions above you can add rest4j framework to project.