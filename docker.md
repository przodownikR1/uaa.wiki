`sudo apt-get install linux-image-extra-$(uname -r) linux-image-extra-virtual`

`sudo apt-get install  apt-transport-https  ca-certificates  curl software-properties-common`


`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu  $(lsb_release -cs)  stable"`


`sudo apt-get update`


`sudo apt-get install docker-ce `

docker run -d -p 8888:8888 -t --name config --restart=always  poc/config-server:0.1 

docker run -d -p 8761:8761 -t --name discovery --restart=always  poc/eureka-point:0.1 

docker run -d -p 8040:8040 -t --name adminDashboard --restart=always  poc/admin-dashboard:0.1  

 docker run -d -p 8050:8050 -t --name hystrixDashboard --restart=always  poc/hystrix-dashboard:0.1 

docker run -d -p 8060:8060 -t --name zipkinDashboard --restart=always  poc/zipkin-dashboard:0.1  

docker run -d -p 8070:8070 -t --microserviceDashboard --restart=always  poc/microservices-dashboard:0.1
docker run -d -p 9001:9001 -t --name gatewayAPI --restart=always poc/gateway-api:0.1 

 docker run -d -p 9010:9010 -t --name carService --restart=always  poc/car-service:0.1

docker run -d -p 9040:9040 -t --name nbpService --restart=always poc/nbp-service:0.1
docker run -d -p 9041:9040 -t --name nbpService1 --restart=always  poc/nbp-service:0.1

 docker run -d -p 9042:9040 -t --name nbpService2 --restart=always  poc/nbp-service:0.1

 docker run -d -p 9020:9020 -t --name userService --restart=always poc/user-service:0.1

docker run -d --name graphite --restart=always -p 80:80 -p 2003-2004:2003-2004 -p 2023-2024:2023-2024 -p 8125:8125/udp -p 8126:8126 hopsoft/graphite-statsd



docker run  -d -p 6379:6379 --name redis -d redis


docker run -d -p 5000:5000 --restart always --name registry registry:2


cadvisor:
   image:  google/cadvisor:latest
   hostname: localhost
   restart: always
   networks:
    - backend
   expose:
    - "8080"
   volumes:
    - /:/rootfs:ro
    - /var/run:/var/run:rw
    - /sys:/sys:ro
    - /var/lib/docker:/var/lib/docker:ro
   ports:
    - "8088:8080" 


docker build -t logstash:1.0 .




docker tag {} scalatech:5000/discovery-service
docker tag {} scalatech:5000/config-server 

docker tag {} scalatech:5000/zipkin-dashboard 

docker tag {} scalatech:5000/user-service 

docker tag {} scalatech:5000/nbp-service 
docker tag {} scalatech:5000/car-service
docker tag {} scalatech:5000/gateway-api 

docker tag {} scalatech:5000/microservices-dashboard

docker tag {} scalatech:5000/hystrix-dashboard 

docker tag {} scalatech:5000/admin-dashboard

docker tag {}  scalatech:5000/logstash:1.0

docker push scalatech:5000/zipkin-dashboard 
docker push scalatech:5000/user-service 
docker push scalatech:5000/car-service
docker push scalatech:5000/gateway-api 
docker push scalatech:5000/nbp-service 
docker push scalatech:5000/discovery-service 
docker push scalatech:5000/config-server 
docker push scalatech:5000/microservices-dashboard
docker push scalatech:5000/hystrix-dashboard 
docker push scalatech:5000/admin-dashboard
docker push scalatech:5000/logstash:1.0

