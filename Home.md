Welcome to the Ecommerce_project wiki!
1. if we mark a simple java class as Entity, jpa creates a table for the entity
2. for each member variable in the entity, jpa creates a column in db for the table
3. JPA creates a row  in table for each object of entity
4. @Component annotation is at class level while @Bean is at method level
To declare a bean, simply annotate a method with the @Bean annotation. When JavaConfig encounters such a method, it will execute that method and register the return value as a bean within a BeanFactory. By default, the bean name will be the same as the method name
