It's a brief summary of official documentation from [official Hibernate's documentation](http://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html )
### 1. Architecture
![pic](http://docs.jboss.org/hibernate/orm/current/userguide/html_single/images/architecture/data_access_layers.svg)

The Java application makes use of the Hibernate APIs to load, store, query, etc **its domain data**(here it's means a set of classes which represent a particular problem domain). 

As a JPA provider, Hibernate implements the Java Persistence API specifications and the association between JPA interfaces and Hibernate specific implementations can be visualized in the following diagram:
![](http://docs.jboss.org/hibernate/orm/current/userguide/html_single/images/architecture/JPA_Hibernate.svg)