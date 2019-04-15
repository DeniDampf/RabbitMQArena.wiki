https://hub.docker.com/_/rabbitmq

docker start some-rabbit7

------

How to get it run:

docker run -d -p 5672:5672 -p 15672:15672  --name rabbitmq rabbitmq

docker run -d --hostname localhost --name seven-rabbit -p 5672:5672 -p 8080:15672 rabbitmq:3-management

----

docker run -d --hostname localhost --name some-rabbit -p 8080:15672 rabbitmq:3-management

docker logs some-rabbit3

Hostname localhost

Browser: http://localhost:8080/#/

user: guest
pw: guest