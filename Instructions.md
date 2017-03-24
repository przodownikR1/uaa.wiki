sudo docker run -d --name graphite --restart=always -p 80:80 -p 2003-2004:2003-2004 -p 2023-2024:2023-2024 -p 8125:8125/udp -p 8126:8126 hopsoft/graphite-statsd  


docker pull grafana/grafana

docker run -i -p 3000:3000 grafana/grafana

gradle -Dserver.port=9040 bootRun nbpservice
gradle -Dserver.port=9041 bootRun //a
gradle -Dserver.port=9042 bootRun //b
