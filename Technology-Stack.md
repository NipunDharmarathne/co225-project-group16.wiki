## System Analysis
The proposed is a multi-user system, developed using Java programming language with Spring Boot application services and MySQL DBMS (Database Management System) supports.

- System Core -> Java
- UI -> Android Studio tool kit
- Services/API -> Java Spring Boot (REST Architecture)
- Cloud Host Environment -> Heroku
- Data Access Layer -> Hibernate
- Database -> MySQL (local and remote)


> For interacting with HTTP methods, JavaScript Object Notation (JSON) parsing methods are used.
> Two MySQL databases are created (one as a remote database in the cloud for directly communicating with HTTP requests and responses of the user; and other as a local backup)
> Creating a remote database will increase the efficiency of the system's request/response cycle


#### Why **Java**?
Java is our Core/Main Programming Language in the system
Java is a programming language and computing platform first released by Sun Microsystems in 1995. It has evolved from humble beginnings to power a large share of today’s digital world, by providing the reliable platform upon which many services and applications are built. New, innovative products and digital services designed for the future continue to rely on Java, as well.

[reference - What is Java technology and why do I need it?](https://www.java.com/en/download/help/whatis_java.html)

#### Why **REST**?
A REST API (also known as RESTful API) is an application programming interface (API or web API) that conforms to the constraints of REST architectural style and allows for interaction with RESTful web services. Representational State Transfer (REST) architecture style defines a set of constraints and properties based on **HTTP** methods and standards

[reference - What is a REST API?](https://www.redhat.com/en/topics/api/what-is-a-rest-api)


### Android Studio
<p>
<img src="https://github.com/NipunDharmarathne/co225-project-group16/blob/main/wiki/android-studio-logo.png">
</p>
Android Studio is the official Integrated Development Environment (IDE) for Android app development, based on IntelliJ IDEA. Android Studio offers even more features which enhance the productivity such as
- A fast and feature-rich emulator
- A unified environment where you can develop for all Android devices
- Code templates and GitHub integration to help you build common app features and import sample code
- Extensive testing tools and frameworks 

[reference - Meet Android Studio](https://developer.android.com/studio/intro)


### Spring
The Spring Framework provides a comprehensive programming and configuration model for modern Java-based enterprise applications - on any kind of deployment platform. A key element of Spring is infrastructural support at the application level. Spring focuses on the "plumbing" of enterprise applications so that teams can focus on application-level logic, without unnecessary ties to specific deployment environments.
Spring Boot makes it easy to create stand-alone, production-grade Spring based Applications that you can "just run". Spring Boot take an opinionated view of the Spring platform and third-party libraries so you can get started with minimum fuss. 

##### Spring References
[Why Spring?](https://spring.io/why-spring)

[Spring Framework](https://spring.io/projects/spring-framework)

[Spring Boot](https://spring.io/projects/spring-boot)


### MySQL Community Edition
Our system uses MySQL Community Edition, which is the freely downloadable version of the world's most popular open source database. It is available under the GPL license and is supported by a huge and active community of open source developers. MySQL Community Edition includes many tools and services and most commonly used ones on our project are mention below.
- MySQL Connectors (ODBC, JDBC, etc) for building applications in multiple languages.
- MySQL Workbench for visual modeling, SQL development and administration.
- MySQL InnoDB Cluster to deliver an integrated, native, high availability solution for MySQL.
- MySQL Router for transparent routing between your application and any backend MySQL Servers.

[reference - MySQL Community Edition](https://www.mysql.com/products/community/)


### Hibernate
Hibernate is used as Object/Relational Mapping(ORM) layer in the system which enables developers to more easily write applications whose data outlives the application process.
Hibernate is also an implementation of the Java Persistence API (JPA) specification. As such, it can be easily used in any environment supporting JPA including Java SE applications, Java EE application servers etc.

[reference - Hibernate ORM](https://hibernate.org/orm/)


### Heroku
<p>
<img src="https://github.com/NipunDharmarathne/co225-project-group16/blob/main/wiki/heroku-logo-salesforce-heroku.jpg"
      width="300px" height="250px">
</p>
Heroku is a container-based cloud Platform as a Service(PaaS) environment and also provides elegant, flexible and easy hosting and managing mechanisms for the system in the cloud. Heroku is fully managed, giving developers the freedom to focus on their core product without the distraction of maintaining servers, hardware, or infrastructure.

[reference - What is Heroku?](https://www.heroku.com/about)
