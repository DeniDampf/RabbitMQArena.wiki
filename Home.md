https://hub.docker.com/_/rabbitmq

docker start some-rabbit7

docker run -d --hostname localhost --name some-rabbit -p 8080:15672 rabbitmq:3-management

docker logs some-rabbit3

Hostname localhost

Browser: http://localhost:8080/#/

user: guest
pw: guest