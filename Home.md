https://hub.docker.com/_/rabbitmq

------

How to get it run:


docker run -d --hostname localhost --name seven-rabbit -p 5672:5672 -p 8080:15672 rabbitmq:3-management



Browser: http://localhost:8080/#/

user: guest
pw: guest