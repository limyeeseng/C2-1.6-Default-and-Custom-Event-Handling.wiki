DESCRIPTION

This section will guide you to:

● Set up Eclipse to work with Spring
● Create a pom.xml configuration file to add all the required components
● Create a bean class to listen to Application events
● Create a bean class to stop listening to Application events
● Create a bean class to generate a Custom Event
● Create a bean class to publish the Custom Event
● Create a bean class to listen to the Custom Event
● Create a JSP file to call a Controller
● Create a Controller to test events
● Create a JSP view which the Controller calls after it finishes processing

 

Development Environment

● Eclipse IDE for Enterprise Java Developers v2019-03 (4.11.0)
● Apache Tomcat Server v9.0
● JRE: OpenJDK Runtime Environment 11.0.2
● All other software components are defined in the Project Object Model pom.xml

 

This lab has sixteen subsections, namely:

1.2.1 Creating a Maven project which is web enabled
1.2.2 Creating pom.xml for including the required components
1.2.3 Creating a bean class StartEventHandler
1.2.4 Creating a bean class StopEventHandler
1.2.5 Creating a bean class CustomEvent
1.2.6 Creating a bean class CustomEventPublisher
1.2.7 Creating a bean class CustomEventListener
1.2.8 Creating a Controller class MainController
1.2.9 Creating the dispatcher servlet main-servlet.xml
1.2.10 Creating a view index.jsp
1.2.11 Creating a view customEvent.jsp
1.2.12 Configuring web.xml
1.2.13 Building the project
1.2.14 Publishing and starting the project
1.2.15 Running the project
1.2.16 Pushing the code to your GitHub repositories
[2 Default_and_Custom_Event_Handling.docx](https://github.com/limyeeseng/C2-1.6-Default-and-Custom-Event-Handling/files/8704036/2.Default_and_Custom_Event_Handling.docx)


