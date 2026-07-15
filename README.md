# CONSTRUIR IMAGENES Y LEVANTAR LOS SERVICIOS
docker compose up -d --build

# VISUALIZAR LOGS DE SLAVES
docker logs jmeter-slave1  
docker logs jmeter-slave2

## COMANDO PARA EJECUTAR PLAN DE PRUEBA
docker compose exec jmeter-master jmeter -n -t test-plans/plan.jmx -R jmeter-slave1,jmeter-slave2 -Djava.rmi.server.hostname=jmeter-master -l results/resultado.jtl -e -o results/report-html