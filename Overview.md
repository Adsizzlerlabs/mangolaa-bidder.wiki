Welcome to the mangolaa-bidder wiki!

This is the core of the platform. The Bidder : 

* Will support Open RTB 2.2, 2.3, 2.4 and 2.5
* Written in Java 10, and parts of code that are not directly related to handling bid requests( for example, loading data from MySQL and putting to cache) are in Groovy


**Tech Stack**

1. Programming languages :  Java 10 and Groovy 
2. Web Framework : Vert.x 3.5.1
3. Local Cache : CQEngine, Redis(using Domain sockets)
4. Jackson for JSON serialization and deserialization
5. Kafka as Message queue
6. Lombok for @Builder, @Data annotations and keyword 'val'
