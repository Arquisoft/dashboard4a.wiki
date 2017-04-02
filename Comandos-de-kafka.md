Abrir una ventana de comandos con:

_**bin\windows\zookeeper-server-start.bat config\zookeeper.properties**_


Abrir una segunda ventana de comandos con:

_**bin\windows\kafka-server-start.bat config\server.properties**_    

Abrir en una consola de comandos para crear un producer con el topic exampleTopic
_**bin\windows\kafka-console-producer.bat --broker-list localhost:9092 --topic exampleTopic**_ 

Abrir en una consola de comandos para crear un producer con el topic exampleTopic
_**bin\windows\kafka-console-consumer.bat --zookeeper localhost:2181 --topic exampleTopic --from-beginning**_

Con el producer escribimos mensajes y se reciben en la consola consumer
si el springboot de ecplise esta ejecutado se veran reflejados en la consola de java
                                                                                              