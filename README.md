A highly scalable enterprise Java web application. User requests to enter through a Load Balancer which distributes the traffic across multiple NGINX reverse proxy servers. NGINX forwards requests to several Apache Tomcat servers where application's business logic execute.
    Tomcat servers use MemCached to cache frequently accessed data and reduce database load while use MySql server to access the persistent data. Shared files required by all application instances are maintained on an NFS server. 
    For time-consuming or backgroung operation, application publishes messages to RabbitMQ which are processed asynchronously by multiple worker services.


# Prerequisites
#
- JDK 17 or 21
- Maven 3.9
- MySQL 8

# Technologies 
- Spring MVC
- Spring Security
- Spring Data JPA
- Maven
- JSP
- Tomcat
- MySQL
- Memcached
- Rabbitmq
- ElasticSearch
# Database
Here,we used Mysql DB 
sql dump file:
- /src/main/resources/db_backup.sql
- db_backup.sql file is a mysql dump file.we have to import this dump to mysql db server
- > mysql -u <user_name> -p accounts < db_backup.sql



