# **Welcome to the docker-compose notes!**

**docker-compose ps does not list the processes.** \
**`ERROR`**: \
Service '_xxx_' depends on service '_yyy_' which is undefined. \
**`Answer`**: \
if multiple docker compose iml files was used to create the services then while listing those them through docker-compose command, you need to pass all of those .yml file as an argument as below. \
_docker-compose -f docker-compose.yml -f docker-compose-rabbitmq.yml -f docker-compose-prometheus.yml ps_ \


**`flavor of ps command`**: \
docker-compose -f docker-compose.yml -f docker-compose-rabbitmq.yml -f docker-compose-prometheus.yml ps --services \
docker-compose -f docker-compose.yml -f docker-compose-rabbitmq.yml -f docker-compose-prometheus.yml ps --services --filter "status=running" \

